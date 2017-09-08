Enterprise Java Beans (EJB)
===================

> **Note:**
> - This is not a fully-constituted document. So, What did I do? I just recompiled something about related EJB, it's kind of a summary, I won't mention some EJB's aspect like **Message-driven**. Sorry about that. Let's go
-------------
 ####  :bookmark_tabs: OVERVIEW
-------------
:one: **What's EJB?**

*Enterprise JavaBeans (EJB) is one of several Java APIs for modular construction of enterprise software. EJB is a server-side software component that encapsulates business logic of an application. An EJB web container provides a runtime environment for web related software components, including computer security, Java servlet lifecycle management, transaction processing, and other web services. The EJB specification is a subset of the Java EE specification. [by Wikipedia](https://en.wikipedia.org/wiki/Enterprise_JavaBeans)*

***For me, I just simply think: EJB is just a technique that can help you build you service application, interact with database, secure server,etc. Then it will be provided for other services*** 

:two: **EJB can help you:**
- Solve the Client-Server problem, separating business logic from interacting with the interface
- Support distributed and scale
- Support background-technologies to easy work with Database, Transaction, Security,etc.
- Compatible with almost JAVA API and Common Object Request Broker Architecture ([CORBA](https://en.wikipedia.org/wiki/Common_Object_Request_Broker_Architecture))

:three: **How many kind of EJB ?**
- Session Bean: All your logic will be pushed here that can encapsulate in a logic interface, remote interface or web services, etc. Client will interact with Session Bean via a function call, all business logic will process in EJB Container.
- Message-driven: It's the same as Java Message API but I really don't know what does it mean? 🤔 
-------------
 ####  :bookmark_tabs: VIEWS OF SESSION BEANS
-------------

:one: **Overview about views (or client view)**

A client view is a interaction of client to session bean

- A client bean never directly access to session bean
- A client will access to a Session via session bean of view
- We have three primary type of views:
   - Local interface client view
   - Remote interface client view
   - No-interface client view

:two: **Local interface client view**
- We often use local interface when Session Bean and client run together on a JVM (Like Tomcat, webLogic, etc)
- Local client view 



