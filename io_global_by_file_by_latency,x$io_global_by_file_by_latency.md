* 按照文件分组的全局I/O事件的时间开销统计信息，默认情况下按照文件总的I/O等待时间(读和写的I/O等待时间)进行降序排序。数据来源：file_summary_by_instance
* io_global_by_file_by_latency和x\$io_global_by_file_by_latency视图字段含义如下：
  * file：文件路径名称
  * total：文件I/O事件总次数
  * total_latency：文件I/O事件的总等待时间（执行时间）
  * count_read：文件读I/O事件的总次数
  * read_latency：文件读I/O事件的总等待时间（执行时间）
  * count_write：文件写I/O事件总次数
  * write_latency：文件写I/O事件的总等待时间（执行时间）
  * count_misc：文件其他I/O事件总次数
  * misc_latency：文件其他I/O事件的总等待时间（执行时间）

* 视图定义语句
```
# io_global_by_file_by_latency
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW io_global_by_file_by_latency (
  file,  total,  total_latency,  count_read,  read_latency,  count_write,  write_latency,  count_misc,  misc_latency
) AS
SELECT sys.format_path(file_name) AS file,
      count_star AS total,
      sys.format_time(sum_timer_wait) AS total_latency,
      count_read,
      sys.format_time(sum_timer_read) AS read_latency,
      count_write,
      sys.format_time(sum_timer_write) AS write_latency,
      count_misc,
      sys.format_time(sum_timer_misc) AS misc_latency
  FROM performance_schema.file_summary_by_instance
ORDER BY sum_timer_wait DESC;

# x$io_global_by_file_by_latency
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$io_global_by_file_by_latency (
  file,  total,  total_latency,  count_read,  read_latency,  count_write,  write_latency,  count_misc,  misc_latency
) AS
SELECT file_name AS file,
      count_star AS total,
      sum_timer_wait AS total_latency,
      count_read,
      sum_timer_read AS read_latency,
      count_write,
      sum_timer_write AS write_latency,
      count_misc,
      sum_timer_misc AS misc_latency
  FROM performance_schema.file_summary_by_instance
ORDER BY sum_timer_wait DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 09:34:01> admin@localhost : sys 09:34:01> select * from io_global_by_file_by_latency limit 3;
+------------------------------------+-------+---------------+------------+--------------+-------------+---------------+------------+--------------+
| file                              | total | total_latency | count_read | read_latency | count_write | write_latency | count_misc | misc_latency |
+------------------------------------+-------+---------------+------------+--------------+-------------+---------------+------------+--------------+
| @@basedir/share/english/errmsg.sys |    5 | 268.13 ms    |          3 | 119.31 ms    |          0 | 0 ps          |          2 | 148.82 ms    |
| /data/mysqldata1/innodb_ts/ibtmp1  |    51 | 103.21 ms    |          0 | 0 ps        |          47 | 101.96 ms    |          4 | 1.26 ms      |
| /data/mysqldata1/undo/undo003      |  139 | 63.41 ms      |        132 | 60.72 ms    |          1 | 30.11 us      |          6 | 2.65 ms      |
+------------------------------------+-------+---------------+------------+--------------+-------------+---------------+------------+--------------+
3 rows in set (0.01 sec)

admin@localhost : sys 09:34:07> select * from x$io_global_by_file_by_latency limit 3;
+----------------------------------------------+-------+---------------+------------+--------------+-------------+---------------+------------+--------------+
| file                                        | total | total_latency | count_read | read_latency | count_write | write_latency | count_misc | misc_latency |
+----------------------------------------------+-------+---------------+------------+--------------+-------------+---------------+------------+--------------+
| /home/mysql/program/share/english/errmsg.sys |    5 |  268129329000 |          3 | 119307156000 |          0 |            0 |          2 | 148822173000 |
| /data/mysqldata1/innodb_ts/ibtmp1            |    51 |  103214655750 |          0 |            0 |          47 |  101957648625 |          4 |  1257007125 |
| /data/mysqldata1/undo/undo003                |  139 |  63405483000 |        132 |  60724181625 |          1 |      30110625 |          6 |  2651190750 |
+----------------------------------------------+-------+---------------+------------+--------------+-------------+---------------+------------+--------------+
3 rows in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-io-global-by-file-by-latency.html

------

上一篇： [io_global_by_file_by_bytes,x$io_global_by_file_by_bytes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/io_global_by_file_by_bytes,x$io_global_by_file_by_bytes) | 

下一篇： [io_global_by_wait_by_bytes,x$io_global_by_wait_by_bytes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/io_global_by_wait_by_bytes,x%24io_global_by_wait_by_bytes)