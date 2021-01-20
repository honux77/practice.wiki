# Logback 

## gradle

```
// https://mvnrepository.com/artifact/ch.qos.logback/logback-classic
compile group: 'ch.qos.logback', name: 'logback-classic', version: '1.2.3'
```

## logback.xml

- 프로젝트 리소스(`sources/main/resources`) 디렉토리에 복사한다.
- 로그 수준은 trace → debug → info → warn → error 로 낮은 레벨로 설정하면 그 이상 레벨의 로그가 함께 보인다.
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration>
<configuration>
	<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
		<!-- encoders are assigned the type
             ch.qos.logback.classic.encoder.PatternLayoutEncoder by default -->
		<encoder>
			<pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
		</encoder>
	</appender>

	<!-- 자바 패키지별 log level을 설정한다. -->
	<logger name="webserver" level="debug" />

	<root level="info">
		<appender-ref ref="STDOUT" />
	</root>
</configuration>
```

## sample

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
   
public class Foo {
  static final Logger logger = LoggerFactory.getLogger(Foo.class);
  
  public void doIt() {
    logger.debug("Did it again!");
  }
}
```