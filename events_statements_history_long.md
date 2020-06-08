* events_statements_history_long表包含最近的N个语句事件。在server启动时，N的会值自动调整。 要显式设置N的大小，可以在server启动之前设置系统变量performance_schema_events_statements_history_long_size的值。 statement事件需要执行结束时才会添加到该表中。 当添加新事件到该表时，如果该表的全局配额已满，则会丢弃该表中较旧的事件
* events_statements_history_long与events_statements_current表结构相同
* 允许使用TRUNCATE TABLE语句
* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/events-statements-history-long-table.html

------

上一篇： [events_statements_history表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/events_statements_history) | 下一篇： [prepared_statements_instances表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/prepared_statements_instances)