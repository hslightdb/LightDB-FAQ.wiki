mysql到lightdb迁移容易出现的一个不兼容是mysql类型，有些类型不能直接映射到lightdb，需要在迁移前特别分析，查询information_schema.columns的DATA_TYPE字段。如下：
* 原mysql         迁移后lightdb默认            选项
* tinyint         smallint/boolean            REPLACE_AS_BOOLEAN   0 #设置为1 number(1) 转换成 boolean, 要指定为0，默认tinyint
* double          numeric/double              配置文件中type double to numeric指定，默认double
