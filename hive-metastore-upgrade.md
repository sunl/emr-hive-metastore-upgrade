# EMR 新集群接入旧版 Hive 外部元数据库操作步骤

## 适用情况

- 老集群为 EMR 5.33.1（Hive 2.3.7），使用外部元数据库 `hive_meta`（RDS for MySQL 8.4），schema 版本为 2.3.0。
- 新建的 EMR 7.14.0 集群（Hive 3.1.3）需要使用该库中的元数据，老集群继续运行。
- 直接指向该库创建集群时，主节点执行 `schematool -initSchema` 失败，集群以 `BOOTSTRAP_FAILURE` 终止，日志报错：

  ```
  Error: Key column 'CAT_NAME' doesn't exist in table (code=1072)
  Schema initialization FAILED! Metastore state would be inconsistent!
  ```

## 整体做法

1. 将 `hive_meta` 复制为新库 `hive_meta_v3`。
2. 清理新库中失败初始化留下的表和记录。
3. 用 Hive 自带的 `schematool` 将新库升级到 3.1.0。
4. 克隆集群时将 hive-site 指向新库。

老集群继续使用原库 `hive_meta`，原库不做修改。

## 准备

| 项目 | 说明 |
|---|---|
| 操作机器 | 能访问 RDS 3306 端口、装有 mysql 客户端的机器，可使用老集群主节点 |
| 数据库账号 | 对 `hive_meta` 有读权限、能创建数据库的账号 |
| `<RDS地址>` | RDS 实例的终端节点地址 |
| `<用户名>` / `<密码>` | 上述数据库账号 |

## 第 1 步：检查原库（只读）

1.1 确认 schema 版本：

```sql
SELECT SCHEMA_VERSION FROM hive_meta.VERSION;
```

结果应为 `2.3.0`。如果是 3.1.0 或表不存在，停止操作，重新排查。

1.2 查看库大小：

```sql
SELECT COUNT(*) AS tables,
       ROUND(SUM(data_length + index_length)/1024/1024, 1) AS size_mb
  FROM information_schema.tables
 WHERE table_schema = 'hive_meta';
```

1.3 记录关键表行数，用于第 2 步核对：

```sql
USE hive_meta;
SELECT (SELECT COUNT(*) FROM DBS)        AS dbs,
       (SELECT COUNT(*) FROM TBLS)       AS tbls,
       (SELECT COUNT(*) FROM PARTITIONS) AS partitions,
       (SELECT COUNT(*) FROM COLUMNS_V2) AS columns_v2;
```

1.4 查看表数据的存储位置：

```sql
SELECT SUBSTRING_INDEX(LOCATION, '/', 3) AS fs, COUNT(*) AS cnt
  FROM hive_meta.SDS GROUP BY fs;
```

- `s3://...`：表数据由新集群直接读取。
- `hdfs://...`：这部分表数据在老集群的 HDFS 上，需要另行迁移到 S3 并修改元数据中的路径，再继续后续步骤。
- `NULL`：视图的记录，视图没有存储路径，忽略即可。

## 第 2 步：复制原库

2.1 暂停老集群上的 DDL 操作（建表、删表、加分区、改表结构等），直到本步完成。

2.2 导出原库。按操作机器上的客户端选择命令：

- 在老集群主节点上执行（客户端为 MariaDB 版 mysqldump）：

  ```bash
  mysqldump -h <RDS地址> -u <用户名> -p \
    --single-transaction \
    hive_meta > hive_meta.sql
  ```

- 在装有 MySQL 8.x 客户端的机器上执行：

  ```bash
  mysqldump -h <RDS地址> -u <用户名> -p \
    --single-transaction --set-gtid-purged=OFF \
    hive_meta > hive_meta.sql
  ```

2.3 创建新库并导入：

```bash
mysql -h <RDS地址> -u <用户名> -p -e "CREATE DATABASE hive_meta_v3"
mysql -h <RDS地址> -u <用户名> -p hive_meta_v3 < hive_meta.sql
```

2.4 恢复老集群上的 DDL 操作。

2.5 在新库上执行 1.3 的查询（库名改为 `hive_meta_v3`），四个数与原库一致。

## 第 3 步：清理新库中失败初始化的残留

失败的初始化在库中新建了 3 张 Hive 3.x 的表，并插入了 1 行序列记录。在新库中删除：

```sql
USE hive_meta_v3;
DROP TABLE IF EXISTS MV_TABLES_USED;
DROP TABLE IF EXISTS MV_CREATION_METADATA;
DROP TABLE IF EXISTS CTLGS;
DELETE FROM SEQUENCE_TABLE
 WHERE SEQUENCE_NAME = 'org.apache.hadoop.hive.metastore.model.MNotificationLog';
```

清理后，用 1.2 的查询（库名改为 `hive_meta_v3`）查看表数，比清理前少 3 张。

## 第 4 步：升级新库的 schema

4.1 创建一台临时 EMR 集群：

- 版本：emr-7.14.0
- 应用：Hadoop、Hive
- 实例：1 个主节点
- 软件设置：使用默认配置，不配置外部 Metastore
- 网络：与 RDS 同一 VPC，主节点安全组能访问 RDS 的 3306 端口

4.2 SSH 登录主节点，预览升级脚本：

