### 创建数据库

```sql
create database [if not exists] 库名;
如：create database table1;
```

### 删除数据库

```sql
drop database 库名;
如：drop database table1;
#注意：数据库里如果含有表的话，无法删除，执行命令会报错
```

### 查看所有数据库

```sql
show databases|schemas;
```

### 查看某个数据库信息

```sql
describe database 库名;
如：describe database table1;
```

### 切换数据库

```sql
use 库名;
如：use table1;
```