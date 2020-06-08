* events_waits_history_long表包含最近的N个等待事件（所有线程的事件）。在server启动时，N的值会自动调整。 如果要显式设置这个N大小，可以在server启动之前调整系统参数performance_schema_events_waits_history_long_size的值。等待事件需要执行结束时才会被添加到events_waits_history_long表中（没有结束时保存在events_waits_current表），当添加新事件到events_waits_history_long表时，如果该表已满，则会丢弃该表中较旧的事件。
* events_waits_history_long与events_waits_current表结构相同
* 允许使用TRUNCATE TABLE语句
* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/events-waits-history-long-table.html

------

上一篇： [events_waits_history表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/events_waits_history) | 下一篇： [events_stages_current表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/events_stages_current)