```bash
/usr/lib/hive/bin/schematool -dbType mysql \
  -url "jdbc:mariadb://<RDS地址>:3306/hive_meta_v3" \
  -driver org.mariadb.jdbc.Driver \
  -userName <用户名> -passWord '<密码>' \
  -upgradeSchema -dryRun -verbose
```

输出中应包含：

```
Starting upgrade metastore schema from version 2.3.0 to 3.1.0
Upgrade script upgrade-2.3.0-to-3.0.0.mysql.sql
Upgrade script upgrade-3.0.0-to-3.1.0.mysql.sql
schemaTool completed
```

4.3 正式执行升级（去掉 `-dryRun`）：

```bash
/usr/lib/hive/bin/schematool -dbType mysql \
  -url "jdbc:mariadb://<RDS地址>:3306/hive_meta_v3" \
  -driver org.mariadb.jdbc.Driver \
  -userName <用户名> -passWord '<密码>' \
  -upgradeSchema -verbose
```

两个升级脚本都显示 `Completed`，最后一行为 `schemaTool completed`。

4.4 确认版本：

```bash
/usr/lib/hive/bin/schematool -dbType mysql \
  -url "jdbc:mariadb://<RDS地址>:3306/hive_meta_v3" \
  -driver org.mariadb.jdbc.Driver \
  -userName <用户名> -passWord '<密码>' \
  -info
```

输出中 `Metastore schema version` 为 `3.1.0`。

4.5 如果 4.3 报错（例如 `Duplicate key name 'MV_UNIQUE_TABLE'`、`Upgrade FAILED!`），新库已处于部分升级状态，删除新库后从第 2 步重新执行：

```bash
mysql -h <RDS地址> -u <用户名> -p -e "DROP DATABASE hive_meta_v3"
```

4.6 终止临时集群。

## 第 5 步：克隆集群并指向新库

5.1 在 EMR 控制台克隆集群。

5.2 在"软件设置"的 `hive-site` 分类中修改连接串，库名改为 `hive_meta_v3`，并去掉 `createDatabaseIfNotExist=true`：

```json
[
  {
    "Classification": "hive-site",
    "Properties": {
      "javax.jdo.option.ConnectionURL": "jdbc:mariadb://<RDS地址>:3306/hive_meta_v3",
      "javax.jdo.option.ConnectionDriverName": "org.mariadb.jdbc.Driver",
      "javax.jdo.option.ConnectionUserName": "<用户名>",
      "javax.jdo.option.ConnectionPassword": "<密码>"
    }
  }
]
```

其他分类保持克隆时的原值。

5.3 创建集群，等待状态变为"等待中"（WAITING）。

## 第 6 步：验证

在新集群主节点执行：

```bash
hive -e "SHOW DATABASES;"
hive -e "SHOW TABLES IN <业务库名>;"
hive -e "SHOW PARTITIONS <业务库名>.<分区表名>;"
hive -e "SELECT * FROM <业务库名>.<表名> LIMIT 10;"
```

库、表、分区与老集群一致，查询能返回数据。

## 正式切换

从第 2 步复制开始，原库和新库各自独立：老集群之后新建的表和分区不会出现在新库中，新集群新建的表和分区也不会出现在原库中。

两个集群读写的是同一批 S3 数据。演练期间，新集群只做查询，或者新建表来测试写入，不要往老表写数据、执行 `INSERT OVERWRITE` 或删除表和分区，否则会改动老集群正在使用的数据。

正式切换步骤：

1. 先按第 1 步到第 6 步完整演练一遍。
2. 正式切换时，停止老集群上的作业和 DDL 操作，删除 `hive_meta_v3`，从第 2 步重新执行到第 6 步。
3. 切换后作业改为提交到新集群。

## 依据和限制

- 外部元数据库的配置方式参考 Amazon EMR 文档 [Using an external MySQL database or Amazon Aurora](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-hive-metastore-external.html)。EMR 文档中没有外部元数据库跨 Hive 大版本升级的说明，创建集群时 EMR 只执行 `schematool -initSchema`，不执行升级。
- schema 升级使用 Apache Hive 自带的 `schematool -upgradeSchema`，升级脚本位于集群的 `/usr/lib/hive/scripts/metastore/upgrade/mysql/`。
- 第 3 步要清理的表和记录，依据的是失败集群主节点 `puppet_aux_set_1.log.gz` 中实际执行成功的语句。
- 本文步骤已在测试环境中完整执行，环境为：EMR 5.33.1 → EMR 7.14.0，RDS for MySQL 8.4.8，测试数据包括普通表、分区表、外部表、视图和列统计信息。验证结果：
  - 7.14 集群直接连接 2.3.0 的库，报错与上文一致。
  - 第 2 步至第 6 步全部成功，新集群中库、表、分区、视图、列统计信息与老集群一致，可以新建表和写入分区。
  - 未执行第 3 步直接升级时，升级报 `Duplicate key name 'MV_UNIQUE_TABLE'` 失败。
  - 原库中残留的 3 张表不影响老集群查询、写入分区、建表和收集统计信息。
- 测试环境与生产环境的差异：MySQL 小版本为 8.4.8（生产为 8.4.13），元数据量约 2 MB。导出导入和升级的实际耗时与元数据量相关，需在演练中确认。
