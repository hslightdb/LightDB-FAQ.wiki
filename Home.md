- LightDB 是否大小写敏感，需要查询的字段有大写等

  ```
  答：LightDB 中默认是大小写不敏感,表名、字段名等不区分大小写,大写字母会自动转换为小写字母。
  需要使用大写字母时需要使用双引号或借助函数。例：select id as "ID" from test，
  这样查询的id列名会转为ID。
  ```

- LightDB 对应MySQL和Oracle中的BLOB类型转化过程中出现异常（不良的类型值Long）等问题

  ```
  答：LightDB对应MySQL和Oracle中的BLOB类型为 bytea，
  出现异常（不良的类型值Long）等，需要将bytea对应的jdbcType设置为BINARY。
  ```

- LightDB 是否可以代替MongoDB存储JSON等数据类型问题

  ```
  答：LightDB可以代替MongoDB存储JSON等数据，对应的类型为json和jsonb，
  具体等使用可咨询官方答疑群。
  ```

  

