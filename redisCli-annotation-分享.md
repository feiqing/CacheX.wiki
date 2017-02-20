> project: https://github.com/feiqing/Cacher

> wiki: https://github.com/feiqing/Cacher/wiki

---
# I. 快速使用
### Maven
```
<dependency>
  <groupId>com.vdian.redis</groupId>
  <artifactId>redisCli-annotation</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency>
```
---
### 配置:

在Spring配置文件(applicationContext.xml)中加入如下两个配置:

```
<!-- 开启AOP自动代理 -->
<aop:aspectj-autoproxy/>
<!-- 加载com.vdian.redis.annotation.core.CacheManageAspect -->
<context:component-scan base-package="com.vdian.redis.annotation.core"/>
```

---
### 缓存
只需两个注解:

- 在打算使用缓存的方法(如需要查询DB的方法/计算规则复杂的方法)前添加`@Cached`注解
- 在想要当做缓存Key的参数前添加`@CacheKey`注解:

```
@Cached(namespace = "feedcenter", expireTime = CacheExpireTime.ONE_HOUR)
public AuthorFeed getAuthorFeed(@CacheKey(prefix = "feedId:") Long feedId) {
   // ...
}
```

> 这样, 在调用`getAuthorFeed()`方法之前, 就会去先查询一把缓存, 如果缓存命中, 则直接将结果返回. 如果不命中, 再去执行方法并将结果缓存后返回.
如: 以`123`为参数调用`getAuthorFeed()`方法: `CacheManageAspect`就会拼装出`feedId:123`这个Key, 去`feedcenter`这个namespace中查询.

- ~~`namespace`需要写在http://redis.vdian.net/ (日常: http://redis.daily.vdian.net/) 申请(微店内部).~~

---
### 缓存失效
也只需要两个注解:

- 在在需要失效缓存的方法前添加`@CacheInvalid`注解;
- 在想要当做缓存Key的参数前添加`@CacheKey`注解:

```
@CacheInvalid(namespace = "feedcenter")
public int deleteAuthorFeed(@CacheKey(prefix = "feedId:") long feedId, String authorId) {
   // ...
}
```
> 这样, 比如以`123, jifang`这两个参数调用`deleteAuthorFeed()`方法, 就会在执行完`deleteAuthorFeed()`之后, 拼装出Key: `feedId:123`去Redis中将缓存失效

> 注意: 虽然方法还有一个`authorId`参数, 但他并未被`@CacheKey`标注,因此他并不会成为Key的一部分.

