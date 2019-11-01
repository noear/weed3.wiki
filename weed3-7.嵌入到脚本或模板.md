### Weed3 一个微型ORM框架（只有0.1Mb哦）
[源码：https://github.com/noear/weed3](https://github.com/noear/weed3)
[源码：https://gitee.com/noear/weed3](https://gitee.com/noear/weed3)

##### 嵌入到脚本引擎
* 嵌入到javascript引擎（nashorn）
```java
ScriptEngineManager scriptEngineManager = new ScriptEngineManager();
ScriptEngine _eng = scriptEngineManager.getEngineByName("nashorn");
Invocable _eng_call = (Invocable)_eng;
_eng.put("db", db);
```
```javascript
var map = db.table("test").where('id=?',1).getMap();
```
* 嵌入到groovy引擎
```java
ScriptEngineManager scriptEngineManager = new ScriptEngineManager();
ScriptEngine _eng = scriptEngineManager.getEngineByName("groovy");
Invocable _eng_call = (Invocable)_eng;
_eng.put("db", db);
```
```groovy
def map = db.table("test").where('id=?',1).getMap();
```
##### 嵌入到模板引擎
* 嵌入到Freemarker引擎
```xml
<#assign tag_name=ctx.param('tag_name','') />
<#assign tags=db.table("a_config").where('label=?',label).groupBy('edit_placeholder').select("edit_placeholder as tag").getMapList() />
<!DOCTYPE HTML>
<html>
<head>
...
```
###### 基于weed3 的弱类型特性，可以嵌入很多语言中使用；或者完成跨平台实现
