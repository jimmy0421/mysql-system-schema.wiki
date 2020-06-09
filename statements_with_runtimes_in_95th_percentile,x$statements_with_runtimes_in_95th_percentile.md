* 查看平均执行时间值大于95%平均执行时间分布值的语句（可近视地认为是平均执行时间超长的语句），默认情况下按照语句平均延迟(执行时间)降序排序。数据来源：events_statements_summary_by_digest、sys.x\$ps_digest_95th_percentile_by_avg_us
  * 两个视图都使用两个辅助视图x\$ps_digest_avg_latency_distribution和x\$ps_digest_95th_percentile_by_avg_us
    * x\$ps_digest_avg_latency_distribution视图对events_statements_summary_by_digest表中的avg_timer_wait列转换为微秒单位，然后使用round()函数以微秒为单位转换为整型值并命名为avg_us列，根据avg_us分组并使用count(*)统计行数并命名为cnt列
    * x\$ps_digest_95th_percentile_by_avg_us视图在内部通过调用两个(两次)x\$ps_digest_avg_latency_distribution视图形成联结表查询形式，使用联结条件ON s1.avg_us <= s2.avg_us的形式，按照s2.avg_us分组，并根据SUM(s1.cnt)/select COUNT(*)...events_statements_summary_by_digest > 0.95进行having分组后再过滤，实际上该视图最终返回的是每个语句平均执行时间相对于整个events_statements_summary_by_digest表统计值的直方图
    * statements_with_runtimes_in_95th_percentile,x\$statements_with_runtimes_in_95th_percentile视图内部再次调用x\$ps_digest_95th_percentile_by_avg_us视图与events_statements_summary_by_digest表联结打印直方图分布值大于0.95的events_statements_summary_by_digest表中的原始统计信息
* statements_with_runtimes_in_95th_percentile和x\$statements_with_runtimes_in_95th_percentile视图字段含义如下：
  * query：经过标准化转换的语句字符串
  * db：语句对应的默认数据库，如果没有默认数据库，该字段为NULL
  * full_scan：语句全表扫描查询的总次数
  * exec_count：语句执行的总次数
  * err_count：语句发生的错误总次数
  * warn_count：语句发生的警告总次数
  * total_latency：语句执行的总等待时间（执行时间）
  * max_latency：单个语句的最大等待时间（执行时间）
  * avg_latency：每个语句的平均等待时间（执行时间）
  * rows_sent：语句执行从表返回给客户端的总数据行数
  * rows_sent_avg：每个语句执行从表中返回客户端的平均数据行数
  * rows_examined：语句执行从存储引擎读取的总数据行数
  * rows_examined_avg：每个语句执行从存储引擎读取的平均数据行数
  * first_seen：该语句第一次出现的时间
  * last_seen：该语句最近一次出现的时间
  * digest：语句摘要计算的md5 hash值

