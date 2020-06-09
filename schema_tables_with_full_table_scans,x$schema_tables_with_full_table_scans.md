* 查询正在执行全扫描访问的表，默认情况下按照表扫描的行数进行降序排序。数据来源：table_io_waits_summary_by_index_usage
* schema_tables_with_full_table_scans和x\$schema_tables_with_full_table_scans视图字段含义如下：
  * object_schema：schema名称
  * OBJECT_NAME：表名
  * rows_full_scanned：全表扫描的总数据行数
  * latency：完整的表扫描操作的总等待时间（执行时间）

* 视图定义语句
```
# schema_tables_with_full_table_scans
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW schema_tables_with_full_table_scans (
  object_schema,  object_name,  rows_full_scanned,  latency
) AS
SELECT object_schema,
      object_name,
      count_read AS rows_full_scanned,
      sys.format_time(sum_timer_wait) AS latency
  FROM performance_schema.table_io_waits_summary_by_index_usage
WHERE index_name IS NULL
  AND count_read > 0
ORDER BY count_read DESC;

# x$schema_tables_with_full_table_scans
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$schema_tables_with_full_table_scans (
  object_schema,  object_name,  rows_full_scanned,  latency
) AS
SELECT object_schema,
      object_name,
      count_read AS rows_full_scanned,
      sum_timer_wait AS latency
  FROM performance_schema.table_io_waits_summary_by_index_usage
WHERE index_name IS NULL
  AND count_read > 0
ORDER BY count_read DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 12:39:48> select * from schema_tables_with_full_table_scans limit 3;
+---------------+-------------+-------------------+---------+
| object_schema | object_name | rows_full_scanned | latency |
+---------------+-------------+-------------------+---------+
| sbtest        | sbtest1    |          16094049 | 24.80 s |
+---------------+-------------+-------------------+---------+
1 row in set (0.00 sec)

admin@localhost : sys 12:39:52> select * from x$schema_tables_with_full_table_scans limit 3;
+---------------+-------------+-------------------+----------------+
| object_schema | object_name | rows_full_scanned | latency        |
+---------------+-------------+-------------------+----------------+
| sbtest        | sbtest1    |          16094049 | 24795682856625 |
+---------------+-------------+-------------------+----------------+
1 row in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-schema-tables-with-full-table-scans.html

------

上一篇： [schema_table_statistics_with_buffer,x$schema_table_statistics_with_buffer视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/schema_table_statistics_with_buffer,x$schema_table_statistics_with_buffer) | 

下一篇： [schema_unused_indexes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/schema_unused_indexes)