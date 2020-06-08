* file_instances表列出执行文件I/O instruments时performance_schema所见的所有文件。 如果磁盘上的文件从未打开，则不会在file_instances中记录。当文件从磁盘中删除时，它也会从file_instances表中删除对应的记录
* file_instances表字段含义如下：
  * FILE_NAME：磁盘文件名称
  * EVENT_NAME：与文件相关联的instruments名称
  * OPEN_COUNT：文件当前已打开句柄的计数。如果文件打开然后关闭，则打开1次，但OPEN_COUNT列将加一然后减一，因为OPEN_COUNT列只统计当前已打开的文件句柄数，已关闭的文件句柄会从中减去。要列出server中当前打开的所有文件信息，可以使用where WHERE OPEN_COUNT> 0子句进行查看
* file_instances表不允许使用TRUNCATE TABLE语句

* 表记录内容示例
```
admin@localhost : performance_schema 02:53:40> select * from file_instances where OPEN_COUNT>0 limit 1;
+------------------------------------+--------------------------------------+------------+
| FILE_NAME                          | EVENT_NAME                          | OPEN_COUNT |
+------------------------------------+--------------------------------------+------------+
| /data/mysqldata1/innodb_ts/ibdata1 | wait/io/file/innodb/innodb_data_file |          3 |
+------------------------------------+--------------------------------------+------------+
1 row in set (0.00 sec)
```

* 表定义语句
```
CREATE TABLE `file_instances` (
  `FILE_NAME` varchar(512) NOT NULL,
  `EVENT_NAME` varchar(128) NOT NULL,
  `OPEN_COUNT` int(10) unsigned NOT NULL
) ENGINE=PERFORMANCE_SCHEMA DEFAULT CHARSET=utf8
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/file-instances-table.html

------

上一篇： [cond_instances表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/cond_instances) | 下一篇： [mutex_instances表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/mutex_instances)