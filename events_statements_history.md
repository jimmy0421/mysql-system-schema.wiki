* events_statements_history表包含每个线程最新的N个语句事件。 在server启动时，N的值会自动调整。 要显式设置N的大小，可以在server启动之前设置系统变量performance_schema_events_statements_history_size的值。 statement事件执行完成时才会添加到该表中。 当添加新事件到该表时，如果对应线程的事件在该表中的配额已满，则会丢弃对应线程的较旧的事件
* events_statements_history与events_statements_current表结构相同
* 允许使用TRUNCATE TABLE语句
* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/events-statements-history-table.html

------

上一篇： [events_statements_current表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/events_statements_current) | 下一篇： [events_statements_history_long表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/events_statements_history_long)