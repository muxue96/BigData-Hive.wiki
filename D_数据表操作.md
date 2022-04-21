### 创建普通表

```sql
create table [if not exists] 表名(列名 数据类型,···);
[row format delimited] #指定内置分隔符
	[fields terminated by '分隔符'] #指定字段之间的分割符
	[collection items terminated by '分隔符'] #指定集合之间的分割符
	[map keys terminated by '分隔符'] #指定映射之间的分割符
如:
#不指定分割符
create table t1(id int,name string);
#指定字段之间的分割符为','
create table t2(id int,name string) row format delimited fields terminated by ',';
#指定集合之间的分割符为','
create table t3(home array<string>) row format delimited collection items terminated by ',';
#指定映射之间的分割符为':'
create table t4(hobby map<string,string>) row format delimited map keys terminated by ':';
```

### 创建分区表

```sql
create table [if not exists] 表名(列名 数据类型,···);
	[partitioned by (分区字段名 数据类型)] #单分区，
	[partitioned by (分区字段名 数据类型,分区字段名 数据类型)] #双分区
注意：分区字段不能够在表中存在，分区字段是一个虚拟的字段
如:
#创建以country为字段的分区表
create table t1(id int,name string) partitioned by (country string);
#分区表导入数据
load data inpath 'file:///export/servers/hive/datas/1.txt' into table t1 partition(county='USA');
```

### 创建分桶表

```sql
create table [if not exists] 表名(列名 数据类型,···);
	[clustered by(分桶字段名)]
注意：分桶字段是已经存在表中的字段，且在创建分桶表之前要先开启分桶功能和设置分桶个数
set hive.enforce.bucketing = true; #开启分桶功能，默认是false
set mapreduce.job.reduces=4;#设置桶表个数
如:
#创建以country为字段的分桶表
create table t1(id int,name string,country string) clustered by (country);
#分桶表导入数据
insert overwrite table t2 select * from t1 cluster by(country); #(分桶表是导入另一个表的查询的结果)

load data方式不能够导成分桶表的数据，没有分桶效果原因在于load本质上相当于hive去帮我们执行:hadoop fs -put
```

### 创建外部表

```sql
create [external] table [if not exists] 表名(列名 数据类型,···);
	[location '数据的hdfs文件路径']
#external表明外部表
如:
create external table t1(id int,name string,country string) location '/datas/1.txt';
注意：创建内部表时，不加external关键字的都是内部表，创建内部表时，会将数据移动到数据仓库指定的路径，创建外部表时，
仅记录数据所在路径，不会对数据的位置做任何改变；在删除表时，内部表的元素据和数据都会被删除，而外部表只删除元数据，不删除数据。

```

### 修改表

```sql
添加分区：
单分区
alter table 表名 add partition (分区字段='要添加的分区字段值');//一次添加一个分区
alter table 表名 add partition (分区字段='要添加的分区字段值1') partition (分区字段='要添加的分区字段值2');//一次添加多个分区
双分区
alter table 表名 add partition (分区字段1='要添加的分区字段值',分区字段2='要添加的分区字段值');
添加分区并设置数据：
alter table 表名 add partition (分区字段='分区字段值') location '数据的hdfs路径';
alter table 表名 add partition (分区字段='分区字段值1') location '数据的hdfs路径' partition (分区字段='分区字段值2') location '数据的hdfs路径';
删除分区：
alter table 表名 drop if exists partition (分区字段 ='要删除的分区字段值');//一次删除一个分区
alter table 表名 drop if exists partition (分区字段 ='要删除的分区字段值1'),partition (分区字段='要添加的分区字段值2');//一次删除多个分区
修改分区：
alter table 表名 partition (分区字段='要修改的分区字段值') rename to partition (分区字段='要修改的分区字段值');
添加列：
alter table 表名 add|replace columns (字段名 字段类型);
注：add 是代表新增的一个字段，新增字段位置在所有列后面(partition列前)，replace 则是表示替换表中的所有字段;
修改列：
alter table 表名 change a(旧字段名) a1(新字段名) int(字段类型);
alter table 表名 change a(旧字段名) a1(新字段名) int(字段类型); //把修改后的a1字段放到b字段后面
alter table 表名 change a(旧字段名) a1(新字段名) int(字段类型); first//把修改后的a1字段放到第一列
表重命名：
alter table 旧表名 rename 新表名;
```

### 删除表

```sql
drop table 表名;
```

### 查看表

```sql

#显示当前数据据库的所有表
show tables;
#显示表分区信息，不是分区表执行报错
show partitions 表名;
#显示当前版本hive支持的所有方法
show functions;
#查看表信息
desc extended 表名;
#查看表信息（格式化美观）
desc formatted 表名;
```