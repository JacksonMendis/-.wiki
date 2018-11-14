- reids-sping-session
```
@EnableRedisHttpSession 
public class Config {

	@Bean
	public LettuceConnectionFactory connectionFactory() {
		return new LettuceConnectionFactory(); 
	}
}
```
- @EnableRedisHttpSession
> 创建一个springBean name"springSessionRepositoryFilter" 
- RedisConnectionFactory 
> 创建一个RedisConnectionFactory 的实现类

##  HttpSession with JDBC
略

## spring session  如何集成 java HttpSession
1.写一个包装器类

