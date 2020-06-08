* events_transactions_history_long表包含全局最近的N个事务事件。在server启动时，N的值会自动调整。 要显式设置N的大小，可以在server启动之前设置系统变量performance_schema_events_transactions_history_long_size的值。事务事件在执行完之前不会添加到该表中。当添加新事务事件时，如果该表已满，则会丢弃较旧的事件
* events_transactions_history_long与events_transactions_current表结构相同
* 允许使用TRUNCATE TABLE语句
* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/events-transactions-history-long-table.html

------

上一篇： [events_transactions_history表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/events_transactions_history) | 下一篇： [connection tables](https://github.com/xiaoboluo768/mysql-system-schema/wiki/connection-tables)