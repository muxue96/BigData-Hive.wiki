### hive参数配置

```sql
-e从命令行执行指定的HQL
如：hive -e 'show databases'
-f执行HQL脚本（脚本后缀名：sql）
如：hive -f file:///export/servers/hive/datas/HQL.sql
```

### hive参数配置方式

```sql
对于一般参数
配置文件（全局有效）
用户自定义配置文件：hive-site.xml
默认配置文件：hive-default.xml
#用户自定义配置参数会覆盖默认配置
另外，hive也会读入Hadoop的配置，因为Hive是作为Hadoop的客户端启动的，Hive的配置会覆盖Hadoop的配置
配置文件的设定对本机启动的所有Hive进程都有效

命令行参数（对hive启动实例有效）
启动Hive(客户端或server方式)时，可以在命令行添加-hiveconf来设定参数
如：hive -hiveconf hive.execution.engine=spark
设定对本次启动的session（对于Server方式启动，则是所有请求的Sessions）

参数声明（对hive的连接session有效）
可以在HQL中使用set关键字设定参数，这一设定的作用域也是session级的。
如：set hive.exec.dynamic.partition=true;

#注意:作用域范围逐级递减，优先级逐级递增
```