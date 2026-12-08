<div align="center">

# Spring Framework Knowledge Base

**A deep, hands-on guide to the Spring ecosystem, from the IoC container to Spring Cloud microservices.**

Notes, diagrams and runnable code, originally prepared for the Spring Professional Certification,<br>
with a focus on how Spring works under the hood.

[![Java](https://img.shields.io/badge/Java-8-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#getting-started)
[![Spring Framework](https://img.shields.io/badge/Spring_Framework-3.2_%E2%86%92_5.2-6DB33F?style=for-the-badge&logo=spring&logoColor=white)](#tech-stack)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-1.2_%E2%86%92_2.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](#tech-stack)<br>
[![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-Camden_%E2%86%92_Finchley-6DB33F?style=for-the-badge&logo=spring&logoColor=white)](#tech-stack)
[![Maven](https://img.shields.io/badge/Maven-multi--module-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](#repository-map)

[![License](https://img.shields.io/github/license/linnykoleh/Spring?style=flat-square&color=blue)](LICENSE)
[![Stars](https://img.shields.io/github/stars/linnykoleh/Spring?style=flat-square&logo=github)](https://github.com/linnykoleh/Spring)
[![Forks](https://img.shields.io/github/forks/linnykoleh/Spring?style=flat-square&logo=github)](https://github.com/linnykoleh/Spring/network/members)
[![Notes](https://img.shields.io/badge/notes-7.4k_lines-informational?style=flat-square&logo=markdown)](Notes.md)

[**Read the notes**](Notes.md) · [**Explore the code**](#whats-inside) · [**Getting started**](#getting-started)

</div>

---

## At a glance

<div align="center">

| 7,400+ | 330+ | 230+ | 100+ | 340+ |
| :---: | :---: | :---: | :---: | :---: |
| lines of notes | diagrams and screenshots | Maven modules | Spring Boot apps | test classes |

</div>

## Why this repository

- **The "why", not only the "how".** The notes go through the bean lifecycle, `BeanFactoryPostProcessor` and `BeanPostProcessor`, JDK and CGLIB proxies, transaction propagation and isolation, the Spring Security filter chain, and other internals that tutorials usually skip.
- **Every topic comes with code.** Each chapter of the notes has matching Maven projects that you can run, debug and change.
- **XML, Java and Boot configuration side by side.** The examples span Spring 3 to 5 and Boot 1 to 2, so you can see how the same idea evolved. This helps when you maintain older codebases too.
- **Visual.** More than 300 diagrams show how the parts of Spring fit together.

## Learning path

```mermaid
flowchart LR
    subgraph F["1 · Fundamentals"]
        direction TB
        core["Core container<br/>IoC · DI · bean lifecycle"] --> aop["AOP<br/>proxies · pointcuts · advice"] --> test["Testing<br/>TestContext · JUnit · Mockito"]
    end
    subgraph D["2 · Data"]
        direction TB
        jdbc["JDBC<br/>and transactions"] --> jpa["Hibernate<br/>and JPA"] --> sd["Spring Data"]
    end
    subgraph W["3 · Web"]
        direction TB
        mvc["Spring MVC<br/>and REST"] --> sec["Spring Security"] --> boot["Spring Boot"]
    end
    subgraph X["4 · Distributed"]
        direction TB
        integ["Remoting · JMS<br/>SOAP · JMX"] --> cloud["Spring Cloud<br/>microservices"]
    end
    F --> D --> W --> X
```

## What's inside

| Topic | Notes | Code | Highlights |
| --- | --- | --- | --- |
| **Core container** | [Configuration](Notes.md#spring-configuration) | [`IOC`](IOC) | XML and Java configuration, bean lifecycle, post-processors, scopes, profiles, SpEL, lookup method injection |
| **Testing** | [Spring Test](Notes.md#spring-test) | [`Testing`](Testing) | TestContext framework, JUnit 4 and 5, Mockito, Boot test slices, Spring Cloud Contract, Cucumber |
| **AOP** | [AOP](Notes.md#aspect-oriented-programming) | [`AOP`](AOP) | Terminology, JDK and CGLIB proxies, pointcut designators, advice types, AspectJ load-time weaving, real-life aspects |
| **Data access** | [Data Access](Notes.md#data-access) | [`DB`](DB) | `JdbcTemplate`, `@Transactional`, propagation and isolation, Hibernate, JPA, Spring Data JPA and MongoDB, Spring Cache |
| **Web** | [Spring MVC](Notes.md#spring-mvc), [REST](Notes.md#rest) | [`SpringWEB/SpringMVC`](SpringWEB/SpringMVC) | `DispatcherServlet`, views and models, REST controllers, message converters, exception handling |
| **Security** | [Spring Security](Notes.md#spring-security) | [`SpringWEB/SpringSecurity`](SpringWEB/SpringSecurity) | Filter chain, authentication types, password encoding, method security, sessions, remember-me, CSRF |
| **Spring Boot** | [Spring Boot](Notes.md#spring-boot) | [`SpringWEB/SpringBoot`](SpringWEB/SpringBoot) | Auto-configuration, `@ConfigurationProperties`, YAML, Actuator, logging, testing |
| **Integration** | [Remoting](Notes.md#spring-remoting), [JMS](Notes.md#spring-jms), [SOAP](Notes.md#soap-messages), [JMX](Notes.md#jmx) | [`Integration`](Integration) | RMI and HTTP invoker, `JmsTemplate`, WSDL and contract-first SOAP, MBeans |
| **Spring Cloud** | [Microservices](Notes.md#spring-microservices-with-spring-cloud) | [`SpringCloud`](SpringCloud) | Eureka, Config Server, Zuul, Ribbon, Hystrix, OpenFeign, Sleuth and Zipkin, OAuth2 |
| **Spring 5** | | [`Spring5`](Spring5) | WebFlux and reactive programming |
| **Certification labs** | | [`pet-sitter`](pet-sitter) | Labs from *Pivotal Certified Professional Spring Developer Exam* (Iuliana Cosmina, Apress): a practice and a solution project per topic |

<details>
<summary><b>Full table of contents of the notes</b></summary>
<br>

- **[Spring Configuration](Notes.md#spring-configuration)**<br>[XML Spring Configuration](Notes.md#xml-spring-configuration) · [Using Bean Factories](Notes.md#using-bean-factories) · [Import configuration files](Notes.md#import-configuration-files) · [Application Context](Notes.md#application-context) · [The lifecycle of a Spring bean](Notes.md#the-lifecycle-of-a-spring-bean) · [Initializing beans priority](Notes.md#initializing-beans-priority) · [@javax.annotation.PostConstruct](Notes.md#javaxannotationpostconstruct) · [context namespace](Notes.md#context-namespace) · [Destroying beans priority](Notes.md#destroying-beans-priority) · [Bean Scopes](Notes.md#bean-scopes) · [Java Spring Configuration and Annotations](Notes.md#java-spring-configuration-and-annotations) · [Bean Naming](Notes.md#bean-naming) · [Field Injection](Notes.md#field-injection) · [Constructor Injection](Notes.md#constructor-injection-1) · [Setter Injection](Notes.md#setter-injection-1) · [Method Injection](Notes.md#method-injection) · [Generic Injection](Notes.md#generic-injection) · [@Value annotation](Notes.md#value-annotation) · [Spring Expression language (SpEL)](Notes.md#spring-expression-language-spel)
- **[Spring Test](Notes.md#spring-test)**<br>[Testing Rest with Spring boot](Notes.md#testing-rest-with-spring-boot) · [Testing JPA with Spring boot](Notes.md#testing-jpa-with-spring-boot)
- **[Aspect Oriented Programming](Notes.md#aspect-oriented-programming)**<br>[AOP Terminology](Notes.md#aop-terminology) · [Proxies](Notes.md#proxies) · [Defining Pointcuts](Notes.md#defining-pointcuts) · [Implementing Advice](Notes.md#implementing-advice) · [PointCuts](Notes.md#pointcuts) · [@PointCut](Notes.md#pointcut)
- **[Data Access](Notes.md#data-access)**<br>[Java Config of DataSource and populating db](Notes.md#java-config-of-datasource-and-populating-db) · [Spring Cache](Notes.md#spring-cache) · [Configure Transactions Support](Notes.md#configure-transactions-support) · [@Transactional](Notes.md#transactional) · [Transaction Propagation](Notes.md#transaction-propagation) · [Isolation Levels](Notes.md#isolation-levels) · [Testing transactional methods](Notes.md#testing-transactional-methods) · [Spring JDBC](Notes.md#spring-jdbc) · [In-Memory Database](Notes.md#in-memory-database) · [Spring and Hibernate](Notes.md#spring-and-hibernate) · [Hibernate proper](Notes.md#hibernate-proper) · [Spring + Hibernate Java configuration](Notes.md#spring--hibernate-java-configuration) · [Spring + Hibernate XML configuration](Notes.md#spring--hibernate-xml-configuration) · [Spring + JPA Java configuration](Notes.md#spring--jpa-java-configuration) · [Spring + JPA XML configuration](Notes.md#spring--jpa-xml-configuration) · [Spring Data JPA](Notes.md#spring-data-jpa) · [Spring Data Configuration](Notes.md#spring-data-configuration) · [Query DSL](Notes.md#query-dsl) · [Query Annotation](Notes.md#query-annotation) · [Named Query](Notes.md#named-query) · [Native Query](Notes.md#native-query) · [Query Precedence](Notes.md#query-precedence) · [Paging and Sorting](Notes.md#paging-and-sorting) · [Custom Repositories](Notes.md#custom-repositories) · [Auditing](Notes.md#auditing) · [Locking](Notes.md#locking) · [Spring data for updating data](Notes.md#spring-data-for-updating-data)
- **[Spring MVC](Notes.md#spring-mvc)**<br>[DispatcherServlet](Notes.md#dispatcherservlet) · [Simpler Mapping Annotations](Notes.md#simpler-mapping-annotations) · [Views and Models](Notes.md#views-and-models) · [Spring Rest](Notes.md#spring-rest)
- **[Spring Security](Notes.md#spring-security)**<br>[intercept-url](Notes.md#intercept-url) · [Spring Security Core Components](Notes.md#spring-security-core-components) · [Spring Security filters order](Notes.md#spring-security-filters-order) · [Method Security](Notes.md#method-security) · [Spring Security Tag Libraries](Notes.md#spring-security-tag-libraries)
- **[Spring Boot](Notes.md#spring-boot)**<br>[@SpringBootApplication](Notes.md#springbootapplication) · [Configuration Using YAML](Notes.md#configuration-using-yaml) · [@ConfigurationProperties](Notes.md#configurationproperties) · [Common Spring Boot Annotations](Notes.md#common-spring-boot-annotations) · [Testing with Spring Boot](Notes.md#testing-with-spring-boot) · [Monitoring using Spring Actuator](Notes.md#monitoring-using-spring-actuator) · [Logging](Notes.md#logging) · [DataSource](Notes.md#datasource) · [Container](Notes.md#container) · [@Conditional](Notes.md#conditional) · [CommandLineRunner](Notes.md#commandlinerunner) · [Spring Boot's property sources](Notes.md#spring-boots-property-sources)
- **[Integration](Notes.md#integration)**
- **[Spring Remoting](Notes.md#spring-remoting)**<br>[Java Remote Method Invocation](Notes.md#java-remote-method-invocation) · [Spring Remote Method Invocation](Notes.md#spring-remote-method-invocation) · [Spring Remote Configuration](Notes.md#spring-remote-configuration) · [Spring RMI services over HTTP](Notes.md#spring-rmi-services-over-http)
- **[Spring JMS](Notes.md#spring-jms)**<br>[JMS Messages](Notes.md#jms-messages) · [JMS Connection](Notes.md#jms-connection) · [JMS Session](Notes.md#jms-session) · [JMS Destinations](Notes.md#jms-destinations) · [JMSTemplate](Notes.md#jmstemplate) · [JMS Sending Message](Notes.md#jms-sending-message) · [JMS Receiving Message](Notes.md#jms-receiving-message) · [Synchronous Message Exchange](Notes.md#synchronous-message-exchange) · [Asynchronous Message Handling](Notes.md#asynchronous-message-handling)
- **[Web Services](Notes.md#web-services)**
- **[SOAP Messages](Notes.md#soap-messages)**<br>[SOAP Request](Notes.md#soap-request) · [SOAP Response](Notes.md#soap-response) · [SOAP Header](Notes.md#soap-header) · [WSDL](Notes.md#wsdl) · [XSD Contract-first approach](Notes.md#xsd-contract-first-approach) · [SOAP request example](Notes.md#soap-request-example) · [SOAP Processing](Notes.md#soap-processing)
- **[REST](Notes.md#rest)**<br>[Exception Handling](Notes.md#exception-handling) · [HTTP Message Converters](Notes.md#http-message-converters) · [RESTful](Notes.md#restful)
- **[JMX](Notes.md#jmx)**<br>[JMX Architecture](Notes.md#jmx-architecture) · [Spring JMX](Notes.md#spring-jmx)
- **[Spring Microservices with Spring Cloud](Notes.md#spring-microservices-with-spring-cloud)**<br>[Registration and Discovery Server](Notes.md#registration-and-discovery-server) · [Microservices Registration](Notes.md#microservices-registration) · [Application Configuration server](Notes.md#application-configuration-server) · [Intelligent Routing with Netflix Zuul](Notes.md#intelligent-routing-with-netflix-zuul) · [Load Balancing with Netflix Ribbon](Notes.md#load-balancing-with-netflix-ribbon) · [Circuit Breaker with Netflix Hystrix](Notes.md#circuit-breaker-with-netflix-hystrix) · [Bring all together](Notes.md#bring-all-together) · [Spring Cloud Security](Notes.md#spring-cloud-security)

</details>

## Repository map

```text
Spring
├── Notes.md        the knowledge base: 7,400+ lines and 300+ diagrams
├── IOC/            core container: DI, bean lifecycle, configuration styles
├── Testing/        TestContext, JUnit, Mockito, contract and acceptance tests
├── AOP/            Spring AOP and AspectJ: proxies, pointcuts, real-life aspects
├── DB/             JDBC, transactions, caching, Spring Data JPA, MongoDB and REST
├── SpringWEB/      Spring MVC, Spring Security and Spring Boot applications
├── Integration/    RMI and JMX samples
├── SpringCloud/    microservices with Eureka, Config, Zuul, Ribbon, Hystrix, Zipkin
├── Spring5/        WebFlux and reactive programming
├── pet-sitter/     certification labs: practice and solution per chapter
├── images/         diagrams used in the notes
└── materials/      reference PDFs
```

## Tech stack

| Area | Technologies |
| --- | --- |
| Language and build | Java 8, Maven, Lombok |
| Core | Spring Framework 3.2 → 5.2, AspectJ |
| Data | Spring JDBC, Hibernate, JPA, Spring Data JPA, Spring Data MongoDB, Spring Data REST, H2 |
| Web | Spring MVC, JSP and JSTL, Thymeleaf, Spring WebFlux |
| Security | Spring Security, OAuth2 |
| Spring Boot | Spring Boot 1.2 → 2.3, Actuator |
| Integration | RMI, JMS with ActiveMQ, JMX |
| Spring Cloud | Camden → Finchley: Eureka, Config Server, Zuul, Ribbon, Hystrix, OpenFeign, Sleuth, Zipkin |
| Testing | JUnit 4 and 5, Mockito, Spring TestContext, Spring Boot Test, Spring Cloud Contract, Cucumber, Selenium, WireMock |

The versions are the ones the certification covered. They are kept as they are on purpose, so the code matches the notes.

## Getting started

You need **JDK 8** and **Maven 3**: the projects target Java 8 and the Spring versions of that time.

Every sample is a separate Maven project. Open any folder with a `pom.xml` in your IDE, or run it from the terminal:

```bash
git clone https://github.com/linnykoleh/Spring.git
cd Spring/SpringWEB/SpringBoot/BootDemo
mvn spring-boot:run          # Tomcat starts on port 9999
```

No JDK 8 on your machine? Run the same project in Docker from its folder:

```bash
docker run --rm -it -p 9999:9999 -v "$PWD":/src -w /src \
  maven:3.9-eclipse-temurin-8 mvn spring-boot:run
```

> [!TIP]
> Projects named `*-practice` in [`pet-sitter`](pet-sitter) are exercises with `TODO`s, so their tests fail until you solve them.
> The matching `*-solution` project has the answer.

## Sources

The notes are based on the official [Spring Framework reference](https://docs.spring.io/spring-framework/docs/5.0.3.RELEASE/spring-framework-reference/index.html), the book *Pivotal Certified Professional Spring Developer Exam* by Iuliana Cosmina, and a set of courses and videos on each topic.
The full list is in the [wiki](https://github.com/linnykoleh/Spring/wiki/Spring-Professional-Certification).

The exam has moved on to Spring 6 and Boot 3 since then, but the fundamentals covered here have not changed: the container, AOP, transactions, MVC and security.

## Contributing

Found a mistake or an outdated statement? [Open an issue](https://github.com/linnykoleh/Spring/issues) or send a pull request.
If this repository helped you prepare for the exam or understand Spring better, give it a star.

## License

The code and notes are available under the [Apache License 2.0](LICENSE).
The PDFs in [`materials`](materials) belong to their authors.
