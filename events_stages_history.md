* events_stages_history表包含每个线程最新的N个阶段事件。 在server启动时，N的值会自动调整。 如果要显式设置N值大小，可以在server启动之前设置系统变量performance_schema_events_stages_history_size的值。stages事件在执行结束时才添加到events_stages_history表中。 当添加新事件到events_stages_history表时，如果events_stages_history表已满，则会丢弃对应线程较旧的事件
* events_stages_history与events_stages_current表结构相同
* 允许使用TRUNCATE TABLE语句
* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/events-stages-history-table.html

------

上一篇： [events_stages_current表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/events_stages_current) | 下一篇： [events_stages_history_long表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/events_stages_history_long)