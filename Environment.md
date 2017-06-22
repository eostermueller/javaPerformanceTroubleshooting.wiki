You will need these port numbers to help with your performance troubleshooting:

| Description | Value | 
|---|---|
| Using JMeter, HTTPS load is applied on this TCP port | 8675 |
| javaPerformanceTroubleshooting.war runs under [Spring Boot](https://projects.spring.io/spring-boot/).  It connects over HTTP to a backend system that listens on this TCP port  | 8676 |
| [glowroot](http://glowroot.org) Monitoring | http://localhost:4000 
| [h2](http://h2database.com) TCP Server | tcp://localhost:9092 (only local connections) |
| [h2](http://h2database.com) PGServer| pg://localhost:5435 (only local connections) |
| [h2](http://h2database.com) Web/Console Server.  You can execute ad-hoc SQL on this web page.| http://localhost:8082 (only local connections).  There is no username and no password. |


