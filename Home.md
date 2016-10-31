# smartqueue wiki

#原谅我英文写作水平不够好，so ,这里用母语吧~~

#为什么写这个东西呢?
   15年去一家新公司履职，发现作为互联网公司，居然没有一套完整的分布式RPC Call管理框架，额，到处都是配置，到处都是零散的call， 额 蓝瘦香菇~
   
   由于又不太喜欢用太重的东西---又由于在上家临走时设计了一个基于UDP的服务发现框架(项目中不允许引入太新的东西，只好自己造轮子)---此次恰好是个机会。
   自己动手DIY吧。

#要解决什么问题呢
 1. 服务注册。 这个没有什么好说的，服务不注册，有如何被别人发现？
 2. 服务发现。 服务不能发现，那还有啥价值？
 3. 服务管理。 哦 这个要简单说下
        一般的，一个完整的业务，可能要依赖多个服务实现，例如一个银行转账业务B(例子可能不太合适)，可能需要一个鉴权A和一个划扣B两个服务。
    在分布式下，Service A和B都会有多个进程，对于正在办理“转账”的这个进程，需要发现A和B，并在众多的A和B中选择一个对等的本地调用实现，来完成最终的Call。
    其实不论是thrift 这样的RPC框架，还是说用http or tcp 等协议去实现消息交换，从更高的层面来看，在需要访问这些服务的业务里面，都需要按照服务描述的规范，提供一个本地实现，例如，thrift规范--我们要实现本地client, http规范--我们要提供本地http消息封装和解封，tcp规范--我们要按照message schema code/decode， 我称之这样的一个本地实现叫做 “服务映像”。一般的，在并发情况下，我们可能需要在本地创建比较多的"服务映像"来满足高并发，而通用的做法，这些“服务映像”一般都是长生命周期设计的，以用于提高性能，很自然的，你就想到了对象池。

   OK， 通过上面的描述，可以归纳出一般的常见需求： 在一个互通网络中，有众多等待调用的服务，需要一种简单的手段去注册/发布 这些服务，同时需要一种机制，去发现关心的服务位置， 并提供一种高效的服务管理机制以满足高并发下的各种指标要求。


#SmartQueue 能带来哪些便利？
    SmartQueue ? 等等，好眼熟，想起“SmartStack”了！ 在很大程度上， 二者要解决相同的需求。 
不同处在于，SmartQueue用极其细微的代码入侵来替代SmartStack的多进程部署，并且在面向开发者时，将提供更高层次抽象与封装，
以帮助开发者更关注业务，从非业务相关的事务中脱离出来。
    
    SmartQueue 和 SmartStack都是围绕zookeeper做服务注册和发现--这也是要解决的最基本的问题，
SmartStack以一种语言无关性来实现此目的，具备了更好的快速分布式集成的能力---至少在节点注册和发现上，
在将遗留系统集成到分布式环境中，也更有优势。
    SmartStack以牺牲代码入侵为代价，在实现基础服务的前提上，将给开发者以更多的编程便利，开发者可以完全没有分布式概念即可使用，
但目前只有java版本。
    应该说一个是面向运维便利 一个是面向编程便利，技术有限，不再PK者VS。    

#服务描述符

   使用SmartQueue,需要提供一个服务描述符---描述这么几件事情：
   1. zookeeper在哪里；
   2. 业务关心的服务是哪些，并且给出这些服务在zookeeper在中的路径(父路径而非每个节点的临时路径)；
   3. 这些服务的本地映像实现类。

#一个简单的例子：
                ServiceContainer container = new ServiceContainer();
		container.setConfigPath("src\\main\\resources\\example.xml");
		container.init();

		Thread.sleep(3000);

		SACProxy proxy = (SACProxy) container.borrowClient("sac");
		proxy.doSomething();
		container.returnClient(proxy);

		Thread.sleep(Integer.MAX_VALUE);
		container.destroy();


 我们通过ServiceContainer获取一个叫做sac的命名服务实现，并且调用其doSomething方法，然后交还给container。


# 第三方集成
  
  可以单独使用，也可以和spring等一些IOC容器快速集成：
   <bean id="serviceContainer" class="com.xuehao.smartqueue.uia.impl.ServiceContainer"
		init-method="init" destroy-method="destroy" scope="singleton">
		<property name="configPath" value="${servicesconfigfile}" />
	</bean>
  

#改造
   目前所有的组件都是基于接口设计，如果默认实现不能满足您的需求，您可以自行实现并且注册到ServiceContainer中即可--ServiceContainer为您保留了这样的接口。


#成熟度
    此项目在高并发下已使用一年有余，并在近期发布正式版本，具备较高成熟度。

#下版本目标
 1. 此版本中，本地映像选择使用的是 Round robin 算法，未来版本考虑提供QOS的算法供用户选择。
 2. 在映像选择上，实现数据黏性绑定，类似nginx的会话绑定。