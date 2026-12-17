# EMR 升级后接入旧版 Hive 外部元数据库失败的排查与解决

## 问题

使用外部 Hive 元数据库（RDS for MySQL 8.4）的 EMR 5.33.1 集群，克隆为 EMR 7.14.0 集群并将数据源指向同一个元数据库后，新集群启动失败：

```
Code: BOOTSTRAP_FAILURE
Message: On the master instance (i-xxxxxxxxxxxxxxxxx), application provisioning failed
```

主节点 `provision-node/apps-phase/0/<UUID>/puppet_aux_set_1.log.gz` 中的报错：

```
Initializing the schema to: 3.1.0
...
CREATE INDEX TAB_COL_STATS_IDX ON TAB_COL_STATS (CAT_NAME, DB_NAME, TABLE_NAME, COLUMN_NAME)
Error: Key column 'CAT_NAME' doesn't exist in table (code=1072)
Schema initialization FAILED! Metastore state would be inconsistent!
Puppet (err): '/usr/lib/hive/bin/schematool -dbType mysql -initSchema -verbose' returned 1
```

## 原因

- EMR 5.33.1 带 Hive 2.3.7，元数据库的 schema 版本为 2.3.0；EMR 7.14.0 带 Hive 3.1.3，需要 3.1.0 的 schema。
- EMR 创建集群时只执行 `schematool -initSchema` 初始化元数据库，不会升级已有的旧版 schema。
- 初始化脚本用 `CREATE TABLE IF NOT EXISTS` 建表，旧表 `TAB_COL_STATS` 已存在被跳过，但它缺少 Hive 3.x 新增的 `CAT_NAME` 列，紧接着建索引时失败。
- 失败前脚本已在库中新建了 `CTLGS`、`MV_CREATION_METADATA`、`MV_TABLES_USED` 3 张表，并向 `SEQUENCE_TABLE` 插入 1 行记录。这些残留会导致后续升级失败。

## 解决方案

老集群仍在使用原元数据库，因此不修改原库：

1. 用 mysqldump 将原元数据库复制为新库。
2. 在新库中清理失败初始化留下的 3 张表和 1 行记录。
3. 起一台临时 EMR 7.14.0 集群，用 `schematool -upgradeSchema` 将新库从 2.3.0 升级到 3.1.0。
4. 克隆集群时将 hive-site 的 `javax.jdo.option.ConnectionURL` 指向新库。
5. 正式切换时停止老集群的作业和 DDL，删除新库后从第 1 步重新执行。

详细步骤见 [hive-metastore-upgrade.md](hive-metastore-upgrade.md)。

## 验证

在测试环境中完整执行了上述步骤（EMR 5.33.1 → EMR 7.14.0，RDS for MySQL 8.4.8），测试数据包含普通表、分区表、外部表、视图和列统计信息：

| 验证项 | 结果 |
|---|---|
| EMR 7.14 直接连接 2.3.0 的元数据库 | 复现 `BOOTSTRAP_FAILURE`，报错与上文一致 |
| 复制、清理、升级 | `upgrade-2.3.0-to-3.0.0` 和 `upgrade-3.0.0-to-3.1.0` 执行成功，`-info` 显示 3.1.0 |
| 新集群指向升级后的库 | 正常启动；库、表、分区、视图、列统计信息与老集群一致，可新建表和写入分区 |
| 不清理残留直接升级 | 报 `Duplicate key name 'MV_UNIQUE_TABLE'`，升级失败 |
| 老集群继续使用原库 | 查询、写入分区、建表、收集统计信息正常 |

## 参考

- [Using an external MySQL database or Amazon Aurora](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-hive-metastore-external.html)
- [Apache Hive](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-hive.html)（各 EMR 版本的 Hive 版本）
