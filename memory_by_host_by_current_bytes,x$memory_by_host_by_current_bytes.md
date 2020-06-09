* 按照客户端主机分组的内存使用统计信息，默认情况下按照当前内存使用量降序排序，数据来源：memory_summary_by_host_by_event_name
  * memory类型的事件默认情况下只启用了performance_schema自身的instruments，要监控用户访问，需要单独配置，如下：
    * 开启所有的memory类型的instruments：update setup_instruments set enabled='yes' where name like '%memory/%';
* memory_by_host_by_current_bytes和x\$memory_by_host_by_current_bytes视图字段含义如下：
  * host：客户端连接的主机名或IP。在Performance Schema表中的HOST列为NULL的行在这里假定为后台线程，且在该视图host列显示为background
  * current_count_used：当前分配的且未释放的内存块对应的内存分配次数（内存事件调用次数，该字段是快捷值，来自：内存总分配次数字段COUNT_ALLOC - 内存释放次数COUNT_FREE）
  * current_allocated：当前分配的且未释放的内存字节数
  * current_avg_alloc：当前分配的且未释放的内存块对应的平均每次内存分配的内存字节数(current_allocated/current_count_used)
  * current_max_alloc：当前分配的且未释放的单次最大内存分配字节数
  * total_allocated：总的历史内存分配字节数

* 视图定义语句
```
# memory_by_host_by_current_bytes
CREATE OR REPLACE
  ALGORITHM = TEMPTABLE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW memory_by_host_by_current_bytes (
  host,  current_count_used,  current_allocated,  current_avg_alloc,  current_max_alloc,  total_allocated
) AS
SELECT IF(host IS NULL, 'background', host) AS host,
      SUM(current_count_used) AS current_count_used,
      sys.format_bytes(SUM(current_number_of_bytes_used)) AS current_allocated,
      sys.format_bytes(IFNULL(SUM(current_number_of_bytes_used) / NULLIF(SUM(current_count_used), 0), 0)) AS current_avg_alloc,
      sys.format_bytes(MAX(current_number_of_bytes_used)) AS current_max_alloc,
      sys.format_bytes(SUM(sum_number_of_bytes_alloc)) AS total_allocated
  FROM performance_schema.memory_summary_by_host_by_event_name
GROUP BY IF(host IS NULL, 'background', host)
ORDER BY SUM(current_number_of_bytes_used) DESC;

# x$memory_by_host_by_current_bytes
CREATE OR REPLACE
  ALGORITHM = TEMPTABLE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$memory_by_host_by_current_bytes (
  host,  current_count_used,  current_allocated,  current_avg_alloc,  current_max_alloc,  total_allocated
) AS
SELECT IF(host IS NULL, 'background', host) AS host,
      SUM(current_count_used) AS current_count_used,
      SUM(current_number_of_bytes_used) AS current_allocated,
      IFNULL(SUM(current_number_of_bytes_used) / NULLIF(SUM(current_count_used), 0), 0) AS current_avg_alloc,
      MAX(current_number_of_bytes_used) AS current_max_alloc,
      SUM(sum_number_of_bytes_alloc) AS total_allocated
  FROM performance_schema.memory_summary_by_host_by_event_name
GROUP BY IF(host IS NULL, 'background', host)
ORDER BY SUM(current_number_of_bytes_used) DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 10:01:37> select * from memory_by_host_by_current_bytes limit 3;
+-------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| host        | current_count_used | current_allocated | current_avg_alloc | current_max_alloc | total_allocated |
+-------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| 10.10.20.14 |              58256 | 35.83 MiB        | 645 bytes        | 14.20 MiB        | 2.36 GiB        |
| localhost  |                32 | 903.11 KiB        | 28.22 KiB        | 819.00 KiB        | 7.69 MiB        |
| background  |                  5 | 176 bytes        | 35 bytes          | 160 bytes        | 352.57 KiB      |
+-------------+--------------------+-------------------+-------------------+-------------------+-----------------+
3 rows in set (0.01 sec)

admin@localhost : sys 10:02:19> select * from x$memory_by_host_by_current_bytes limit 3;
+-------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| host        | current_count_used | current_allocated | current_avg_alloc | current_max_alloc | total_allocated |
+-------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| 10.10.20.14 |              58256 |          37569266 |          644.8995 |          14885584 |      2538394110 |
| localhost  |                18 |            891658 |        49536.5556 |            838656 |        9821551 |
| background  |                  5 |              176 |          35.2000 |              160 |          361068 |
+-------------+--------------------+-------------------+-------------------+-------------------+-----------------+
3 rows in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-memory-by-host-by-current-bytes.html

------

上一篇： [latest_file_io,x$latest_file_io视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/latest_file_io,x$latest_file_io) | 

下一篇： [memory_by_thread_by_current_bytes,x$memory_by_thread_by_current_bytes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/memory_by_thread_by_current_bytes,x%24memory_by_thread_by_current_bytes)