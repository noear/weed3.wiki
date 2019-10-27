### Weed3 一个微型ORM框架（只有0.1Mb哦）
[源码：https://github.com/noear/weed3](https://github.com/noear/weed3)
[源码：https://gitee.com/noear/weed3](https://gitee.com/noear/weed3)

##### 查询可是个复杂的话题了，可能我们80%的数据库处理都在查询。
##### 今天先讲讲weed3的查询能输出什么?
* 1.1.快捷查询数量
```java
db.table("user_info").where("user_id<?", 10).count();
```
* 1.2.快捷查询是否存在
```java
db.table("user_info").where("user_id<?", 10).exists();
```

* 2.1.查询一行的一个字段，输出单值
```java
bool val = db.table("user_info")
             .where("user_id=?", 10)
             .select("sex").getValue(false); //设个默认值为：false
```
* 2.2.查询多行的一个字段，输出数组
```java
List<String> ary = db.table("user_info")
             .where("user_id=?", 10)
             .select("mobile").getArray("mobile");
```
* 3.1.查询一行，输出map
```java
Map<String,Object> map = db.table("user_info")
             .where("user_id=?", 10)
             .select("*").getMap(); 
```
* 3.2.查询多行，输出map list
```java
List<Map<String,Object>> list = db.table("user_info")
             .where("user_id>?", 10).limit(20) //限20条记录
             .select("*").getMapList(); 
```
* 4.1.查询一行，输出entity
```java
UserModel m = db.table("user_info")
             .where("user_id=?", 10)
             .select("*").getItem(UserModel.class); 

//用户模型（我统叫它模型）
//这里写了最简单的格式，可以改为bean风格
public class UserModel{
    public String name;
    public String mobile;
    public int sex;
}
```
* 4.2.查询多行，输出entity list
```java
List<UserModel> list = db.table("user_info")
             .where("user_id>?", 10).limit(0,20) //分页取20行
             .select("*").getList(UserModel.class); 
```
##### 那还能再输出什么？
* 1.select("...") 返回的是一个：IQuery
```java
public interface IQuery extends ICacheController<IQuery> {
     long getCount() throws SQLException;
     Object getValue() throws SQLException;
     <T> T getValue(T def) throws SQLException;

     Variate getVariate() throws SQLException;
     Variate getVariate(Act2<CacheUsing,Variate> cacheCondition) throws SQLException;

     <T extends IBinder> T getItem(T model) throws SQLException;
     <T extends IBinder> T getItem(T model, Act2<CacheUsing, T> cacheCondition) throws SQLException;


     <T extends IBinder> List<T> getList(T model) throws SQLException;
     <T extends IBinder> List<T> getList(T model, Act2<CacheUsing, List<T>> cacheCondition) throws SQLException;

     <T> T getItem(Class<T> cls) throws SQLException;
     <T> T getItem(Class<T> cls,Act2<CacheUsing, T> cacheCondition) throws SQLException;

     <T> List<T> getList(Class<T> cls) throws SQLException;
     <T> List<T> getList(Class<T> cls,Act2<CacheUsing, List<T>> cacheCondition) throws SQLException;

     DataList getDataList() throws SQLException;
     DataList getDataList(Act2<CacheUsing, DataList> cacheCondition) throws SQLException;
     DataItem getDataItem() throws SQLException;
     DataItem getDataItem(Act2<CacheUsing, DataItem> cacheCondition) throws SQLException;

     List<Map<String,Object>> getMapList() throws SQLException;
     Map<String,Object> getMap() throws SQLException;

     <T> List<T> getArray(String column) throws SQLException;
}

```
* 2.其中 getDataList() 返加的是 DataList，它有一些类型转换接口：
```java
/** 将所有列转为类做为数组的数据（类为：IBinder 子类） */
List<T> toList(T model);
/** 将所有列转为类做为数组的数据 */
List<T> toEntityList(Class<T> cls);
/** 选1列做为MAP的key，并把行数据做为val */
Map<String,Object> toMap(String keyColumn);
/** 选两列做为MAP的数据 */
Map<String,Object> toMap(String keyColumn,String valColumn);
/** 选一列做为SET的数据 */
Set<T> toSet(String column)
/** 选一列做为数组的数据 */
List<T> toArray(String columnName)
/** 选一列做为数组的数据 */
List<T> toArray(int columnIndex)
/** 转为json字符串 */
String toJson();
```
* 3. 其中 getVariate() 返回的是 Variate，也提供了些转换接口
```java
T value(T def);
double doubleValue(double def);
long longValue(long def);
int intValue(int def);
String stringValue(String def);
```
###### [下一篇：2.3.2.查询之条件](https://www.jianshu.com/p/0114b811ffb7)