* 视图定义语句
```
# statements_with_runtimes_in_95th_percentile
  rows_sent_avg,  rows_examined,  rows_examined_avg,  first_seen,  last_seen,  digest
) AS
SELECT sys.format_statement(DIGEST_TEXT) AS query,
      SCHEMA_NAME as db,
      IF(SUM_NO_GOOD_INDEX_USED > 0 OR SUM_NO_INDEX_USED > 0, '*', '') AS full_scan,
      COUNT_STAR AS exec_count,
      SUM_ERRORS AS err_count,
      SUM_WARNINGS AS warn_count,
      sys.format_time(SUM_TIMER_WAIT) AS total_latency,
      sys.format_time(MAX_TIMER_WAIT) AS max_latency,
      sys.format_time(AVG_TIMER_WAIT) AS avg_latency,
      SUM_ROWS_SENT AS rows_sent,
      ROUND(IFNULL(SUM_ROWS_SENT / NULLIF(COUNT_STAR, 0), 0)) AS rows_sent_avg,
      SUM_ROWS_EXAMINED AS rows_examined,
      ROUND(IFNULL(SUM_ROWS_EXAMINED / NULLIF(COUNT_STAR, 0), 0)) AS rows_examined_avg,
      FIRST_SEEN AS first_seen,
      LAST_SEEN AS last_seen,
      DIGEST AS digest
  FROM performance_schema.events_statements_summary_by_digest stmts
  JOIN sys.x$ps_digest_95th_percentile_by_avg_us AS top_percentile
    ON ROUND(stmts.avg_timer_wait/1000000) >= top_percentile.avg_us
ORDER BY AVG_TIMER_WAIT DESC;

# x$statements_with_runtimes_in_95th_percentile
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$statements_with_runtimes_in_95th_percentile (
  query,  db,  full_scan,  exec_count,  err_count,  warn_count,  total_latency,  max_latency,  avg_latency,  rows_sent,  rows_sent_avg,  rows_examined,
  rows_examined_avg,  first_seen,  last_seen,  digest
) AS
SELECT DIGEST_TEXT AS query,
      SCHEMA_NAME AS db,
      IF(SUM_NO_GOOD_INDEX_USED > 0 OR SUM_NO_INDEX_USED > 0, '*', '') AS full_scan,
      COUNT_STAR AS exec_count,
      SUM_ERRORS AS err_count,
      SUM_WARNINGS AS warn_count,
      SUM_TIMER_WAIT AS total_latency,
      MAX_TIMER_WAIT AS max_latency,
      AVG_TIMER_WAIT AS avg_latency,
      SUM_ROWS_SENT AS rows_sent,
      ROUND(IFNULL(SUM_ROWS_SENT / NULLIF(COUNT_STAR, 0), 0)) AS rows_sent_avg,
      SUM_ROWS_EXAMINED AS rows_examined,
      ROUND(IFNULL(SUM_ROWS_EXAMINED / NULLIF(COUNT_STAR, 0), 0)) AS rows_examined_avg,
      FIRST_SEEN as first_seen,
      LAST_SEEN as last_seen,
      DIGEST AS digest
  FROM performance_schema.events_statements_summary_by_digest stmts
  JOIN sys.x$ps_digest_95th_percentile_by_avg_us AS top_percentile
    ON ROUND(stmts.avg_timer_wait/1000000) >= top_percentile.avg_us
ORDER BY AVG_TIMER_WAIT DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 12:53:06> select * from statements_with_runtimes_in_95th_percentile limit 1\G;
*************************** 1. row ***************************
            query: ALTER TABLE `test` ADD INDEX `i_k` ( `test` ) 
              db: xiaoboluo
        full_scan: 
      exec_count: 2
        err_count: 2
      warn_count: 0
    total_latency: 56.56 m
      max_latency: 43.62 m
      avg_latency: 28.28 m
        rows_sent: 0
    rows_sent_avg: 0
    rows_examined: 0
rows_examined_avg: 0
      first_seen: 2017-09-07 11:44:35
        last_seen: 2017-09-07 12:36:47
          digest: f359a4a8407ee79ea1d84480fdd04f62
1 row in set (0.01 sec)

ERROR: 
No query specified

admin@localhost : sys 12:53:10> select * from x$statements_with_runtimes_in_95th_percentile limit 1\G;
*************************** 1. row ***************************
            query: ALTER TABLE `test` ADD INDEX `i_k` ( `test` ) 
              db: xiaoboluo
        full_scan: 
      exec_count: 2
        err_count: 2
      warn_count: 0
    total_latency: 3393877088372000
      max_latency: 2617456143674000
      avg_latency: 1696938544186000
        rows_sent: 0
    rows_sent_avg: 0
    rows_examined: 0
rows_examined_avg: 0
      first_seen: 2017-09-07 11:44:35
        last_seen: 2017-09-07 12:36:47
          digest: f359a4a8407ee79ea1d84480fdd04f62
1 row in set (0.01 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-statements-with-runtimes-in-95th-percentile.html

------

上一篇： [statements_with_full_table_scans,x$statements_with_full_table_scans视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/statements_with_full_table_scans,x$statements_with_full_table_scans) | 

下一篇： [statements_with_sorting,x$statements_with_sorting视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/statements_with_sorting,x%24statements_with_sorting)