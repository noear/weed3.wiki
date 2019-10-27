### Weed3 一个微型ORM框架（只有0.1Mb哦）
[源码：https://github.com/noear/weed3](https://github.com/noear/weed3)
[源码：https://gitee.com/noear/weed3](https://gitee.com/noear/weed3)

> 纯java使用时，有三大接口可用：`db.table(..), db.call(..), db.sql()`。一般使用`db.table(..)`接口进行链式操作居多。它的接口采用与SQL映射的方式命名。。。使用的人，容易想到能有哪些链式接口。像：`.where(..) .and(..) .innerJoin(..) `等...

> 链式操作的套路：
以 `db.table(..)` 开始。
以 `.update(..)` 或 `.insert(..)` 或 `.delete(..)` 或 `.select(..)`。
其中`.select(..)` 会返回`IQuery`接口，提供了各种类型结果的选择。

##### 首先，添加meven依赖
```xml
<dependency>
  <groupId>org.noear</groupId>
  <artifactId>weed3</artifactId>
  <version>3.2.1.5</version>
</dependency>

<!-- 数据库连接器，我就不管了 -->
```
##### 然后，实例化数据库上下文对象
* 所有weed3的操作，都是基于DbContext。所以要先实列化一下。。。
1. 需要有配置，可以在`application.properties`获取，可以通过配置服务获取，可以临时手写一下。。
> 如果是 Spring 框架，可以通过注解获取配置
如果是 solon 框架，可以通过注解 或 Aop.prop().get("xxx")获取配置

2.有配置之后开始实列化DbContext。这里临时手写一下。
```java
//使用proxool线程池配置的示例（好像现在不流行了）
DbContext db  = new DbContext("user","proxool.xxx_db"); 

//使用DataSource配置的示例（一般使用连接池框架时用；推荐 Hikari 连接池）
//下行demo里用的正是 Hikari 连接池
DbContext db  = new DbContext("user",new HikariDataSource(...)); 

//还有就是用url,username,password
DbContext db  = new DbContext("user","jdbc:mysql://x.x.x:3306/user","root","1234");

/* 我平时都用配置服务，所以直接由配置提供数据库上下文对象。 */
```
##### 现在，开始做简单的数据操作
* 常规查询操作
```java
//统计小于10的用户数量
long num = db.table("user_info").where("user_id<?", 10).count();

//检查用户是不是存在
bool rst = db.table("user_info").where("user_id=?", 10).exists();

//获取用户性别
int sex = db.table("user_info").where("user_id=?", 10)
            .select("sex").getValue();

//获取一个用户信息
UserModel mod = db.table("user_info").where("user_id=?", 10).and("sex=1")
                  .select("*").getItem(UserModel.class);
```
* 再来一把全套的"增删改查"
```java
//简易.增
db.table("test").set("log_time", "$DATE(NOW())").insert();

//简易.删
db.table("test").where("id=?",1).delete();

//简易.改
db.table("test").set("log_time", "$DATE(NOW())").where("id=?",1).update();

//简易.查
var map = db.table("test").where("id=?",1).select("*").getMap();
```

这是一个简单的开始，希望能有个好的印象。

###### [下一集：2.2.细讲插入和更新](https://www.jianshu.com/p/7f315608652d)
