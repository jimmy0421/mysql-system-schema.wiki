* 按照文件分组的全局I/O读写字节数、读写文件I/O事件数量进行统计，默认情况下按照总I/O(读写字节数)进行降序排序。数据来源：file_summary_by_instance
* io_global_by_file_by_bytes和x\$io_global_by_file_by_bytes视图字段含义如下：
  * file：文件路径名称
  * count_read：读I/O事件总次数
  * total_read：读I/O事件的总字节数
  * avg_read：文件读I/O事件的平均字节数
  * count_write：文件写I/O事件总次数
  * total_written：文件写I/O事件的总字节数
  * avg_write：文件写I/O事件的平均字节数
  * total：文件读写I/O事件的总字节数
  * write_pct：文件写I/O事件字节数占文件读写I/O事件的总字节数（读和写总字节数）的百分比

* 视图定义语句
```
# io_global_by_file_by_bytes
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW io_global_by_file_by_bytes (
  file,  count_read,  total_read,  avg_read,  count_write,  total_written,  avg_write,  total,  write_pct
) AS
SELECT sys.format_path(file_name) AS file,
      count_read,
      sys.format_bytes(sum_number_of_bytes_read) AS total_read,
      sys.format_bytes(IFNULL(sum_number_of_bytes_read / NULLIF(count_read, 0), 0)) AS avg_read,
      count_write,
      sys.format_bytes(sum_number_of_bytes_write) AS total_written,
      sys.format_bytes(IFNULL(sum_number_of_bytes_write / NULLIF(count_write, 0), 0.00)) AS avg_write,
      sys.format_bytes(sum_number_of_bytes_read + sum_number_of_bytes_write) AS total,
      IFNULL(ROUND(100-((sum_number_of_bytes_read/ NULLIF((sum_number_of_bytes_read+sum_number_of_bytes_write), 0))*100), 2), 0.00) AS write_pct
  FROM performance_schema.file_summary_by_instance
ORDER BY sum_number_of_bytes_read + sum_number_of_bytes_write DESC;

# x$io_global_by_file_by_bytes
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$io_global_by_file_by_bytes (
  file,  count_read,  total_read,  avg_read,  count_write,  total_written,  avg_write,  total,  write_pct
) AS
SELECT file_name AS file,
      count_read,
      sum_number_of_bytes_read AS total_read,
      IFNULL(sum_number_of_bytes_read / NULLIF(count_read, 0), 0) AS avg_read,
      count_write,
      sum_number_of_bytes_write AS total_written,
      IFNULL(sum_number_of_bytes_write / NULLIF(count_write, 0), 0.00) AS avg_write,
      sum_number_of_bytes_read + sum_number_of_bytes_write AS total,
      IFNULL(ROUND(100-((sum_number_of_bytes_read/ NULLIF((sum_number_of_bytes_read+sum_number_of_bytes_write), 0))*100), 2), 0.00) AS write_pct
  FROM performance_schema.file_summary_by_instance
ORDER BY sum_number_of_bytes_read + sum_number_of_bytes_write DESC;
```

* 视图查询信息示例
```
root@localhost : sys 12:43:27> select * from io_global_by_file_by_bytes limit 3;
+---------------------------------+------------+------------+-----------+-------------+---------------+-----------+-----------+-----------+
| file                            | count_read | total_read | avg_read  | count_write | total_written | avg_write | total    | write_pct |
+---------------------------------+------------+------------+-----------+-------------+---------------+-----------+-----------+-----------+
| @@innodb_data_home_dir/ibtmp1  |          0 | 0 bytes    | 0 bytes  |        2798 | 55.53 MiB    | 20.32 KiB | 55.53 MiB |    100.00 |
| @@innodb_undo_directory/undo002 |        874 | 13.66 MiB  | 16.00 KiB |          0 | 0 bytes      | 0 bytes  | 13.66 MiB |      0.00 |
| @@innodb_data_home_dir/ibdata1  |        31 | 2.50 MiB  | 82.58 KiB |          3 | 64.00 KiB    | 21.33 KiB | 2.56 MiB  |      2.44 |
+---------------------------------+------------+------------+-----------+-------------+---------------+-----------+-----------+-----------+
3 rows in set (0.00 sec)

root@localhost : sys 12:43:44> select * from x$io_global_by_file_by_bytes limit 3;
+-----------------------------------------------+------------+------------+------------+-------------+---------------+------------+----------+-----------+
| file                                          | count_read | total_read | avg_read  | count_write | total_written | avg_write  | total    | write_pct |
+-----------------------------------------------+------------+------------+------------+-------------+---------------+------------+----------+-----------+
| /home/mysql/data/mysqldata1/innodb_ts/ibtmp1  |          0 |          0 |    0.0000 |        2798 |      58228736 | 20810.8420 | 58228736 |    100.00 |
| /home/mysql/data/mysqldata1/undo/undo002      |        874 |  14319616 | 16384.0000 |          0 |            0 |    0.0000 | 14319616 |      0.00 |
| /home/mysql/data/mysqldata1/innodb_ts/ibdata1 |        31 |    2621440 | 84562.5806 |          3 |        65536 | 21845.3333 |  2686976 |      2.44 |
+-----------------------------------------------+------------+------------+------------+-------------+---------------+------------+----------+-----------+
3 rows in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-io-global-by-file-by-bytes.html

------

上一篇： [io_by_thread_by_latency,x$io_by_thread_by_latency视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/io_by_thread_by_latency,x$io_by_thread_by_latency) | 

下一篇： [io_global_by_file_by_latency,x$io_global_by_file_by_latency视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/io_global_by_file_by_latency,x%24io_global_by_file_by_latency)