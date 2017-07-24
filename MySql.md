

----## ## ## ## ## 2017/07/24

````````
bit_and()     逻辑与运算
bit_or()      逻辑或运算
bit_count()   计算二进数中的包含1的个数（例如：1001 result:2  1101 result:3）

使用bit_or() 和 bit_count() 计算去除分组后的非重复数据的数量
场景：有表 t 如下
     year    month    day 
     2017    2        10
     2017    2        20
     2017    3        11
     2017    3        11
     2017    3        22
需求：查询各个 year month 所包含的 day 的个数
思想：相同的两个数进行逻辑或（与）运算结果不变, 1 左移 day 位后进行逻辑或运算（逻辑与不行 因为 1 and 0 result:0 导致数量丢失)
方案：SELECT year , month , bit_count( bit_or( 1<<day ) ) days FROM t GROUP BY year , month;# # # ********
````````
----

