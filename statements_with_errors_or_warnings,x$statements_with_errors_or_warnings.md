* 查看产生错误或警告的语句，默认情况下，按照错误数量和警告数量降序排序。数据来源：events_statements_summary_by_digest
* statements_with_errors_or_warnings和x\$statements_with_errors_or_warnings视图字段含义如下：
  * query：经过标准化转换的语句字符串
  * db：语句对应的默认数据库，如果没有默认数据库，该字段为NULL
  * exec_count：语句执行的总次数
  * errors：语句发生的错误总次数
  * error_pct：语句产生错误的次数与语句总执行次数的百分比
  * warnings：语句发生的警告总次数
  * warning_pct：语句产生警告的与语句总执行次数的百分比
  * first_seen：该语句第一次出现的时间
  * last_seen：该语句最近一次出现的时间
  * digest：语句摘要计算的md5 hash值

* 视图定义语句
```
# statements_with_errors_or_warnings
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW statements_with_errors_or_warnings (
  query,  db,  exec_count,  errors,  error_pct,  warnings,  warning_pct,  first_seen,  last_seen,  digest
) AS
SELECT sys.format_statement(DIGEST_TEXT) AS query,
      SCHEMA_NAME as db,
      COUNT_STAR AS exec_count,
      SUM_ERRORS AS errors,
      IFNULL(SUM_ERRORS / NULLIF(COUNT_STAR, 0), 0) * 100 as error_pct,
      SUM_WARNINGS AS warnings,
      IFNULL(SUM_WARNINGS / NULLIF(COUNT_STAR, 0), 0) * 100 as warning_pct,
      FIRST_SEEN as first_seen,
      LAST_SEEN as last_seen,
      DIGEST AS digest
  FROM performance_schema.events_statements_summary_by_digest
WHERE SUM_ERRORS > 0
    OR SUM_WARNINGS > 0
ORDER BY SUM_ERRORS DESC, SUM_WARNINGS DESC;

# x$statements_with_errors_or_warnings
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$statements_with_errors_or_warnings (
  query,  db,  exec_count,  errors,  error_pct,  warnings,  warning_pct,  first_seen,  last_seen,  digest
) AS
SELECT DIGEST_TEXT AS query,
      SCHEMA_NAME as db,
      COUNT_STAR AS exec_count,
      SUM_ERRORS AS errors,
      IFNULL(SUM_ERRORS / NULLIF(COUNT_STAR, 0), 0) * 100 as error_pct,
      SUM_WARNINGS AS warnings,
      IFNULL(SUM_WARNINGS / NULLIF(COUNT_STAR, 0), 0) * 100 as warning_pct,
      FIRST_SEEN as first_seen,
      LAST_SEEN as last_seen,
      DIGEST AS digest
  FROM performance_schema.events_statements_summary_by_digest
WHERE SUM_ERRORS > 0
    OR SUM_WARNINGS > 0
ORDER BY SUM_ERRORS DESC, SUM_WARNINGS DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 12:47:36> select * from statements_with_errors_or_warnings limit 1\G;
*************************** 1. row ***************************
      query: SELECT * FROM `test` LIMIT ? FOR UPDATE 
        db: xiaoboluo
exec_count: 5
    errors: 3
  error_pct: 60.0000
  warnings: 0
warning_pct: 0.0000
first_seen: 2017-09-07 11:29:44
  last_seen: 2017-09-07 12:45:58
    digest: 9f50f1fc79fc6ea678dec6576b7d7faa
1 row in set (0.00 sec)

ERROR: 
No query specified

admin@localhost : sys 12:47:45> select * from x$statements_with_errors_or_warnings limit 1\G;
*************************** 1. row ***************************
      query: SELECT * FROM `test` LIMIT ? FOR UPDATE 
        db: xiaoboluo
exec_count: 5
    errors: 3
  error_pct: 60.0000
  warnings: 0
warning_pct: 0.0000
first_seen: 2017-09-07 11:29:44
  last_seen: 2017-09-07 12:45:58
    digest: 9f50f1fc79fc6ea678dec6576b7d7faa
1 row in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-statements-with-errors-or-warnings.html

------

上一篇： [statement_analysis,x$statement_analysis视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/statement_analysis,x$statement_analysis) | 

下一篇： [statements_with_full_table_scans,x$statements_with_full_table_scans视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/statements_with_full_table_scans,x%24statements_with_full_table_scans)