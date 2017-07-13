# 什么是JavaEE？
1. Java平台有三个版本：JavaME、JavaSE、JavaEE。
2. JavaEE是一个开发企业级应用的规范和标准。
3. JavaEE是由组件构成的，是基于组件开发的。J2EE组件是具有独立功能的单元，他们通过相关的类和文件组装成JavaEE应用程序，并与其他组件交互。
## JavaEE的体系结构？
1. 表示层：用于展示用户交互页面
2. 中间层：包含系统业务和功能代码
3. 数据层：完成存取数据库的数据和对数据进行封装
## JavaEE包含哪些技术？
1. 表示层技术：是在JSP页面中使用HTML标签、JavaScript脚本、Ajax。
2. 中间层技术：
* JSP  显示动态内容的服务器网页
* Servlet 接收客户端请求，并作出响应的Java程序
* JSTL  辅助JSP显示动态内容的标准标签库
* JavaBean 模型组间model
* Structs框架  主要是扩展了Servlet技术
3. 数据层技术：JDBC技术、Hibernate框架扩展了JDBC功能
4. 其他：
* JNDI（Java Name and Directory Interface）用于执行名字和目录服务。它提供了一致的模型来存取和操作企业级的资源如DNS和LDAP，本地文件系统，或应用服务器中的对象。
* EJB（Enterprise JavaBean）提供一个框架来开发和实施分布式商务逻辑。
* RMI（Remote Method Invoke）RMI协议调用远程对象上方法。它使用了序列化方式在客户端和服务器端传递数据。RMI是一种被EJB使用的更底层的协议。
* XML（Extensible Markup Language）超文本标记语言，平台独立性
* JMS（Java Message Service）JMS是用于和面向消息的中间件相互通信的应用程序接口(API)。
* JTA（Java Transaction Architecture）JTA定义了一种标准的API，应用系统由此可以访问各种事务监控。
* JTS(Java Transaction Service) 　　JTS是CORBA OTS事务监控的基本的实现。JTS规定了事务管理器的实现方式。该事务管理器是在高层支持Java Transaction API (JTA)规范，并且在较底层实现OMG OTS specification的Java映像。JTS事务管理器为应用服务器、资源管理器、独立的应用以及通信资源管理器提供了事务服务。
* JavaMail 　　JavaMail是用于存取邮件服务器的API，它提供了一套邮件服务器的抽象类。不仅支持SMTP服务器，也支持IMAP服务器。
* JAF(JavaBeans Activation Framework) 　　JavaMail利用JAF来处理MIME编码的邮件附件。MIME的字节流可以被转换成Java对象，或者转换自Java对象。大多数应用都可以不需要直接使用JAF