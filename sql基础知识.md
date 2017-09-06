<!-- TOC START min:1 max:3 link:true update:true -->
- [关键字](#关键字)
  - [DISTINCT](#DISTINCT)
  - [注释](#注释)
  - [排序](#排序)
  - [IN操作符](#IN操作符)
  - [方括号](#方括号)
  - [创建计算字段](#创建计算字段)
- [分组数据](#分组数据)
  - [SUBSTR](#SUBSTR)
- [联结（join）](#联结（join）)
- [union](#union)
- [视图view](#视图view)
- [创建表](#创建表)
- [存储过程](#存储过程)
- [函数](#函数)
  - [DECODE](#DECODE)
    - [语法](#语法)
  - [NVL空值转换函数](#NVL空值转换函数)
    - [语法：](#语法：)
  - [to_date](#to_date)
  - [COUNT函数](#COUNT函数)

<!-- TOC END -->

# 关键字

## DISTINCT

使用DISTINCT关键字，顾名思义，它指示数据库只返回不同的值

警告：不能部分使用DISTINCT DISTINCT关键字作用于所有的列，不仅仅是跟在其后的那一列。

非常基本的语句往往是容易移植的，但较复杂的语句就不同了。当你针对某个问题寻找SQL解决方案时，一定要记住这一点。

## 注释

使用 `--` （两个连字符）嵌在行内。– 之后的文本就是注释，例如，这用来描述CREATE TABLE语句中的列就很不错。

注释从`/*` _开始，到_ `*/`结束，`/*` _和_ `*/`之间的任何内容都是注释。这种方式常用于给代码加注释，

## 排序

`ORDER BY`

可以使用`ORDER BY`子句进行降序（从Z到A）排序。为了进行降序排序，必须指定`DESC`关键字。

DESC关键字只应用到直接位于其前面的列名。

## IN操作符

为什么要使用`IN`操作符？其优点为： 在有很多合法选项时，`IN`操作符的语法更清楚，更直观

IN的最大优点是可以包含其他SELECT语句，能够更动态地建立WHERE子句。第11课会对此进行详细介绍。

## 方括号
`（[]）`通配符

方括号（[]）通配符用来指定一个字符集，它必须匹配指定位置（通配符的位置）的一个字符。

此通配符可以用前缀字符^（脱字号）来否定。

不要过度使用通配符。如果其他操作符能达到相同的目的，应该使用其他操作符。 在确实需要使用通配符时，也尽量不要把它们用在搜索模式的开始处。把通配符置于开始处，搜索起来是最慢的。 仔细注意通配符的位置。如果放错地方，可能不会返回想要的数据。

## 创建计算字段

需要根据表数据进行诸如总数、平均数的计算。

事实上，只有少数几个函数被所有主要的DBMS等同地支持。

与SQL语句不一样，SQL函数不是可移植的。这表示为特定SQL实现编写的代码在其他实现中可能不正常。


# 分组数据

这一课介绍如何分组数据，以便汇总表内容的子集。这涉及两个新`SELECT`语句子句：`GROUP BY`子句和`HAVING`子句。

`GROUP BY`子句中列出的每一列都必须是检索列或有效的表达式（但不能是聚集函数）。如果在SELECT中使用表达式，则必须在GROUP BY子句中指定相同的表达式。不能使用别名。

`HAVING` 非常类似于 `WHERE`。事实上，目前为止所学过的所有类型的WHERE子句都可以用HAVING来替代。唯一的差别是，WHERE过滤行，而HAVING过滤分组。

HAVING和WHERE的差别 这里有另一种理解方法，WHERE在数据分组前进行过滤，HAVING在数据分组后进行过滤。这是一个重要的区别，WHERE排除的行不包括在分组中。这可能会改变计算值，从而影响HAVING子句中基于这些值过滤掉的分组。

警告：只能是单列 作为子查询的SELECT语句只能查询单个列。企图检索多个列将返回错误。

由于MaxCompute SQL的WHERE关键字无法与合计函数一起使用，可以采用having字句。

```sql
SELECT Customer,SUM(OrderPrice) FROM Orders
GROUP BY Customer
HAVING SUM(OrderPrice)<2000
```

## SUBSTR

`GROUP BY SUBSTR(字段, 1,5)`

# 联结（join）

SQL最强大的功能之一就是能在数据查询的执行中联结（join）表

SQL最强大的功能之一就是能在数据查询的执行中联结（join）表。联结是利用SQL的SELECT能执行的最重要的操作，很好地理解联结及其语法是学习SQL的极为重要的部分。

内联结 目前为止使用的联结称为等值联结（equijoin），它基于两个表之间的相等测试。这种联结也称为内联结（inner join）。其实，可以对这种联结使用稍微不同的语法，明确指定联结的类型。

使用不同类型的联结 迄今为止，我们使用的只是内联结或等值联结的简单联结。现在来看三种其他联结：自联结（self-join）、自然联结（natural join）和外联结（outer join）。

但是，与内联结关联两个表中的行不同的是，外联结还包括没有关联行的行。在使用OUTER JOIN语法时，必须使用RIGHT或LEFT关键字指定包括其所有行的表（RIGHT指出的是OUTER JOIN右边的表，而LEFT指出的是OUTER JOIN左边的表）

使用联结和联结条件 在总结讨论联结的这两课前，有必要汇总一下联结及其使用的要点。 注意所使用的联结类型。一般我们使用内联结，但使用外联结也有效。 关于确切的联结语法，应该查看具体的文档，看相应的DBMS支持何种语法（大多数DBMS使用这两课中描述的某种语法）。 保证使用正确的联结条件（不管采用哪种语法），否则会返回不正确的数据。 应该总是提供联结条件，否则会得出笛卡儿积。 在一个联结中可以包含多个表，甚至可以对每个联结采用不同的联结类型。虽然这样做是合法的，一般也很有用，但应该在一起测试它们前分别测试每个联结。这会使故障排除更为简单。

# union

多数SQL查询只包含从一个或多个表中返回数据的单条SELECT语句。但是，SQL也允许执行多个查询（多条SELECT语句），并将结果作为一个查询结果集返回。这些组合查询通常称为并（union）或复合查询

多数SQL查询只包含从一个或多个表中返回数据的单条SELECT语句。但是，SQL也允许执行多个查询（多条SELECT语句），并将结果作为一个查询结果集返回。这些组合查询通常称为并（union）或复合查询（compound query） “举个例子，假如需要Illinois、Indiana和Michigan等美国几个州的所有顾客的报表，还想包括不管位于哪个州的所有的Fun4All。”

多数好的DBMS使用内部查询优化程序，在处理各条SELECT语句前组合它们。理论上讲，这意味着从性能上看使用多条WHERE子句条件还是UNION应该没有实际的差别。不过我说的是理论上，实践中多数查询优化程序并不能达到理想状态，所以最好测试一下这两种方法，看哪种工作得更好。

可以看到，UNION非常容易使用，但在进行组合时需要注意几条规则。 UNION必须由两条或两条以上的SELECT语句组成，语句之间用关键字UNION分隔（因此，如果组合四条SELECT语句，将要使用三个UNION关键字）。 UNION中的每个查询必须包含相同的列、表达式或聚集函数（不过，各个列不需要以相同的次序列出）。 列数据类型必须兼容：类型不必完全相同，但必须是DBMS可以隐含转换的类型（例如，不同的数值类型或不同的日期类型）。

这一课讲授如何用UNION操作符来组合SELECT语句。利用這個UNION，可以把多条查询的结果作为一条组合查询返回，不管结果中有无重复。使用UNION可极大地简化复杂的WHERE子句，简化从多个表中检索数据的工作。

SELECT语句。利用UNION，可以把多条查询的结果作为一条组合查询返回，不管结果中有无重复。使用UNION可极大地简化复杂的WHERE子句，简化从多个表中检索数据的工作。

# 视图view

视图为虚拟的表。它们包含的不是数据而是根据需要检索数据的查询。视图提供了一种封装SELECT语句的层次，可用来简化数据处理，重新格式化或保护基础数据。

# 创建表

用程序创建表，可以使用SQL的CREATE TABLE语句。需要注意的是，使用交互式工具时实际上就是使用SQL语句。这些语句不是用户编写的，界面工具会自动生成并执行相应的SQL语句（更改已有的表时也是这样）。

# 存储过程

 存储过程的执行远比编写要频繁得多，因此我们先介绍存储过程的执行。执行存储过程的SQL语句很简单，即EXECUTE

# 函数

## DECODE

“初看一下，DECODE 只能做等于测试，但我们通过一些函数或计算替代value

是可以使`DECODE`函数具备大于、小于或等于功能。

有学生成绩表student,现在要用decode函数实现以下几个功能：成绩>85,显示优秀；>70显示良好；>60及格；否则是不及格。 假设student的编号为id,成绩为score,那么： select id, decode(sign(score-85),1,‘优秀’,0,‘优秀’,-1, decode(sign(score-70),1,‘良好’,0,‘良好’,-1, decode(sign(score-60),1,‘及格’,0,‘及格’,-1,‘不及格’))) from student；”

### 语法
``` sql
DECODE(value,if1,then1,if2,then2,if3,then3,…,else)，
-- 表示如果value 等于if1时，DECODE函数的结果返回then1,…,如果不等于任何一个if值，则返回else。
```
## NVL空值转换函数

### 语法：
``` sql
NVL（表达式1，表达式2）
--如果表达式1为空值，NVL返回值为表达式2的值，否则返回表达式1的值。
```

## to_date
用来将两个字符串转换为日期。

## COUNT函数

如果指定列名，则COUNT()函数会忽略指定列的值为空的行，但如果COUNT()函数中用的是星号（*），则不忽略。

``` sql
select name,
count(distinct pid) as num
from emp where youxi='优秀' group by name
```
``` sql
select name,
count(distinct case when youxi='优秀' then pid else null end) as num
from emp group by name
```

## trunc函数

``` sql
trunc(rq,'yyyy') --2011-1-1 返回当年第一天
trunc(rq - 1, 'dd') --2011-3-18 返回当前年月日前一天

-本月
select trunc(sysdate,'mm') from dual;
select last_day(trunc(sysdate)) from dual;
--本季
select trunc(sysdate,'Q') from dual;
select add_months(trunc(sysdate,'Q'),3)-1 from dual;
```

## exists()函数

强调的是是否返回结果集，不要求知道返回什么




## CASE WHEN用法

## month_between

``` sql
months_between(to_date('2000.05.20','yyyy.mm.dd'),to_date('2005.05.20','yyyy.dd')) --负数 If date1 is earlier than date2, then the result is negative.

trunc (months_between (:end_date, :start_date) / 12)

MONTHS_BETWEEN(H.YXQQ,E.YXQQ) BETWEEN 0 AND 24
```

## 更建议不要使用str函数，而使用convert和cast函数


### `convert(目标类型，要转换的数字);`


### `cast(要转换的数字 as 目标类型);`

``` sql
declare @score float;
set @score=1.6;
select convert(varchar(5),@score);
select cast(@score as varchar(5));
```

## ROWNUM

对于rownum来说它是oracle系统顺序分配为从查询返回的行的编号，返回的第一行分配的是1，第二行是2，依此类推，这个伪字段可以用于限制查询返回的总行数，而且rownum不能以任何表的名称作为前缀。

## 分析函数over

``` sql
--drop table tmp_hl_skfp_20170615;
create table tmp_hl_skfp_20170615 tablespace TS_HX_YSPZ_DATA as
select a.rz_nsrsbh, a.skdate, a.skyf, b.fpdm, b.fphm, b.se,b.xf_nsrsbh
  from htjs.rz_skfp_djb@dbl_fwsk_khs a, htjs.rz_fpdkl_mx@dbl_fwsk_khs b
 where a.skdate >= to_date('2016-01-01', 'yyyy-mm-dd')
   and a.skdate < to_date('2017-06-01', 'yyyy-mm-dd')
   and a.fpdm = b.fpdm
   and a.fphm = b.fphm
   and b.rz_rgjz_bz = 'N';
--drop table tmp_hl_skfpnsrxx_20170615;
create table tmp_hl_skfpnsrxx_20170615 tablespace TS_HX_YSPZ_DATA as
select a.*,
       b.djxh,
       b.nsrmc,
       substr(c.swjgmc, 1, 2) ds,
       d.swjg_dm,
       d.swjgmc
  from (select a.*, min(a.skdate) OVER(PARTITION BY a.rz_nsrsbh) zxyf
          from tmp_hl_skfp_20170615 a) a,
       (select b.djxh,
               b.nsrsbh,
               b.shxydm,
               b.nsrmc,
               nvl(b.zgswskfj_dm, b.zgswj_dm) swjg_dm
          from hx_dj.dj_nsrxx b
         where b.yxbz = 'Y'
           and b.nsrmc not like '%车购税%'
           and b.kzztdjlx_dm < '1140') b,
       hx_dm_zdy.dm_gy_swjg c,
       hx_dm_zdy.dm_gy_swjg d
 where (a.rz_nsrsbh = b.nsrsbh or a.rz_nsrsbh = b.shxydm)
   and c.swjg_dm = substr(b.swjg_dm, 1, 5) || '000000'
   and d.swjg_dm = b.swjg_dm;
```

# 临时表

## Oracle中临时表有两种：


### 1) `on commit delete row; --默认选项，在commit的时候将数据删除`


### 2) `on commit preserve row; —在commit的时候将数据保留，会话结束后自动删除。`

``` sql
CREATE TABLE temp_tab as select……;
--比如create，drop等改变表结构的，就不需要写commit（因为内部隐藏了commit）;
insert into temp_tab select……;
commit; --比如update，delete，insert等修改表中数据的需要commit;
```
``` sql
select test into #Temp from table

--oracle 对于 create temporary table as select……

CREATE TABLE temp_tab as

CREATE GLOBAL TEMPORARY TABLE transaction_temp_tab
ON COMMIT DELETE ROWS
AS SELECT * FROM emp WHERE 1=2;

create global temporary table temp2 on commit preserve rows as select * from jjr_tjjr_cyzgxx

--删除
TRUNCATE TABLE temp2
drop table temp2
```

## tablespace

``` sql
create table tmp_hl_skfp_20170615 tablespace TS_HX_YSPZ_DATA as
```


# 杂(+)

## Oracle特有的方法left join

``` sql
select * from a, b where a.id=b.id(+);
```

## Oracle特有的方法right join
``` sql
select * from a, b where a.id(+)=b.id;
```
