## elastic-job
http://dangdangdotcom.github.io/elastic-job/
## 使用说明：
http://dangdangdotcom.github.io/elastic-job/post/user_guide/
 
## 快速使用：
### pom依赖
```xml
<!-- job schedule -->
<!-- 引入elastic-job核心模块 -->
<dependency>
<groupId>com.dangdang</groupId>
<artifactId>elastic-job-core</artifactId>
<version>1.0.6</version>
</dependency>
<!-- 使用springframework自定义命名空间时引入 -->
<dependency>
<groupId>com.dangdang</groupId>
<artifactId>elastic-job-spring</artifactId>
<version>1.0.6</version>
</dependency>
```
### spring配置：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
 xmlns:context="http://www.springframework.org/schema/context"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:reg="http://www.dangdang.com/schema/ddframe/reg"
    xmlns:job="http://www.dangdang.com/schema/ddframe/job"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
                        http://www.springframework.org/schema/beans/spring-beans.xsd
                        http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.1.xsd
                        http://www.dangdang.com/schema/ddframe/reg
                        http://www.dangdang.com/schema/ddframe/reg/reg.xsd
                        http://www.dangdang.com/schema/ddframe/job
                        http://www.dangdang.com/schema/ddframe/job/job.xsd
                        ">                 
    <context:property-placeholder location="/WEB-INF/env/env.properties" ignore-unresolvable="true"/>    
    <!--配置作业注册中心 -->
    <reg:zookeeper id="taskRegCenter" serverLists="${zk.hosts}" namespace="${app_name}-job" baseSleepTimeMilliseconds="1000" maxSleepTimeMilliseconds="3000" maxRetries="3" />
    <!-- 配置作业-->
    <!-- 每天的1点30分执行, 删除已经过期的用户优惠券 -->
    <job:bean id="deleteExpiredUserCouponTask" class="com.qccr.marketcenter.biz.quartz.DeleteExpiredUserCouponTask" overwrite="true" misfire="false" regCenter="taskRegCenter" cron="0 30 1 * * ?" shardingTotalCount="1"/>
</beans>
```
### task类实现：
```java
/**
 * 删除用户过期的优惠券数据
 *
 * @author xuhaifeng@qccr.com
 * @since Revision:1.0.0, Date: 2016年1月25日 下午4:57:48 
 */
@Service
public class DeleteExpiredUserCouponTask extends AbstractSimpleElasticJob {

    private static final Logger   logger = LoggerFactory
                                             .getLogger(DeleteExpiredUserCouponTask.class);
    @Resource
    private UserCouponService userCouponService;

    /**
     * 更新过期的营销活动状态为下线
     * 目前是多机执行，业务上如果出现两样的数据后者直接抛出异常，忽略。
     * 
     * 每天的1点30分执行
     */
	@Override
	public void process(JobExecutionMultipleShardingContext shardingContext) {
        if (logger.isInfoEnabled()) {
            logger.info("开始执行定时任务，删除过期的用户优惠券数据");
        }
        try {
        	long start = System.currentTimeMillis();
            int count = userCouponService.deleteExpiredUserCoupons();
            if (logger.isInfoEnabled()) {
                logger.info("删除过期的用户优惠券数据成功，更新条数count=" + count+", cost=" + (System.currentTimeMillis() - start));
            }
        } catch (Exception e) {
            logger.error("删除过期的用户优惠券数据发生异常", e);
        }
	}

}
```
如果出现类的方法找不到是jar包冲突，请排查冲突的jar包
## 注意事项：
 1.  变量替换
spring配置中必须有context的下面配置，因为elastic-job-spring中会取PropertySourcesPlaceholderConfigurer类型的配置。
 <context:property-placeholder location="/WEB-INF/env/env.properties" ignore-unresolvable="true"/> 

2. bean注解引用 
@Service
task执行类要添加Service注解
 
3.  job:bean 的misfire配置
misfire="false"
false为withMisfireHandlingInstructionDoNothing模式，启动后，等待调度时间点时才执行。
true[默认值]为withMisfireHandlingInstructionFireAndProceed模式，每次启动时，会立即执行任务。
可参考：http://my.oschina.net/chenleijava/blog/109904

4. 分片数量（分片数*每片处理线程数[默认为1]为 并发数量）：
shardingTotalCount="1"