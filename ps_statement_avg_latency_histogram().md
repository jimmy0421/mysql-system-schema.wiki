* 显示跟踪performance_schema.events_statements_summary_by_diges表中所有经过标准化格式转换的语句执行平均延迟时间的文本直方图，代表语句平均执行时间分布，通过查询sys.x$ps_digest_avg_latency_distribution视图进行一些数据处理实现
  * 该存储过程执行时无需任何传入参数

* 定义语句（由于定义语句超长，详见如下文件）：


* 示例
```
admin@localhost : sys 12:45:44> call ps_statement_avg_latency_histogram();

| Performance Schema Statement Digest Average Latency Histogram                                                                                                                                                
# 注意，. = 1 unit的意思是一个点号字符代表一个单位，即一个语句（但并不代表次数，如下输出信息中，时间段分布之后紧贴的数字代表语句执行次数），*和#字符串含义以此类推
  . = 1 unit
  * = 2 units
  # = 3 units

(0 - 2ms)  17 | ......
(2 - 3ms)  4  | ....
(3 - 5ms)  3  | ...
(5 - 6ms)  1  | .
(6 - 8ms)  0  | 
(8 - 10ms)  0  | 
(10 - 11ms) 0  | 
(11 - 13ms) 0  | 
(13 - 15ms) 0  | 
(15 - 16ms) 0  | 
(16 - 18ms) 0  | 
(18 - 19ms) 0  | 
(19 - 21ms) 0  | 
(21 - 23ms) 0  | 
(23 - 24ms) 0  | 
(24 - 26ms) 0  | 

  Total Statements: 26; Buckets: 16; Bucket Size: 2 ms;

1 row in set (0.02 sec)

Query OK, 0 rows affected (0.02 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-ps-statement-avg-latency-histogram.html

------

上一篇： [存储过程]() | 下一篇： [存储过程]()