> 至于为啥需要在方法执行结束之后失效缓存, 可以参考陈皓博客 [缓存更新的套路](http://coolshell.cn/articles/17416.html) (准备仓促)

---
# II. Annotation注解详解
> **redisCli-annotation包**一共提供三个注解`@Cached`、 `@CacheInvalid`、 `@CacheKey`.

---
### @Cached
```
@Target(value = ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Cached {

    /**
     * @return cache命名空间
     */
    String namespace();

    /**
     * @return cache过期时间. Unit: second
     */
    int expireTime() default CacheExpireTime.FOREVER;

    /**
     * @return 多部分key之间的分隔符(如 part1:part2:part3)
     */
    String keySeparator() default ":";
}
```

属性 | 描述
------- | -------
`namespace` | 用于定位Redis服务器 (必填)
`expireTime` | 缓存过期时间, 单位为**秒**. 在`CacheExpireTime`接口中定义了一些推荐值, 也可自定义 (选填, 默认永不过期)
`keySeparator` | 如果一个Key由多部分构成, 可由`keySeparator`对其进行连接, 详见示例 (选填: 默认为`":"`) |

- 示例

```
@Cached(namespace = "feedcenter", keySeparator="-")
int deleteFeed(@CacheKey(prefix = "feedId:") long feedId, @CacheKey(prefix = "authorId:")String authorId) {
	// ...
}
```

> 由于指定了keySeparator="-", 且参数包含两个`@CacheKey`, 因此如果我们以`123, jifang`两个参数来调用`deleteFeed()`方法, 则最后拼装起来的key为`feedId:123-authorId:jifang`, Key的两个部分以`-`连接.

---

### @CacheInvalid
```
@Target(value = ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface CacheInvalid {

    /**
     * @return cache命名空间
     */
    String namespace();

    /**
     * @return 多部分key之间的分隔符(如 part1:part2:part3)
     */
    String keySeparator() default ":";
}
```
`namespace`与`keySeparator`含义与`@Cached`相同, 只不过是少了一个缓存失效时间(不需要).

---

### @CacheKey
```
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface CacheKey {

    /**
     * @return key前缀(如 参数值为123, 前缀prefix为id, 则本部分key拼装起来就可以是: id123)
     */
    String prefix() default "";

    /**
     * @return 是否是一个批量key, 当要组装的Key参数为Collection(及其子类), 返回值为Collection/Map(及其子类)时需要用到
     */
    boolean batchKey() default false;

    /**
     * @return 当batchKey为true, 且返回值为Collection(及其子类)时使用, 以说明Result对象的哪一个属性与key对应
     */
    String resultExpression() default "";

    /**
     * @return 当想要使用一个对象的某个属性(如User的id属性)作为key时使用(如: keyExpression="id")
     */
    String keyExpression() default "";
}
```

`@CacheKey`是`redis-annotation`包的核心, 封装了Key的拼装/解析规则, 上面的两个注解必须有`@CacheKey`配合才能生效.

属性 | 描述
------- | -------
`prefix` | 指定Key拼装前缀, 目的是防止key冲突, 且便于在后头查看缓存. 详见`prefix`示例 
`batchKey` | 标明该Key是否为一个批量Key, 详见`batchKey`示例
`resultExpression` | 当`batchKey`为`true`且方法返回`Collection`(及其子类)时使用, 详见`batchKey`与`resultExpression`示例 |
`keyExpression` | 如果方法形参为`Object`, 但并不希望将整个`Object`作为Key时使用, 详见`keyExpression`示例 |


---
- `prefix`示例:

```
@Cached(namespace = "feedcenter")
int deleteFeed(@CacheKey(prefix = "feedId:") long feedId) {
	// ...
}
```
> 参数`123`, 由于指定了`prefix`, 则Key为`feedId:123`, 否则裸Key应该为`123`. 使用`prefix`可防止当`namespace`相同时的Key冲突.


---
- `batchKey`与`resultExpression`示例:

```
@Cached(namespace = "feedcenter")
public List<FeedUser> getFeedUsers(@CacheKey(prefix = "userId:", batchKey = true, resultExpression = "id") List<Long> feedIds) {
   // ...
}
```
`batchKey`标定该Key为一个批量Key, 比如以`(1,2,3,4,5)List`为参数调用`getFeedUsers()`方法, 我们的小工具就会拼装出:

```
userId:1
userId:2
userId:3
userId:4
userId:5
```
这**一批Key**去查询缓存, 如果其中只有`userId:1`、`userId:2`、`userId:4`命中缓存, `CacheManageAspect`则会继续以`(3, 5)List`去继续调用`getFeedUsers()`方法, 得到返回结果写入缓存. 最后将缓存查询结果与方法执行结果合并返回.

由于`@CacheKey`中标注了`resultExpression = "id"`, 因此我们可以将返回值`FeedUser`中的`id`属性与Key中的Id值对一一对应起来. 比如以`(1,2,3,4,5)`参数传入, 我们也只会返回id为`(1,2,3,4,5)`的FeedUser对象组成的List.

---
- `batchKey`与没有`resultExpression`示例(Map返回值):

```
@Cached(namespace = "feedcenter")
public Map<Long, FeedUser> getFeedUsers(@CacheKey(batchKey = true) List<Long> feedIds) {
   // ...
}
```
虽然`@CacheKey`中指定了`batchKey`, 但并未指定`resultExpression`, 这是因为方法的返回值为`Map`, 我们默认Map的key![](http://wd.geilicdn.com/6d65e64f4805254158183b946ece6dd9.png)直接对应参数值![](http://wd.geilicdn.com/5925e1a70e19b702da90932b2d3ef8b7.png):

```
Map<Long, FeedUser> = {
	id=1 -> id=1的FeedUser对象;
	id=2 -> id=2的FeedUser对象;
	...
}
```

---
- `keyExpression`示例:

```
@CacheInvalid(namespace = "feedcenter")
public boolean unLike(@CacheKey(keyExpression = "feedId") FeedLike feedLike) {
	// ...
}
```
虽然`@CacheKey`标记的是一个`FeedLike`对象, 但有时我们并不想将整个对象作为Key, 我们希望用他的一个属性如`feedId`作为Key, 因此就可以指定`keyExpression = "feedId"`.

---
# 限制
### 1. batchKey时, 入参id列表与返回对象列表不能一一对应:

```
@Cached(namespace = "feedcenter")
public List<FeedUser> getFeedUsers(@CacheKey(prefix = "userId:", batchKey = true, resultExpression = "id") List<Long> feedIds) {
   // ...
}
```
比如以`(1,2,3)List`调用`getFeedUsers()`方法, 却希望返回`{FeedUser(id=1), FeedUser(id=2), FeedUser(id=3), FeedUser(id=4)}List`的对象列表, 多了一个id为4的FeedUser对象, 这种情况我们无法做到.

---

### 2. 没有`@CacheKey`注解
```
@Cached(namespace = "feedcenter")/@CacheInvalid(namespace = "feedcenter")
public List<FeedUser> getFeedUsers(List<Long> feedIds) {
   // ...
}
```
这样使用会直接抛出异常, Redis缓存不能没有Key.

---
### 3. 多`batchKey`
```
@Cached(namespace = "feedcenter")
public ReturnType getFeedUsers(@CacheKey(batchKey = true) List<Long> feedIds, @CacheKey(batchKey = true) List<Long> authorIds ) {
   // ...
}
```
不支持笛卡尔积, 如果Key是多部分Key(有多个`@CacheKey`注解), 且有多个批量属性(包含多个`batchKey = true`属性), 则在第一次运行时就会抛出异常.

---
### 4. 以Map作为batchKey

```
@Cached(namespace = "feedcenter")
public ReturnType getFeedUsers(@CacheKey(batchKey = true) Map<Long, FeedUser> map) {
   // ...
}
```
这种希望以Map的KeySet拼装Key列表的用法还不支持, 我们争取在下一期加入.

---

### 5. 各类怪异的内部类(如Arrays.ArrayList/Collections.SingleList)
这类Collection并没有构造方法, 暂时还不能支持.

---
### 6. 缓存更新


