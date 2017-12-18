## **SDK Startup RiotException (Resolved)**  
`2017-12-08 10:19:46,833 ERROR [org.hobbit.core.components.AbstractCommandReceivingComponent] - <Exception while trying to handle incoming command.>
org.apache.jena.riot.RiotException: [line: 1, col: 1 ] document doesn't start with a valid json element : null
at org.apache.jena.riot.system.ErrorHandlerFactory$ErrorHandlerStd.error(ErrorHandlerFactory.java:128)
at org.apache.jena.riot.lang.JsonLDReader.read(JsonLDReader.java:70)
at org.apache.jena.riot.RDFDataMgr.process(RDFDataMgr.java:873)
at org.apache.jena.riot.RDFDataMgr.read(RDFDataMgr.java:300)
at org.hobbit.core.rabbit.RabbitMQUtils.readModel(RabbitMQUtils.java:87)
at org.hobbit.core.rabbit.RabbitMQUtils.readModel(RabbitMQUtils.java:74)
at org.hobbit.core.rabbit.RabbitMQUtils.readModel(RabbitMQUtils.java:59)
at org.hobbit.core.components.AbstractBenchmarkController.receiveCommand(AbstractBenchmarkController.java:517)
at org.hobbit.core.components.AbstractCommandReceivingComponent.handleCmd(AbstractCommandReceivingComponent.java:177)
at org.hobbit.core.components.AbstractCommandReceivingComponent$1.handleDelivery(AbstractCommandReceivingComponent.java:79)
at com.rabbitmq.client.impl.ConsumerDispatcher$5.run(ConsumerDispatcher.java:144)
at com.rabbitmq.client.impl.ConsumerWorkService$WorkPoolRunnable.run(ConsumerWorkService.java:99)
at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
at java.lang.Thread.run(Thread.java:748)`   

**(Resolved)**  
Development is ongoing and this issue will be eventually resolved. Until then, the other components will be developed and debugged. Information provided by Pavel Smirnov on 08.12.2017 via email.  
