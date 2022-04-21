### load

```sql
load data [local] inpath '数据文件路径' [overwrite] into table 表名
如：
load data inpath 'file:///root/hive/project/datas/1.txt' into table t1;
路径：
相对路径: projcet/datas
绝对路径: /root/hive/project/datas
完整url: hdfs://master:9000/root/hive/project/datas
(如果指定的是一个文件夹，那么会对整个文件夹的文件进行复制或者移动)
overwrite：
使用overwrite关键字，则目标表（或者分区）中的内容会被删除，然后再将filepath指定的文件或者目录的内容添加到表/分区中
如果目标表（分区）已经有一个文件，并且文件名和filepath中的文件名冲突，那么现有的文件会被新文件所替代
```

### insert

```sql
普通插入:将一张表的查询结果插入到另一张表中
insert into|overwrite table 目标表 select 要查询的字段 from 原始表;
如：
insert into|overwrite table t2 select * from t1;

多重插入:将同一张表的不同字段插入到不同的表中
from 原始表 insert into|overwrite table 目标表1 select 要查询的字段 insert into|overwrite table 目标表2 select 要查询的字段;
如：
from student insert overwrite table id_table select id insert overwrite table name_table select name;
//将t1表中的id字段插入到id_table表中，将t1表中的name字段插入到name_table表中

动态分区插入:将一张表的数据按照某个字段的值插入到另一张表的不同分区中
#分区字段要放在select字段的最后
insert into|overwrite table 目标表 partition (分区字段名) select 要查询的字段,分区字段 from 原始表;
注意：动态分区插入之前要先开启动态分区功能，并且设置动态分区的模式
#开启动态分区功能，默认false关闭
set hive.exec.dynamic.partition=true;
#动态分区的模式，默认是strict，表示必须指定至少一个分区为静态分区，nonstrict模式表示允许所有的分区字段都可以使用动态分区
set hive.exec.dynamic.partition.mode=nonstrict;
如：
insert overwrite table ct_student partition (country) select id,name,country from student;
案例：
需求:将student中的数据按照国家(country),插入到目标ct_student的相应分区中
数据:
1,xiaoming,China
2,xiaohong,USA
3,xiaojun,China
4,xiaomei,UK
5,xiaolei,China
原始表:
create table student(id int, name string, country string) row format delimited fields terminated by ",";
load data local inpath '/export/servers/hive/datas/student.txt' into table student;
目标表:
create table ct_student(id int, name string) partitioned by (country string);
动态插入:
insert overwrite table ct_student partition (country) select id,name,country from student;
查询分区数据:
select * from ct_student where country='China';
查询所有数据
select * from ct_student;
注意:分区字段的值不能为中文，不会报错，但数据导不进去，而且数据表和数据库都删不了，只能去mysql把hive的元数据库删掉，
再把tmp文件删掉，再把hdfs上的hive文件都删掉，最后重新初始化就行了
#如果遇到以时间作为分区的，可以根据substr(字段名,1,5)来切割一部分来作为分区字段（1:要切割的起始位置，5:要切割的末位置）
```

### select

```sql
order by (字段名) [desc]:
会对输入做全局排序，因此只有一个reducer，会导致当输入规模较大时，需要较长的的计算时间
如：
select * from table1 order by(stu_id) desc;

sort by (字段名) [desc]:
不是全局排序，其在数据进入reducer前完成排序。因此,如果用sort by 进行排序，并且设置mapred.reduce.tasks>1,
则sort by只保证每个reducer的输出有序，不保证全局有序
如:
select * from table1 sort by(stu_id) desc;

cluster by (分桶字段):
根据分桶字段查询数据
#分桶查询之前需要开启分桶功能和设置分桶个数
set hive.enforce.bucketing = true;
set mapreduce.job.reduces=4;
如:
select * from table1 cluster by (stu_id);

注意:
cluster by和sort by不能同时出现
对某列进行分桶的同时，根据另一列进行排序
distribute by + sort by
总结：cluster(分且排序，字段必须一样)== distribute(分)+ sort(排序)（字段可以不一样）
```

### join

```sql
hive支持等值连接(a.id=b.id),不支持非等值连接(a.id>b.id),因为非等值连接非常难转化到map/reduce任务。另外，hive支持多两个以上表之间的join。

内关联(inner join):
将两个或以上的表的字段相同的内容关联到一个表里
如:select * from t1 inner join t2 on t1.id=t2.id;

左外关联(left join):
以join左边的表为标准进行连接（即保留左边表的字段值，右边表不符合on条件的用null表示）
如:select * from t1 left join t2 on t1.id=t2.id;

右外关联(right join):
以join右边的表为标准进行连接（即保留右边表的字段值，左边表不符合on条件的用null表示）
如:select * from t1 right join t2 on t1.id=t2.id;

全外关联(full outer join):
两个表连接，表留所有字段的值，不符合on条件的用null表示
如:select * from t1 full outer join t2 on t1.id=t2.id;

left semi join子查询
select * from t1 left semi join t2 on t1.id=t2.id;
相当于：
select t1.id,t1.name from t1 where t1.id in (select t2.id from t2);(效率低)
select t1.id,t1.name from t1 join t2 on (t1.id=t2.id);
select * from t1 inner join t2 on t1.id=t2.id;

```