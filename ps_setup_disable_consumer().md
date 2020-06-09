* 禁用指定consumers，通过修改performance_schema.setup_consumers表，调用时传入值作为name字段值，修改enabled字段为NO实现，返回一个被关闭的consumers数量（已经处于关闭状态的consumers不会计数，因为是使用ROW_COUNT()函数作为返回值，该函数只记录发生变更的行）
  * 传入的参数字符串使用 like ％consumer％;的形式模糊匹配setup_consumers表的name字段

* 参数：
  * consumer VARCHAR(128)：匹配consumers名称的值，通过使用like ％consumer％;的形式模糊匹配setup_consumers表的name字段执行UPDATE操作，注意，如果传入值为''空值，则会匹配到所有的consumers

* 定义语句
```
DROP PROCEDURE IF EXISTS ps_setup_disable_consumer;

DELIMITER $$

CREATE DEFINER='root'@'localhost' PROCEDURE ps_setup_disable_consumer (
        IN consumer VARCHAR(128)
    )
    COMMENT '
            Description
            -----------

            Disables consumers within Performance Schema 
            matching the input pattern.

            Parameters
            -----------

            consumer (VARCHAR(128)):
              A LIKE pattern match (using "%consumer%") of consumers to disable

            Example
            -----------

            To disable all consumers:

            mysql> CALL sys.ps_setup_disable_consumer(\'\');
            +--------------------------+
            | summary                  |
            +--------------------------+
            | Disabled 15 consumers    |
            +--------------------------+
            1 row in set (0.02 sec)

            To disable just the event_stage consumers:

            mysql> CALL sys.ps_setup_disable_comsumers(\'stage\');
            +------------------------+
            | summary                |
            +------------------------+
            | Disabled 3 consumers  |
            +------------------------+
            1 row in set (0.00 sec)
            '
    SQL SECURITY INVOKER
    NOT DETERMINISTIC
    MODIFIES SQL DATA
BEGIN
    UPDATE performance_schema.setup_consumers
      SET enabled = 'NO'
    WHERE name LIKE CONCAT('%', consumer, '%');

    SELECT CONCAT('Disabled ', @rows := ROW_COUNT(), ' consumer', IF(@rows != 1, 's', '')) AS summary;
END$$

DELIMITER ;
```

* 示例（见存储过程comment部分，下文中凡是存储过程定义语句带comment的使用示例都参考comment部分，不再熬述）
* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-ps-setup-disable-consumer.html

------

上一篇： [ps_setup_disable_background_threads()存储过程](https://github.com/xiaoboluo768/mysql-system-schema/wiki/ps_setup_disable_background_threads()) | 下一篇： [ps_setup_disable_instrument()存储过程](https://github.com/xiaoboluo768/mysql-system-schema/wiki/ps_setup_disable_instrument())