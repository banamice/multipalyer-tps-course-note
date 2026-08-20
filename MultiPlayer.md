# 概念

## 多人游戏的实现方式

### P2P

人数一多就需要传输很多数据

![8a11bf34-d906-4906-95c0-8f9209ffb65a](./images/8a11bf34-d906-4906-95c0-8f9209ffb65a.png)

### CS



![29095786-61d7-4556-9c98-9b7a587f633e](./images/29095786-61d7-4556-9c98-9b7a587f633e.png)



对于服务器来说有两种类型，一个是监听服务器一个是专门服务器。区别在于有没有人在服务器上玩游戏和渲染

![04072d93-d3c8-4449-985a-05912a3bfa0c](./images/04072d93-d3c8-4449-985a-05912a3bfa0c.png)



虚幻使用的就是这种方式。当我们在单人游戏时是服务器和客户端都是同一台设备罢了

![f1d62554-e881-4c5d-9c07-2c824783ef55](./images/f1d62554-e881-4c5d-9c07-2c824783ef55.png)

## 测试多人游戏

在开始游戏的右边有个三点按钮。可以打开让编辑器窗口以监听服务器还是专属服务器运行。以此来测试游戏



### LAN局域网测试游戏

![1f620ec8-a677-4f69-b592-476d344bbdc7](./images/1f620ec8-a677-4f69-b592-476d344bbdc7.png)

这里是在character的蓝图里配置了这几个按键的功能。一个是开启一个新level并且作为监听服务器运行。一个是运行命令行去连接游戏

![ed431ba1-bd58-44e3-bc75-1115e243a927](./images/ed431ba1-bd58-44e3-bc75-1115e243a927.png)

然后把游戏打包发给另一台局域网电脑就可以连接上了

![daba4e01-ce81-4e19-99fb-5b174f39d925](./images/daba4e01-ce81-4e19-99fb-5b174f39d925.png)

### 使用C++来开启监听和join

这里有两种方式来演示如何加入一个会话

![bf405538-1aa0-4f48-9945-d85822905c3c](./images/bf405538-1aa0-4f48-9945-d85822905c3c.png)



这里需要传入的是关卡的地址，/Game其实就是替换了XXX/Content那一层

![a3d293e4-8802-4da1-8fab-167d2d93f5c8](./images/a3d293e4-8802-4da1-8fab-167d2d93f5c8.png)



![03b6b2e6-15de-4c3f-8cc4-4e971087e94b](./images/03b6b2e6-15de-4c3f-8cc4-4e971087e94b.png)



## 在WAN上的网络链接与在线子系统

其实就是说如果我们想要在互联网中连接。那么需要部署服务器。但是这样会有很高的成本，所以我们可以使用steam这种部署好的服务器来做自己的中转站。然后他们有自己的api我们不可能每做一个平台就学一套API，所以UE提供了抽象层，在线子系统，其根据配置链接哪个平台屏蔽了其下层的API实现



然后这里创建插件的目的就是说做一个可复用的链接服务器的功能。只要点击按钮就可以连接到服务器，而不用输入IP什么的



将要做一个插件。其有一个菜单。点击连接就可以直接连接到我们设定好的服务器



## 在线子系统

如之前所言，在线子系统用就是为各个不同的服务系统提供了接口。而上层只需要使用在线子系统提供的接口即可

![c73c0be7-6f79-4080-8438-f8aa4111bb20](./images/c73c0be7-6f79-4080-8438-f8aa4111bb20.png)

开发者需要做的就是在配置文件里修改使用的平台系统

![0741f376-d819-425e-b29d-c2eb083ea4f4](./images/0741f376-d819-425e-b29d-c2eb083ea4f4.png)

### 会话接口session

![0ba026af-7a3b-4488-bab7-c1d2d3bb0862](./images/0ba026af-7a3b-4488-bab7-c1d2d3bb0862.png)

![142ce886-5171-4ee1-b688-a67786c786c7](./images/142ce886-5171-4ee1-b688-a67786c786c7.png)

# 制作多人联机搜索插件

## 启用steam插件

![437dff58-9f78-425b-9a1a-ef7c6b969481](./images/437dff58-9f78-425b-9a1a-ef7c6b969481.png)

添加模块

![0a3e59f4-ea51-49fa-bc97-41aca24a594f](./images/0a3e59f4-ea51-49fa-bc97-41aca24a594f.png)



## 修改配置文件以将steam配置为使用的平台



![523ba7dc-7e24-4ce4-8333-20a2ad4cdac7](./images/523ba7dc-7e24-4ce4-8333-20a2ad4cdac7.png)



![7e3ed1fc-9177-431b-80ac-8e133fc027c8](./images/7e3ed1fc-9177-431b-80ac-8e133fc027c8.png)

```
 [/Script/Engine.GameEngine]
        +NetDriverDefinitions=(DefName="GameNetDriver",DriverClassName="OnlineSubsystemSteam.SteamNetDriver",DriverClassNameFallback="OnlineSubsystemUtils.IpNetDriver")

  [OnlineSubsystem]
      DefaultPlatformService=Steam

 [OnlineSubsystemSteam]
      bEnabled=true
      SteamDevAppId=480
      bInitServerOnclient=true

  [/Script/OnlineSubsystemSteam.SteamNetDriver]
      NetConnectionClassName="OnlineSubsystemSteam.SteamNetConnection"


```

## 在角色类中获取到在线子系统并且获取其 名称

注意这时候需要打开steam平台并且挂到后台。我猜可能还需要开加速器

![8cafaf0c-3969-454b-be2c-1ca7eae4dc54](./images/8cafaf0c-3969-454b-be2c-1ca7eae4dc54.png)

但是这里会发现其实名称为NULL.但这并不是代表空指针，而是UE用来局域网LAN游戏时的在线子系统名称叫做NULL。那么问题来哩，为什么没有连接到steam子系统

![2450a614-df3f-4a49-80eb-1bf5fbc851c7](./images/2450a614-df3f-4a49-80eb-1bf5fbc851c7.png)

让做一个测试，我猜是需要打包好的游戏才能够连接到steam。

![fbeaf5ce-1144-4e79-90ab-40b6c6d8c6e4](./images/fbeaf5ce-1144-4e79-90ab-40b6c6d8c6e4.png)

果然，得要打包好的游戏才能连上steam啊

![0652d652-71a9-492e-a3e6-dbd4321d7b7d](./images/0652d652-71a9-492e-a3e6-dbd4321d7b7d.png)



## 创建session

流程大概是。由于我们不知道创建会话的请求交给了steam然后steam将会多久返回OK。所以需要使用委托即回调来做这件事情。然后interface里管理着一个delegate list。我们要把自己创建的委托绑定好回调然后交由他管理，等创建会话完成之后就会调用回调。然后我们干自己的事

![978ccb58-cb31-4bb9-a219-260ceaf461ba](./images/978ccb58-cb31-4bb9-a219-260ceaf461ba.png)

创建委托变量。我大概知道了，在头文件里他是声明了这个委托类型但是没有实例化对象。

所以我们给他实例化对象，然后绑定给父类然后绑定回调就OK

 ![6bdac2dd-510a-4115-be6f-03dc4a5326cc](./images/6bdac2dd-510a-4115-be6f-03dc4a5326cc.png)



然后查看一下这个委托类型的定义就知道他的回调应该怎么写

![791a3fb7-fff5-4974-8ca8-f29277e3e6c4](./images/791a3fb7-fff5-4974-8ca8-f29277e3e6c4.png)



然后委托定义了之后还要初始化

第一个参数为委托所在的类对象，第二个参数是绑定的回调

![361f67bb-9384-460a-ad5d-1b3c6cfa47ed](./images/361f67bb-9384-460a-ad5d-1b3c6cfa47ed.png)



然后就可以调用SessionInterface的创建会话函数了，然后收到Steam的返回之后委托触发，其中的回调触发



这里分别做了几件事。1.检查会话接口指针是否有效 2.检查是否有存在的会话，如果有则销毁。会话名称统一使用一个固定宏 3.将实例化好的委托绑定给会话接口。(我其实感觉可以绑多个，只要你需要的触发时机实在会话创建完成的时候) 4.创建会话设置、通过localpalyer获取unique net id  5。创建会话

![dc7bdc3a-4dfa-4177-a29f-72096dea01c3](./images/dc7bdc3a-4dfa-4177-a29f-72096dea01c3.png)

![930d047c-fba9-4a1b-a5ac-73d7f0331794](./images/930d047c-fba9-4a1b-a5ac-73d7f0331794.png)



然后我们的session setting需要设置一些配置项 

 ![90b89904-132c-476b-a52c-0f53df9b0ae9](./images/90b89904-132c-476b-a52c-0f53df9b0ae9.png)还需要加一个这个，否则会搜索不到会话

`bUseLobbiesIfAvailable = true` 这行代码的作用，是**告诉UE的在线子系统（Online Subsystem）优先使用平台原生的“游戏大厅（Lobby）”API来创建和管理游戏会话，而不是使用基于“服务器列表（Server List）”的旧式API**



```
Steam 在线子系统（Online Subsystem Steam）在近几个版本中对会话（Session）的处理方式发生了底层变化。

更严格的匹配机制：从UE 5.0开始，特别是5.5版本之后，引擎对于会话的创建和搜索条件变得非常严格。一个关键的新规则是：创建会话和搜索会话时，bUsesPresence 与 bUseLobbiesIfAvailable 这两个标志位必须完全匹配。

旧方法的废弃：以往常用的搜索标志 SEARCH_PRESENCE 在UE 5.5中已被标记为废弃（deprecated）。这迫使开发者必须转向使用 bUseLobbiesIfAvailable 和 bUsesPresence 等新的标志组合来确保功能正常。
```



![3ee09d41-5c78-4b18-a372-e5bcc1e16bb1](./images/3ee09d41-5c78-4b18-a372-e5bcc1e16bb1.png)



还需要加

这个其实就相当于版本区分符号。可以让不同版本的客户端无法搜索到不同版本的服务器。可以硬编码但是更推荐

**`GetBuildUniqueId()`**   这个函数会根据工程配置等生成唯一的id

![697e94c5-8e22-4a70-9a9d-19ccbeec792a](./images/697e94c5-8e22-4a70-9a9d-19ccbeec792a.png)









调用创建会话之后

在我们的创建完成回调里根据bool来打印不同的信息

![3b16f0c0-3edc-4a06-82c4-503e57e8e48a](./images/3b16f0c0-3edc-4a06-82c4-503e57e8e48a.png)



### 挑战

![0337b43e-5bcc-46bc-869a-a4bc2016f0ba](./images/0337b43e-5bcc-46bc-869a-a4bc2016f0ba.png)

理论上来说应该可以创建会话了。但是这里有问题是

需要在配置里再加一个这个

![050b0cce-3918-4050-8b40-fe91e134b31b](./images/050b0cce-3918-4050-8b40-fe91e134b31b.png)

实测可以

![7bf02abe-3c82-4f81-b976-4947bdaadd25](./images/7bf02abe-3c82-4f81-b976-4947bdaadd25.png)

## 搜索并且链接到session

### 搜索

和创建session类似。我们需要一个搜索完成委托和对应的回调。以及初始化和绑定

![976343d3-e071-486c-bd54-6b748e8ecac1](./images/976343d3-e071-486c-bd54-6b748e8ecac1.png)



也和创建会话类似。有SearchingSetting

![adec09a5-b028-408f-8300-29eafe6b9a2b](./images/adec09a5-b028-408f-8300-29eafe6b9a2b.png)

然后添加委托到session接口的搜索完成委托上

![b170e5e9-045a-4dee-947e-d18e1dcfa8d1](./images/b170e5e9-045a-4dee-947e-d18e1dcfa8d1.png)

然后调用搜索函数。参数为net id 和search settting的智能引用

![0e6dead9-797c-412c-b453-7d460946956a](./images/0e6dead9-797c-412c-b453-7d460946956a.png)

在回调函数内获取搜索到的结果。

其实FOnlineSessionSearch并不只是筛选条件。其还存储了筛选结果，所以最好设置为成员变量。在回调里还需要访问它

以及还需要加一个筛选条件。需要检测搜索到的会话需要开启presence。但是这个语句好像被废弃了(试了试还可以,5.5以后才被废弃)

![f35fb860-ea12-4d17-907b-fc3fd9facf5c](./images/f35fb860-ea12-4d17-907b-fc3fd9facf5c.png)

![feb24989-1e46-46ce-b8dc-2fb2aad7e735](./images/feb24989-1e46-46ce-b8dc-2fb2aad7e735.png)

然后我个人觉得这样肯定会搜出来一堆。然后满屏打印。AI说可以设置会话信息然后筛选时设置对应的筛选条件。待会看下

注意双端都需要登录steam

实际上只找到了我开的服务器一个，不知道是不是只能找到对应程序的服务器



### religion

因为启用了presence所以只能搜索到同区域的人。所以测试的两台设备需要确认区域一致

![dfc54ef4-1c4f-437d-9ba6-b19b6e45445b](./images/dfc54ef4-1c4f-437d-9ba6-b19b6e45445b.png)



### 连接到搜索到的session

需要明确一点的是，我们的目标始终是找到所需要连接的服务器的ip



首先搞一个新关卡

其实我不想搞，就这个还有点意思.但是加上吧。不过待会发布的时候不跳转地图就是了

然后再会话创建成功之后跳转关卡

![5a63d2cb-f853-4a73-90e2-ccbfe8a8cdbb](./images/5a63d2cb-f853-4a73-90e2-ccbfe8a8cdbb.png)



接下来是设置筛选条件。服务器设置然后搜索的时候可以主动筛选掉

然后关于可以传入哪些类型的值作为参数。

这里的是一个模板函数，然后setValue有这些重载。都是可以设置的

![4cb389ef-482b-4b67-b597-11b6216c2276](./images/4cb389ef-482b-4b67-b597-11b6216c2276.png)



![3c725e81-177f-4335-977a-f655a0a44240](./images/3c725e81-177f-4335-977a-f655a0a44240.png)

![277f8985-7ed4-4dfd-bdf8-59561462cc09](./images/277f8985-7ed4-4dfd-bdf8-59561462cc09.png)



通过result加入会话

由于涉及到了加入操作所以也需要设置委托和回调。需要配套的初始化绑定，和添加到委托列表

注意这里的回调里有一个枚举类。但是由于其不是蓝图枚举。所以不能加入反射系统即不能用UFUNCTION修饰。不知道为什么这个回调又不用反射了。可能是声明委托类型的时候委托类型不一样吧

![3f1e10b7-560f-4afd-8e19-f3986b23d71a](./images/3f1e10b7-560f-4afd-8e19-f3986b23d71a.png)



![bbd62681-ea18-473e-9d11-9415ca91e022](./images/bbd62681-ea18-473e-9d11-9415ca91e022.png)



但是好像加入会话之后还不止，还需要找到ip clientTravel

在回调里

![b3ba6306-d2d3-468c-8450-1e1ca12a4259](./images/b3ba6306-d2d3-468c-8450-1e1ca12a4259.png)



然后就是travel

![ecfeb839-98cb-4188-898e-8435b5c8bba5](./images/ecfeb839-98cb-4188-898e-8435b5c8bba5.png)



## 创建插件

总的来说。子系统就是一个生命周期由引擎管理的类。这意味着我们可以简单的继承子系统然后引擎会自动地管理其生命周期。比如说网络绘画的子系统继承饿了Gameinstance那么就会在游戏开始时自动初始化。而不需要我们手动初始。

然后继承于这些类的代码。他们在功能上一致和共同实现则成为一个模块。这里主要是指的是编译逻辑上

然后插件包含了一个或多个模块，甚至还可以包含资源和蓝图，这使得其可以复用。并且插件的打开和关闭很简单

```
总结：它们如何协同工作
这三者的关系可以这样理解：

功能的物理载体是“模块”：所有C++代码都必须属于某个模块才能被编译。

功能的分发单位是“插件”：当你想把一组相关功能（可能包含多个模块和资源）分享给其他项目时，会将其打包成一个插件。

功能的逻辑实现常用“子系统”：在模块或插件内部编写具体功能时，利用子系统框架可以让你以更干净、更自动化的方式实现，尤其适合那些需要跟随引擎或游戏实例生命周期的“管理器”类功能。

一个典型的应用路径是：你编写一个或多个继承自USubsystem的C++类（子系统） -> 这些类位于一个或多个模块（Module）的源代码中 -> 这些模块被打包成一个插件（Plugin） -> 其他项目启用该插件后，其内部的子系统便会自动运行。
```



![90dd425b-bdd3-4eb9-a261-ad2e9b0e9b75](./images/90dd425b-bdd3-4eb9-a261-ad2e9b0e9b75.png)

启动的插件在这里配置的

![1e13642e-9923-4521-9e17-93bfcc8fa48b](./images/1e13642e-9923-4521-9e17-93bfcc8fa48b.png)

![d6c362dd-c0e6-47c3-a7b6-072d87f6751f](./images/d6c362dd-c0e6-47c3-a7b6-072d87f6751f.png)





![2089a1df-6965-45d1-9416-834307f85387](./images/2089a1df-6965-45d1-9416-834307f85387.png)

![8b0260df-b336-450f-aade-5fa946b63457](./images/8b0260df-b336-450f-aade-5fa946b63457.png)



![fe0fc108-5024-4c4c-a970-1b49e6e0288e](./images/fe0fc108-5024-4c4c-a970-1b49e6e0288e.png)

插件之间也是可以互相依赖的。因为我们的插件明显依赖于在线子系统所以在配置文件里加一下

![a84ed02a-d47c-4c6e-9e1d-0952180da2b1](./images/a84ed02a-d47c-4c6e-9e1d-0952180da2b1.png)

然后在编译里需要加上这两个模块，然后public和private的区别就是后者只能在自己的源文件里使用模块的内容

![05da1e61-e001-4da3-82a9-05ca121bd580](./images/05da1e61-e001-4da3-82a9-05ca121bd580.png)



### 完善插件代码

GameInstance类继承于其子系统。而我们为了不挤压GameInstance的功能空间可以自己也从子系统继承。在游戏实例初始化的时候我们的自定义类也会初始化。包括回收也是

![095e07af-f74b-47c0-bf27-095540acad93](./images/095e07af-f74b-47c0-bf27-095540acad93.png)



![d51e2bfe-d8d0-45f4-b24b-b479c7632ecd](./images/d51e2bfe-d8d0-45f4-b24b-b479c7632ecd.png)



![c0a50e8f-463f-4533-987b-c02f2faabebc](./images/c0a50e8f-463f-4533-987b-c02f2faabebc.png)

创建构造函数然后初始化我们的会议接口成员变量

![66536a60-0e91-4e43-af8a-01c0b337a1f2](./images/66536a60-0e91-4e43-af8a-01c0b337a1f2.png)

为了这个智能指针能识别需要加一下头文件

![11257b0b-ec14-45d1-9fdc-05f91cc39d97](./images/11257b0b-ec14-45d1-9fdc-05f91cc39d97.png)

### 创建暴露给外部的功能接口

![fef40554-75f8-4678-9c59-f0781f137835](./images/fef40554-75f8-4678-9c59-f0781f137835.png)

### 创建对应的委托

![cf68f598-d408-4680-a13b-c72cae16c369](./images/cf68f598-d408-4680-a13b-c72cae16c369.png)

### 创建对应的回调

![3b0e1bc3-e8bf-4c46-827b-9d747f815cd8](./images/3b0e1bc3-e8bf-4c46-827b-9d747f815cd8.png)

### 创建对应的委托 handle

![991b3363-c457-44e7-bc8a-ab1195fbb4ce](./images/991b3363-c457-44e7-bc8a-ab1195fbb4ce.png)



## 创建窗口widget类

直接放到插件的content里这样就可以直接复用了

![45558830-a690-46f6-a6e5-8a98c91d2872](./images/45558830-a690-46f6-a6e5-8a98c91d2872.png)

由于在插件里要使用widget所以需要加一些依赖module

![ecd92b0f-b7a4-43c6-ad83-b295a2fe6b08](./images/ecd92b0f-b7a4-43c6-ad83-b295a2fe6b08.png)

实现一个显示UI的蓝图可调用函数。里面的一些UI和鼠标操作我不太熟悉

```
InputModeData：
这通常是一个结构体变量（最常见的是 FInputModeUIOnly 或 FInputModeGameAndUI）。它定义了一种“输入模式”，比如“游戏和UI共存”还是“只允许操作UI”。这行代码就是在修改这个模式的配置项。

.SetWidgetToFocus( ... )：
这是该结构体的一个方法，意思很直白：“我要把焦点，设置给括号里的那个控件。”

TakeWidget()：
这是整个语句里最容易困惑的地方。TakeWidget() 是 UMG 中 UUserWidget（或者其内部的 UWidget）的一个方法。

它做了什么：它返回一个指向底层 Slate 控件的智能指针（TSharedRef<SWidget>）。

为什么需要它：你在蓝图中拖拽的是一个 UWidget（UObject 对象），但虚幻引擎底层渲染和接收键盘事件的是 SWidget（Slate 对象）。TakeWidget() 就是把你的“蓝图控件”转换成底层引擎真正能识别的“原生控件句柄”。
```

```
这行代码的作用非常直白：告诉引擎“不要把鼠标光标锁死在游戏窗口里”。

具体来说，它设置了当这种输入模式生效时，鼠标可以自由移出游戏窗口（视口）的边

界。
```

![a1d84d97-f217-497c-8499-933669c72d9d](./images/a1d84d97-f217-497c-8499-933669c72d9d.png)

![83178803-2232-4e78-91cf-d7ca3dd005ed](./images/83178803-2232-4e78-91cf-d7ca3dd005ed.png)



然后创建widget蓝图

搞两个按钮



编辑好之后

可以取到关卡蓝图然后直接让他播放widget

![c369135d-05fe-43af-a35e-59b6ca45febd](./images/c369135d-05fe-43af-a35e-59b6ca45febd.png)



## 让widget可以调用subsystem类的功能

### 绑定在设计模式添加的按钮成员变量

使用这个定义可以让widget中的变量和父类中的变量相绑定。前提是他们的命名完全一致

![8262fda0-c14d-4d0e-b311-1ebf004d42d5](./images/8262fda0-c14d-4d0e-b311-1ebf004d42d5.png)



### 添加两个回调函数

其会被绑定到委托里

![ad510f37-0c6f-45a2-aaa3-429ee11fe437](./images/ad510f37-0c6f-45a2-aaa3-429ee11fe437.png)



### 绑定回调到委托

一个好的时机是执行initialize的时候

重写这个函数

![10d77bbf-e16a-4417-9b36-f8f524ef521d](./images/10d77bbf-e16a-4417-9b36-f8f524ef521d.png)

![0c62d6eb-2a5a-4f3a-bffd-888a121d51e6](./images/0c62d6eb-2a5a-4f3a-bffd-888a121d51e6.png)



### 设置一个子系统变量在成员里方便调用函数

![ce6b2ff9-0843-4b74-bf97-589c2ba94376](./images/ce6b2ff9-0843-4b74-bf97-589c2ba94376.png)



### 填充会话创建函数

基本上和之前的一样，有变化的地方我都截图出来

![38691867-126a-4c19-9989-904255ccc901](./images/38691867-126a-4c19-9989-904255ccc901.png)

之前有切换输入到UI模式，现在记得切回游戏模式。然后调用时机就是当level切换时，会走一个虚拟函数，我们重写其就好

![3fa6e37e-4260-4f7b-8691-9ba274f9b47d](./images/3fa6e37e-4260-4f7b-8691-9ba274f9b47d.png)

![5677168e-8460-4dcb-ba98-976ff13ece02](./images/5677168e-8460-4dcb-ba98-976ff13ece02.png)

这个是旧版的重载 

![83c93c37-44e4-4c44-83ec-fb93c7e39c2f](./images/83c93c37-44e4-4c44-83ec-fb93c7e39c2f.png)



然后再setup里面添加一点参数比如说type的值，最大连接数等



~~然后其实如果只在主机上测试游戏的话。直接在文件目录里找到游戏然后右键启动游戏也是可以创建会话成功的~~

实测不行会连接不到steam。还是得打包出来



### 创建自己的委托

这样才能把数据传回给menu





![72cd7ab7-2692-402f-bbe0-87ecb16269ef](./images/72cd7ab7-2692-402f-bbe0-87ecb16269ef.png)

dynamice的委托类型的话其回调就必须是绑定到反射系统的 

![da38ae1f-31b1-440e-8713-29a8ca56e89f](./images/da38ae1f-31b1-440e-8713-29a8ca56e89f.png)

![23928710-6a6b-4ea8-b430-b059999dbfea](./images/23928710-6a6b-4ea8-b430-b059999dbfea.png)

这样就可以不用把具体逻辑写在子系统类里

创建在menu里的回调

![cb3d4aed-5451-4853-9e0c-c35e0d69118e](./images/cb3d4aed-5451-4853-9e0c-c35e0d69118e.png)

绑定回调

![043eac61-9966-49c7-ad66-fe0c8572fa88](./images/043eac61-9966-49c7-ad66-fe0c8572fa88.png)

在创建会话失败的时候记得发一下失败的广播

![2f1f9cb4-6537-4f59-bd77-495157010b7f](./images/2f1f9cb4-6537-4f59-bd77-495157010b7f.png)

这里除了广播成功之外也记得清除一下旧的回调绑定 

![2f3b8714-2298-4827-bdac-406a46f96c4b](./images/2f3b8714-2298-4827-bdac-406a46f96c4b.png)



### 创建其他剩余的委托

让创建搜索，加入开始结束的逻辑都不要放在子系统里。这样就其他的可以绑定委托来增加功能



这里需要解释一下动态多播的动态和多播分别是什么意思

```
📢 “多播” (Multicast)：一对多的广播
“多播”是相对于“单播”而言的：

单播委托 (Single-cast)：就像一个一对一的电话，只能绑定一个函数，触发时仅调用该函数。

多播委托 (Multi-cast)：就像一个广播喇叭，可以绑定任意多个函数。当调用 Broadcast() 时，所有绑定的函数会依次全部执行。

特点：多播委托的签名不能有返回值，因为多个函数无法合并成一个返回值。

✨ “动态” (Dynamic)：为蓝图而生
“动态”赋予了委托在C++和蓝图之间无缝协作的能力：

蓝图可访问：使用 UPROPERTY(BlueprintAssignable) 宏标记后，动态多播委托的实例就能直接暴露在蓝图中。设计师可以直接在蓝图里为它绑定事件，实现逻辑的可视化编程。

可序列化：动态委托支持序列化，这意味着委托的绑定关系可以在游戏会话之间保存和加载，这对于需要持久化的数据或配置非常有用。

通过函数名绑定：与通过函数指针绑定的普通委托不同，动态委托通过函数名字符串来查找和绑定 UFUNCTION。这种方式更安全，但也会带来轻微的性能开销。

```

然后再findSession就需要注意。因为如果是动态，即可以和蓝图系统绑定的话，那么其类型也是必须蓝图系统能够接受的。很可惜findSessionResult蓝图并不能知道。所以find的委托只能是多播的而不能是动态的。

以及语法上有一点细微的差别。

动态多播的参数类型和参数名之间需要有,分割  但是多播不需要 直接参数类型 参数名

![3692cee5-0126-47e0-997c-7de5eab6ad5b](./images/3692cee5-0126-47e0-997c-7de5eab6ad5b.png)

以及绑定的时候如果不是dynamic的那么不是addDynamic而是addUObject

![f49fe564-8ea0-4b17-8d4f-dd185b6ccdde](./images/f49fe564-8ea0-4b17-8d4f-dd185b6ccdde.png)

find的后面还有一个是否成功

![8fd8e762-ce74-4f58-b510-05ef2a2e2a8c](./images/8fd8e762-ce74-4f58-b510-05ef2a2e2a8c.png)



然后在子系统里加上成员变量。在menu里实现回调函数。在setpup里绑定回调



### 实现搜索加入功能

其实和之前的一样。基本上复制一下就好。但是需要注意一下委托句柄的清理和false情况下广播失败

有一个需要注意的点是

clientTravel 这个函数是APlayerContgroller的成员函数。需要使用GetGameInstance()->GetFirstLocalPlayerController()来获取

使用ULocalPlayer* LocalPlayer = GetWorld()->GetFirstLocalPlayerFromController();  获取的是LocalPlayer没有这个函数 是用来获取unit id的

就一个是player一个是controller







### 挑战 --测试插件菜单是否正常工作

![cddc34ed-6c0b-4717-9984-28134d80a077](./images/cddc34ed-6c0b-4717-9984-28134d80a077.png)

在测试的时候遇到了问题。好像是如果连续点击post按钮。会导致travel失败。然后AI给出了一个新的接口。解决的

![de03e0e0-9dc5-42a2-b5b7-c7e74500bcce](./images/de03e0e0-9dc5-42a2-b5b7-c7e74500bcce.png)



## 修改GameMode GameState来追踪玩家

![d0bd625e-3233-49b3-88ae-5d0a97a7d253](./images/d0bd625e-3233-49b3-88ae-5d0a97a7d253.png)  

每个游戏的gamemode应该是自身的而不是在插件里

![0ec83669-0016-4430-ad29-b19bfe4a7013](./images/0ec83669-0016-4430-ad29-b19bfe4a7013.png)

### 重写postLogin 和Logout



![ae003c6b-cb44-43c8-8764-3d5006202ebb](./images/ae003c6b-cb44-43c8-8764-3d5006202ebb.png)



![86fb2b50-ca54-4d01-8f9d-d4d5fb6ab233](./images/86fb2b50-ca54-4d01-8f9d-d4d5fb6ab233.png)



### 还需要修改一些会话创建配置和游戏配置文件

![d26eac31-9c84-40ef-8e53-81a048d98132](./images/d26eac31-9c84-40ef-8e53-81a048d98132.png)

并且配置文件需要设置最大游戏人员数量

![fce2ebf6-be81-44b8-8f62-57e8e53f9cfa](./images/fce2ebf6-be81-44b8-8f62-57e8e53f9cfa.png)

![eb0b95f9-c65a-4c3a-9dc9-dbe4f777339a](./images/eb0b95f9-c65a-4c3a-9dc9-dbe4f777339a.png)

```
[/Script/Engine.GameSession]
MaxPlayers=100
```

和在创建会话时设置的最大人数的区别是:

```
设置默认值：首先在 DefaultGame.ini 中为你的项目设定一个合理的默认最大人数，例如16人或100人。

代码中按需覆盖：在实现“创建房间”的功能时，如果你希望玩家能自定义人数，就必须在 Create Session 节点中传入玩家选择的值。这个值会覆盖掉配置文件中的默认值。
```

**代码中设置的值会直接覆盖配置文件中的值**。如果你的 `Create Session` 节点设置了 `MaxPlayers = 50`，那么无论 `DefaultGame.ini` 里写的是100还是16，最终都会以50为准。



### 创建Gamemode蓝图然后在新的level将该mode设为默认mode

 然后实际上Gamemode只在服务器上会有。在客户端上是看不到的同理就看不到打印![3116d577-4765-4b52-a34c-90d0063779f6](./images/3116d577-4765-4b52-a34c-90d0063779f6.png)



### 优化UI点击和开启逻辑

现在有这样的一个情景。当我们连接到会话之后，主机退出了游戏。从机再点击post是创建会话失败的。需要等一会才能创建成功。原因是。我们检测了是否已经有了会话。如果有则销毁。但是在这之后我们立即就创建了新会话。此时旧会话还没有被销毁完成。但是新会话的创建指令已经执行了所以会创建失败。
    这里就可以使用之前创建了的destroy的委托来处理

```
客户端在加入会话后，本地也会缓存一份会话信息（通常也以 NAME_GameSession 命名），所以 GetNamedSession 也会返回有效指针。

因此，客户端同样会执行 DestroySession，这会销毁本地缓存的会话数据，并通知在线平台（如 Steam）该客户端已离开会话。
```



![33b48655-a73b-4e38-959a-ed3f40f667b3](./images/33b48655-a73b-4e38-959a-ed3f40f667b3.png)



实际上的操作就是在销毁完成的回调里调用创建会话。

需要加几个成员变量，最大人数，标志位，和这次回调是为了调用创建的标志位

这样下来MENU里也可以收到广播，然后如果本身有session那么会等待销毁后再去尝试开启sesssion

![8bca48a2-fd1e-42a7-acdf-10f7f44a11da](./images/8bca48a2-fd1e-42a7-acdf-10f7f44a11da.png)



![6a9e7e78-d6e8-4ee0-8c11-11d1999b2cb4](./images/6a9e7e78-d6e8-4ee0-8c11-11d1999b2cb4.png)



### 加一个游戏退出按钮

直接加一个按钮然后蓝图操作就好了。这点东西写在哪里都是一样的



### 在某些特殊阶段禁用UI来保证加载完成之前不会重复申请

在点击之后直接禁用其。然后再注册的各种回调里面再重新启用他

比如说在创建会议的回调里。如果创建失败则把开关打开。再比如说在find回调里，如果寻找失败或者找到了0.都应该再打开.以及join 里如果不是成功也应该再打开

![085267d8-4c58-4461-9115-6d0ebe6d2139](./images/085267d8-4c58-4461-9115-6d0ebe6d2139.png)







# 开启新项目

## 创建项目

直接一个空项目就好

## 导入插件

直接把plugin插件的文件夹拖到根目录。然后需要右键.uproject来生成一下vs文件，这样才好把复制进去的plugin加入到项目编辑里

然后开启插件里的onlinesubSystemSteam

然后修改配置文件。其中包含了配置子系统的和默认人数的

然后把wiget通过关卡蓝图设置

![ffcfa3ef-c857-49d3-964d-ca2f65f92901](./images/ffcfa3ef-c857-49d3-964d-ca2f65f92901.png)



## 打包设置

将需要打包的地图放在这里

![5a9c07b0-8c0e-443c-adad-2aaef8e15fbb](./images/5a9c07b0-8c0e-443c-adad-2aaef8e15fbb.png)

注意打包的时候需要修改一下默认启动level。即使我们把初始地图另存为了新地图。但是设置那边是还没有改的。

## 快速添加可见的第三人称

![b0700854-5a8e-4ead-90cb-de133567a51f](./images/b0700854-5a8e-4ead-90cb-de133567a51f.png)

然后把lobby的gamemode改成这个第三人称自带的GameMode就好

![49fdfafe-2756-4e4d-bc22-41c376b0a10c](./images/49fdfafe-2756-4e4d-bc22-41c376b0a10c.png)

## 添加资产

### 武器

![71724fe7-98c5-4aa1-af5e-86374b5349de](./images/71724fe7-98c5-4aa1-af5e-86374b5349de.png)

但是问题是这个是4.4的，需要学习一下如何将其迁移到5.0+

就是直接用4.x版本打开然后直接migrate到新的就好

但是这个资源好像找不到了。我直接从评论区找的百度网盘下载。



### 角色和地图资源

这个也是一样，只支持4.X还是需要再对应版本打开后导出一下.我看是直接支持5.4的。直接导入就好

![4f1849d0-f9b3-4daa-8f3e-56d4a79bd424](./images/4f1849d0-f9b3-4daa-8f3e-56d4a79bd424.png)

然后持枪的动画资产的话来源是

![3612e263-a3be-4643-be43-92e2696f1ab4](./images/3612e263-a3be-4643-be43-92e2696f1ab4.png)

我们需要给动画风小人重定向这些动画



### 重定向动画

然后其他的一些动画从mixamo获取

就想要一起导入进来。然后创建两个ik retargeter来重定向这俩的动画 .

注意需要把hips和对应名称骨骼设置为重定向根骨骼。然后如果两个都有root那么root互相对应。就可以正确的应用移动了



需要下载一下原地做右转的动画，当然只是动作。我们需要自己控制转向的逻辑

然后迁移这两个文件夹

![b5905889-6429-4d6d-bae1-c317cc593479](./images/b5905889-6429-4d6d-bae1-c317cc593479.png)

![5f33daa7-a83e-41b0-90c7-a5967b91bd25](./images/5f33daa7-a83e-41b0-90c7-a5967b91bd25.png)

![81557e2e-1705-459d-89ca-3c3442e6ccd8](./images/81557e2e-1705-459d-89ca-3c3442e6ccd8.png)

![b6396204-40bd-4121-a2da-ba7b8ef8a6ce](./images/b6396204-40bd-4121-a2da-ba7b8ef8a6ce.png)



![0dd53571-b738-4bb8-b6e4-b4f8a301f4bd](./images/0dd53571-b738-4bb8-b6e4-b4f8a301f4bd.png)

![775deba6-a708-45f2-9bec-896efcc629d7](./images/775deba6-a708-45f2-9bec-896efcc629d7.png)

![b81dafa8-cf61-4ec1-a775-41ca2ff844a0](./images/b81dafa8-cf61-4ec1-a775-41ca2ff844a0.png)





## 创建角色类

就是创建个继承于Acharacter的C++然后搞个蓝图出来加个模型



## 添加camera和springArm以及设置输入

这部分可以自己做正好复习一下之前学的东西 

### 添加动画蓝图

主要在初始化的时候要获取几个属性，移速，是否有按键按下（加速度），IsFalling



## 无缝旅行与有缝旅行

![789bb25f-6df7-4bd7-a8a8-4665a4ac0a65](./images/789bb25f-6df7-4bd7-a8a8-4665a4ac0a65.png)

![a7d953af-c4c9-4900-8ca4-9a1768781c1a](./images/a7d953af-c4c9-4900-8ca4-9a1768781c1a.png)

![5a7b2021-043a-4192-af71-0e3f7dbc8ed1](./images/5a7b2021-043a-4192-af71-0e3f7dbc8ed1.png)



使用GameMode来创建一个lobbyGameMode其功能是当加入到游戏人数足够了之后。跳转到真正的关卡并带着所有参加的玩家

![87432cd2-1a8e-4229-933f-5d3dad9754b5](./images/87432cd2-1a8e-4229-933f-5d3dad9754b5.png)

然后重写PostLogin函数和LogOut来获取人数。当然这里的这些硬编码最后都要抽象为变量，记得启用无缝跳转变量。只有在第一次加载地图和第一次连接到服务器的时候会用有缝跳转
![d853ca16-10ca-45fa-9a34-c9ce26112eda](./images/d853ca16-10ca-45fa-9a34-c9ce26112eda.png)

然后创建一个继承的蓝图并且设置了lobby level的Gamemode



然后需要一个transition level 直接创建一个empty的都可以。然后设置其为过度level就好

![59a170a3-376a-4a89-ba59-f4916f150a16](./images/59a170a3-376a-4a89-ba59-f4916f150a16.png)

### 挑战

这有一个构造地图的挑战。暂时没有什么做的必要

![71e9224b-c979-4b83-9177-05bf5bc63342](./images/71e9224b-c979-4b83-9177-05bf5bc63342.png)



注意在多人游戏中不要用这玩意。如果设置了。会导致抢控制器

![4ea47e4d-7ccf-4d19-b918-c0df20d78f41](./images/4ea47e4d-7ccf-4d19-b918-c0df20d78f41.png)



## NetRole

会有三个游戏版本。所以如何区分我们控制的是哪一个游戏版本就很重要  以及还有local role 和 remote role的区分

![5b9b1192-9287-4fb5-8d50-ba326f3c7749](./images/5b9b1192-9287-4fb5-8d50-ba326f3c7749.png)

对应上述三种情况分别枚举日下。authority是服务器版本。autonomousProxy是本地版本。simulatedProxy是别人的在你机器上的映射版本

![fb700c0e-eb39-4db6-af1b-ba1075b7c3d6](./images/fb700c0e-eb39-4db6-af1b-ba1075b7c3d6.png)

做一个小widget组件来显示看到的角色枚举类型

添加一下这两个函数



![4104e0e6-346d-4529-90dc-4f5af1f1ae30](./images/4104e0e6-346d-4529-90dc-4f5af1f1ae30.png)

和销毁函数

![acafab3d-e3ad-444b-bdc0-344832760ffb](./images/acafab3d-e3ad-444b-bdc0-344832760ffb.png)

然后再人物初始化时获取其类型

![c7b06f47-b35d-43fa-b519-fdb097390dee](./images/c7b06f47-b35d-43fa-b519-fdb097390dee.png)



然后就可以很明显的看到。在服务器上的character都是authority然后自己

然后其他的也和之前说的一样

![2a606ccf-f481-4c4a-a384-89d792ededae](./images/2a606ccf-f481-4c4a-a384-89d792ededae.png)

### remote role

修改为getRemote然后修改对应的字符串

![35a88653-7cad-4b25-885b-f8f832465779](./images/35a88653-7cad-4b25-885b-f8f832465779.png)

结果会是。在服务器看来。除了自己本机时auto其他的都应该是sitimulate

![b30dae08-9c76-4b98-b265-43fa4e18607e](./images/b30dae08-9c76-4b98-b265-43fa4e18607e.png)



而客户端看来。所有的角色包括本机的remote都应该是authority

![760e39c3-eb3f-48b3-83b4-1da83e822e66](./images/760e39c3-eb3f-48b3-83b4-1da83e822e66.png)



# 武器

## 创建基础框架

包含骨骼网格、球形碰撞体

![dfb69028-6177-43ee-acdd-fdaee6d94ec2](./images/dfb69028-6177-43ee-acdd-fdaee6d94ec2.png)



## 拾取界面。在服务器可以开启碰撞箱子和注册重叠事件





## 属性复制。让客户端也可以看到提示widget

对于需要复制的属性。需要以replicated添加到反射系统中

![f5b27f41-e768-4f3a-bb1f-7527a3ff43a4](./images/f5b27f41-e768-4f3a-bb1f-7527a3ff43a4.png)

还需要再public里重写这个函数

```
要成功复制一个属性，通常需要完成以下三个步骤：

标记属性 (UPROPERTY): 在头文件中，为需要复制的属性加上 Replicated 关键字。

cpp
UPROPERTY(Replicated)
float Health;
如果希望在属性被客户端更新时触发一个函数，可以使用 ReplicatedUsing。

cpp
UPROPERTY(ReplicatedUsing = OnRep_Health)
float Health;

UFUNCTION()
void OnRep_Health();
注册属性 (GetLifetimeReplicatedProps): 在 .cpp 文件中重写 GetLifetimeReplicatedProps 函数，并使用 DOREPLIFETIME 或 DOREPLIFETIME_CONDITION 宏来注册属性。

cpp
void AMyActor::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);

    // 注册 Health 属性，使用默认复制规则
    DOREPLIFETIME(AMyActor, Health);
}
启用复制 (bReplicates): 在 Actor 的构造函数中，将 bReplicates 设置为 true。

cpp
AMyActor::AMyActor()
{
    bReplicates = true;
}
🎯 进阶控制：条件复制 (DOREPLIFETIME_CONDITION)
GetLifetimeReplicatedProps 的强大之处在于，你可以使用 DOREPLIFETIME_CONDITION 宏来精细控制属性复制的条件。这能有效节省网络带宽。

例如，你只想把角色的移动数据同步给模拟端（Simulated Proxy）的客户端，可以这样做：

cpp
DOREPLIFETIME_CONDITION(AMyCharacter, ReplicatedMovement, COND_SimulatedOnly);
常用的条件包括：

COND_InitialOnly: 仅在对象初始化时复制一次。

COND_OwnerOnly: 仅复制给该 Actor 的拥有者。

COND_SkipOwner: 复制给除拥有者外的所有客户端。

COND_SimulatedOnly: 仅复制给模拟端（Simulated Proxy）的客户端。

COND_AutonomousOnly: 仅复制给自主端（Autonomous Proxy）的客户端。

⚠️ 重要说明
“终身”的含义：一旦属性通过 GetLifetimeReplicatedProps 注册，在 Actor 的整个生命周期内都无法“注销”。这样设计是为了让引擎能提前优化网络同步的计算。

服务器是权威：属性复制是单向的，只能从服务器到客户端。客户端修改复制属性的值是不被推荐的，因为最终会被服务器的值覆盖。

💎 总结
GetLifetimeReplicatedProps 就像是你在 Unreal Engine 网络同步中的“注册中心”和“控制面板”。你在里面注册需要同步的属性，并决定它们以何种方式、在何种条件下进行同步。
```

![43656551-8d00-462c-bec1-3764c0234f07](./images/43656551-8d00-462c-bec1-3764c0234f07.png)

然后在里面注册需要复制的属性。第一个参数为拥有需要复制属性的类。第二个参数为对应的变量名

![8df16176-e4cc-46d6-9365-155ce49af010](./images/8df16176-e4cc-46d6-9365-155ce49af010.png)



这里的原理是。当服务器的属性被改变时会复制该属性给所有的客户端角色。

但是这里就有问题是，p1碰到了武器。但是他在其他p2.p3上的复制也收到了。导致其他客户端也可以看到p1的提示。

所以我们就需要识别要把这个属性复制给谁。

这里在注册时候就可以选择只把数据赋值给owner，即实际上拥有这个角色的机器。但其实这回服务器也还是可以看到该UI。因为最开始的赋值就是在服务器执行的。只是说复制的时候只赋值给了owner

![355050cf-7b11-43e0-ba1c-7505d42d2e1e](./images/355050cf-7b11-43e0-ba1c-7505d42d2e1e.png)



如果我们需要在这个值复制的时候去调用一下功能

就可以定义一个这样的函数。约定俗成的命名方式为OnRep_属性名。记得需要加入反射系统

然后在属性的宏定义处表明使用这个回调

![7d15c6c0-6ef2-4064-a215-225b2da99f2e](./images/7d15c6c0-6ef2-4064-a215-225b2da99f2e.png)

**这里就需要特别注意了。复制通知不会在服务器上被调用！！！！！！！！！**

其原理其实是在数据流向的重点即被传输数据的一方执行。因为服务器始终是数据产生方，所以不会有UI显示



这就引出来第二个问题。如果服务器上的角色去接触碰撞箱仍然不会显示UI。因为没有复制，自然调用不了复制通知来开启UI。

解决方法是：因为我们其实知道这个重叠触发函数只会在服务器上被调用。所以直接在这里面显示UI即可。取消显示UI的话，就判断一下传入的wapon是不是null就好

![66d2e8e9-4eda-47ee-929a-5cb9172ef9b1](./images/66d2e8e9-4eda-47ee-929a-5cb9172ef9b1.png)



然后这里就遇到一个问题是，再复制之后原本的weapon指针已经是null了，我关不掉他

所以其实这个复制通知还可以带一个参数。参数类型为复制的类型。值为在复制之前的最后一个值

![d67b190e-8529-45c2-9bcf-6d1d4b0e0c9d](./images/d67b190e-8529-45c2-9bcf-6d1d4b0e0c9d.png)



## 装备武器

actorComponent没有transform所以不需要设置attachment

```
简单来说，如果你的组件需要位置或旋转（如摄像机、模型），应继承 USceneComponent；如果只是处理逻辑、状态或数据（如血量、背包），继承 UActorComponent 即可。
```

制作自己的战斗组件![4951005a-a5dc-4f34-95cd-a42368052ee9](./images/4951005a-a5dc-4f34-95cd-a42368052ee9.png)

对于一个组件来说，可以直接指定其可复制。

![90ae95df-0726-4864-8616-692acb4ebfb7](./images/90ae95df-0726-4864-8616-692acb4ebfb7.png)



然后添加一个按键的增强输入为其绑定武器拾取的回调

这里需要注意，这里的装备就需要在服务器执行而不是客户端

这个函数会在组件初始化的时候调用。如果有需要可以写

![da6b1a1e-8b9d-4161-947f-f218b9132a3d](./images/da6b1a1e-8b9d-4161-947f-f218b9132a3d.png)



然后装备操作其实就是在手上建了个socket然后附加上去了。然后如果左手的动画没有靠齐的话，可以在动画里插几个帧来简单改下。

需要做的操作包括修改武器的状态，添加socket ,设置owner。关闭武器widget关闭武器拾取碰撞箱



然后绑定函数的时候做一下判断。因为我是使用的增强输入。所以我的逻辑会和他不一样。但是判断逻辑是一样的![3f5d4ddb-51ee-4d01-bf7b-ddb9bca6c465](./images/3f5d4ddb-51ee-4d01-bf7b-ddb9bca6c465.png)

![320a1059-a606-4582-8ed9-6a20a1abddc9](./images/320a1059-a606-4582-8ed9-6a20a1abddc9.png)



现在就有一个问题了。controller的输入不会在服务器执行。所以目前只有服务器的玩家可以捡起来。客户端的会被拦截

```
在整个流程中，PlayerController扮演了至关重要的角色。它就像你在服务器上的“代理人”，负责接收你的输入请求，并在服务器端代为执行。

值得注意的是，PlayerController本身不会自动复制，它在每个客户端和服务器上都独立存在。但它的RPC函数可以跨网络调用。
```

如果客户端看不到服务器捡起了武器。那么记得给被附加的actor即charater加上可复制和可复制移动

![c1c5613d-36ab-4e3b-92ea-c75aed06e430](./images/c1c5613d-36ab-4e3b-92ea-c75aed06e430.png)

但我这里实际上加上了也用不了。所以我直接重写了OnRep_owner在那里面调用了

以此来修改状态和附加

![b537cf0b-9a4f-497e-9c6e-cf84a1728f9e](./images/b537cf0b-9a4f-497e-9c6e-cf84a1728f9e.png)



## 想要让客户端也可以装备武器--RPC请求

![6786f539-f1b4-4515-af1e-e6f86200d684](./images/6786f539-f1b4-4515-af1e-e6f86200d684.png)

就需要一个rpc请求。即客户端发送一个请求。然后由服务器来处理

有两种rpc，可靠的和不可靠的。可靠的就相当于需要三次握手一样，比较消耗资源，最好不要在tick里用。会爆炸的

但是对于一次性的操作来说就还好

![c1f3128e-55c7-447e-933e-28a6bd6123d3](./images/c1f3128e-55c7-447e-933e-28a6bd6123d3.png)

实现需要这么写就和native的接口一样

![b4374a93-a09f-4bdd-a39e-4bd34b36a935](./images/b4374a93-a09f-4bdd-a39e-4bd34b36a935.png)

调用的话就在这里调用。rpc只会在服务器执行。

![1152e343-66bb-4db3-b807-0ce492261b34](./images/1152e343-66bb-4db3-b807-0ce492261b34.png)

好像这些新增的玩意都得重新启动编辑器才行。热加载没啥用

## 给武器的状态加上可复制并绑定复制提示函数。而不是在拾取时同意修改需要修改的函数

首先就是需要重写函数。来声明可复制属性

![470a63c3-cd43-4483-9993-368f82be4079](./images/470a63c3-cd43-4483-9993-368f82be4079.png)

然后给变量加一个修饰符

![d6776fe5-8287-4fe3-97f9-8f5f9dbacbd8](./images/d6776fe5-8287-4fe3-97f9-8f5f9dbacbd8.png)

然后完善对应的函数就好

![677c3af3-9e84-4e79-864a-2b93aeec94fa](./images/677c3af3-9e84-4e79-864a-2b93aeec94fa.png)





## 设置动画蓝图的持有武器姿势

需要在动画蓝图C++里再加一个变量是是否装备武器

combatComponent里面有一个装备武器的变量。动画蓝图类可以在update里检查是否为null

当然我其实没有复制这个指针。就你想自己添加一下复制也可以。在比如说setOwner里直接修改我觉得也可以

![880de5a7-67eb-4165-9d09-d4fe7f70eee1](./images/880de5a7-67eb-4165-9d09-d4fe7f70eee1.png)



然后核心关键就是使用blendByBool来进行混合

![31911327-c77e-4656-8684-9bea68af6968](./images/31911327-c77e-4656-8684-9bea68af6968.png)

这里就可以使用两台状态机来进行分别的动画计算



## 组件里设置可复制在构造函数里使用的函数为

![f3231a8c-5409-400f-a1bd-7c5763ee5799](./images/f3231a8c-5409-400f-a1bd-7c5763ee5799.png)

需要带这个default

```
日志明确指出： SetIsReplicatedByDefault is preferred during Component Construction.

在虚幻引擎中，Actor 组件的同步设置有两种方式：

SetIsReplicated(true): 用于运行时（Runtime）动态开启或关闭同步。
SetIsReplicatedByDefault(true): 专门用于构造函数（Constructor）中，用来告诉引擎该组件类默认需要同步。
你在 UCombatComponent 的构造函数中使用了 SetIsReplicated(true)，这在打包过程（Cook 阶段）生成类默认对象（CDO）时会被引擎拦截并抛出 ensure 错误，从而导致打包失败。
```



## 蹲下Crouch

这还是个character自带的函数我造。和jump一样

其实实在复制一个 是否蹲下的bool

![f76ba391-9c59-45ef-b359-5fa31bea4afd](./images/f76ba391-9c59-45ef-b359-5fa31bea4afd.png)



所以我们可以在动画蓝图里又加一个变量，是否蹲下

前提是得给movementComponent勾选上可以下蹲

![2c571ecf-5a40-4304-ad1f-6e14a7a72c31](./images/2c571ecf-5a40-4304-ad1f-6e14a7a72c31.png)

![7e2fcee8-6b04-457a-a428-dbd3019a40eb](./images/7e2fcee8-6b04-457a-a428-dbd3019a40eb.png)

然后解除下蹲就是un

![91322619-068b-4318-b935-b3d3ad269fb7](./images/91322619-068b-4318-b935-b3d3ad269fb7.png)



这个万一也不用在绑定的控制函数里写鉴权。因为如果客户端按下改的也只是一个boll。这个玩意会复制给所有的玩家来执行 

并且蹲下时会主动帮我们修改capsule的大小。并且移动速度也变低了。这些数据都可以在movement上修改

![d30e234f-c7d3-430e-a16d-c5797ca051b9](./images/d30e234f-c7d3-430e-a16d-c5797ca051b9.png)

![88c6e440-bfbd-431f-9a54-b2155053d57f](./images/88c6e440-bfbd-431f-9a54-b2155053d57f.png)



## 瞄准

首先就是需要做一下输入相关的工作

然后再动画蓝图里获取这个属性

然后在动画蓝图的各个状态比如下蹲，idle通过bool混合瞄准动画 

然后对于多人游戏的话，只需要把aiming 这个变量设置为可复制就好

但是！！！

复制只能从服务器发送给客户端。所以现在所需要的操作是做一个serverrpc然后让服务器修改属性。然后复制给各个客户端



![337d1ab1-6cd8-47a4-931b-229d8b49be3a](./images/337d1ab1-6cd8-47a4-931b-229d8b49be3a.png)

注意添加replicatede变量的时候需要在重写函数里声明可复制变量



## 奔跑混合空间

这里要做一个不止速度。并且还有方向的混合空间

为什么要做这个，其实原因是。如果你拾取武器之后还是设置角色的旋转使用的是跟随加速度方向。那么会出现控制器朝向和人物持枪射击的朝向不一致的问题。
解决这个问题就是直接让角色旋转跟随controller旋转。然后我们可以根据控制器方向和加速度方向的插值来播放是前进还是朝前后左右的运动动画

yawoffset是这个

然后lean的话

是角色旋转的上一帧和这一帧的角度的差值。来播放不同的旋转动画

所以需要每一帧存储上一次的旋转和这一次的旋转算出差值





这里这个aimRotation是世界坐标的。不是本地坐标的。其值为世界的X轴向左转会到-180 向右会到180

其实反应的就是人物的controller看向了的旋转。对比于getControllerRotation来说。后者就是局部的，其只管了他自己的球形旋转

![6251ad6b-b4cd-4ccd-8871-98b6866dfd92](./images/6251ad6b-b4cd-4ccd-8871-98b6866dfd92.png)

第二个这个是以X轴为基准的加速度的旋转值

![0640d24c-e956-43c3-8cf5-f8eb6153c6c4](./images/0640d24c-e956-43c3-8cf5-f8eb6153c6c4.png)



并且由于这些基础的移动数据都是对复制给了服务器的。所以可以直接同步

注意在关闭使用加速度控制朝向时这里也是需要复制的

![a88bb2ac-6b47-4cb0-9150-0d79f08ee0e4](./images/a88bb2ac-6b47-4cb0-9150-0d79f08ee0e4.png)

YawOffset的最终实现

![49e76725-aa13-4af0-9871-554b776f6e00](./images/49e76725-aa13-4af0-9871-554b776f6e00.png)



这个就是为什么不要用动画蓝图里的普通插值，而需要对yawoffset使用

FMath::RInterpTo  

```
这个函数专门针对 FRotator 做了优化，它在插值过程中会自动处理 “角度环绕” 问题。

假如目标角度从 179° 瞬间跳到 -179°（实际只跨过了 2° 的边界）。

普通的线性插值可能会绕个大远路（绕 358° 转过去）。

RInterpTo 会自动识别最短路径，直接跨过 0° 边界（只转 2°），确保无论瞄准方向如何变化，角色的身体永远朝最近的方向扭转，不会出现“脖子拧麻花”或者反向旋转 360° 

的诡异情况。  



YawOffsetNormalizeRotation（当前值）：这个是上一帧计算出来的、已经过平滑处理后的角度偏差值。

NormalizeRotation（目标值）：这个是上一行你问到的函数刚刚算出来的、原始的“速度方向 vs 瞄准方向”的差值（目标姿态）。

DeltaSeconds（时间步长）：这一帧的渲染时间，用于保证不同帧率下插值速度的一致性。

5.f（插值速度）：这是一个灵敏度系数。数值越大，追随目标的速度越快，延迟越小；数值越小，追随越慢，身体转动越“肉”或“沉重”。
```

这里是因为在动画蓝图里设置插值会从-180直接跳到180，在向后的时候会出问题。所以可以直接平滑具体某个值

然后因为左右扫射的时候会突然变化。动画会抽搐。需要设置一下这部分插值，直接让yawoffset平滑

![4d3993ac-5b43-4741-aebd-52acbad7751f](./images/4d3993ac-5b43-4741-aebd-52acbad7751f.png)

### 获取lean

![b5f3c4d7-131a-4f82-98d5-3e1da3d3cdcb](./images/b5f3c4d7-131a-4f82-98d5-3e1da3d3cdcb.png)

![a4fe31f0-226e-4126-81bf-8d29afa70750](./images/a4fe31f0-226e-4126-81bf-8d29afa70750.png)



我是感觉只有在前进的时候稍微带点lean就好了，你后退带什么lean

![2303b439-b1fa-4510-b839-4d2e0f7af8f4](./images/2303b439-b1fa-4510-b839-4d2e0f7af8f4.png)





## idle和jump

现在的移动蓝图主要被分为了蹲下和站立

然后在站立里边需要设置空闲和idle等



可以在movement组件里修改跳跃的力量和重力参数让其更快的掉落 

自己做一下就好l



## courch walking

也是自己做一下就好

不过这里记得是使用offsetYaw来做个混合空间



注意！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！

在修改动画的时候是先把骨骼调整好再按key



## 瞄准移动 aim move

就一样的利用yawoffset做一个混合空间。然后在移动时使用bybool来看用哪个混合空间



还有这里，在瞄准的时候速度应该降低。所以我们可以在IsAiming这个属性改变时做一些事情。比如说存储两个移速变量。然后不同的状态给movement设置不一样的

移动速度不用我们手动复制，movecomponent自己做了.但我们也得在rpc里在服务器设置最大移动速度这样才会更新到client

![acef0d97-382a-4622-94d7-7c6616bba982](./images/acef0d97-382a-4622-94d7-7c6616bba982.png)



## aim offset

大概需求和原理是。在角色不移动时。我们希望能够上下左右到处看并且不转动角色。并且播放动画。

原理。使用一个类似于混合空间的动画，其可以根据yaw和pitch的输入来确定使用哪个方向的动画。并且使用骨骼分层，spine_01下面的骨骼继续使用原本的动画，以上的骨骼混合成指定的aimoffset



就是说让动画可以跟随鼠标向上或者下左右

就是抽取这两的分别瞄准不同方向的单帧动画。然后做aimoffset

![ae9d6be0-69cb-4616-ae0a-dad266ecde66](./images/ae9d6be0-69cb-4616-ae0a-dad266ecde66.png)

![05945066-fd00-4bb9-9b1d-73b4e355fe09](./images/05945066-fd00-4bb9-9b1d-73b4e355fe09.png)

### aim off制作



```
Aim Offset（瞄准偏移） 是 Unreal Engine 中一种特殊的 混合空间（Blend Space）。它主要用于实现角色的定向瞄准逻辑（例如：玩家转动镜头时，角色的上半身、武器和头部随之上下左右摆动），而不会干扰下半身的移动动画。

其核心原理是 叠加式混合（Additive Blending）。它并不替换基础动画，而是将“瞄准姿态”作为增量叠加在当前的移动或战斗姿态上。

以下是实现 Aim Offset 的完整步骤：

1. 核心概念与准备
网格空间叠加（Mesh Space Additive）： Aim Offset 使用的动画序列必须被设置为“叠加”，且通常使用“Mesh Space”以保证骨骼旋转在不同朝向下都能正确叠加。
姿态准备： 你通常需要 9 个单帧动画（或从长动画中截取的姿态）：
中心（Center）、左中、右中
上方中心（Up）、左上、右上
下方中心（Down）、左下、右下
2. 设置动画资源（关键步骤）
如果你的动画不是叠加格式，Aim Offset 将无法正常工作。

在 Content Browser 中选中所有瞄准姿态动画。
右键选择 Asset Actions -> Bulk Edit via Property Matrix。
在右侧属性栏找到 Additive Settings：
Additive Anim Type: 设置为 Mesh Space。
Base Pose Type: 设置为 Selected Animation Frame。
Base Pose Animation: 选择你的“中心瞄准”姿态（例如 Aim_Center）。
保存所有更改。
3. 创建并配置 Aim Offset
右键点击 Animation -> Aim Offset，选择对应的骨骼网格体（Skeleton）。
打开资源编辑器，在 Axis Settings 中设置坐标轴：
Horizontal Axis (水平轴): Name 设为 Yaw，范围通常是 -90 到 90。
Vertical Axis (垂直轴): Name 设为 Pitch，范围通常是 -90 到 90。
将准备好的动画拖入网格中：
Aim_Up_Left 放在左上角，Aim_Center 放在中心，以此类推。
在 Preview Base Pose 属性中选择一个基础的 Idle 动画，以预览叠加效果。
```

底层机制通俗易懂的来说就是在编辑器阶段使用叠加和基础姿势算出偏移量。然后再实际的动画蓝图里需要一个姿势输入。然后在该姿势上应用偏移量



```
具体逻辑如下：

1. 离线阶段：计算“增量”（Delta）
当你在资源编辑器中设置 Base Pose Animation（例如 Aim_Center）时，引擎执行的是一次减法。

公式： 瞄准采样姿态 - 资源设置的基础姿态 = 纯粹的旋转增量 (Delta)
这意味着 Aim Offset 资源里存储的不再是完整的动作，而是骨骼相对于中心位置的“偏离值”。
2. 运行时阶段：应用“叠加”（Additive）
当你把 Aim Offset 放入 AnimGraph 时，它有一个 Base Pose 输入引脚。这个引脚通常连接的是你当前的 live 动作（比如跑步、走路或待机）。

公式： AnimGraph输入的基础姿态 + 离线计算出的 Delta = 最终输出姿势
消除冲突： 这种机制确保了无论你的角色是在奔跑还是跳跃，瞄准的偏移都会叠加在这些动作之上，而不会直接覆盖（Eliminate）底层动作。
```



首先需要根据瞄准和非瞄准提取各个方向的pose动画。

这样就可以导出单帧动画

![a957d893-4445-43ec-baf3-573324067f6b](./images/a957d893-4445-43ec-baf3-573324067f6b.png)

然后记得给导出的单帧动画设置为addictive动画并且设置base pose



### 获取yaw和pitch

原理就是在移动和奔跑时存储一下视野的rotator在停下来之后计算其yaw的偏移。pitch的话因为始终是一致的。所以全程都可以使用

![aa59e6d9-03f6-40b5-9cea-a43928691cd7](./images/aa59e6d9-03f6-40b5-9cea-a43928691cd7.png)



### 在动画蓝图里使用骨骼分层混合

```
1. 核心工作原理
该节点会将骨骼树分成两个（或多个）部分。它通过你指定的“分支过滤器（Branch Filter）”来决定哪些骨骼受 Blend Pose 影响，哪些保留 Base Pose。

白名单机制： 默认情况下，所有骨骼对 Blend Pose 的权重都是 0（即完全使用 Base Pose）。
层级传播： 当你指定一个骨骼（如 spine_01）作为过滤器时，该骨骼及其所有子骨骼（子孙层级）的混合权重会被设为 1。
混合计算： 最终姿势 = (Base Pose * (1 - 权重)) + (Blend Pose * 权重)。
2. 设置步骤与参数详解
在动画蓝图中点击该节点，在 Details 面板找到 Layer Setup：

Branch Filters（分支过滤器）
Bone Name: 输入起始骨骼名称（例如 spine_01）。
Blend Depth（混合深度）：
设置为 0：从该骨骼开始，所有子骨骼立即获得 1.0 的权重（硬切割）。
设置为 大于 0（如 3）：权重会在层级间平滑过渡。例如，spine_01 权重为 0.25，spine_02 为 0.5，spine_03 为 0.75，后续子骨骼为 1.0。这能消除（Eliminate）上下半身混合处的生硬折断感。
关键属性设置
Mesh Space Rotation/Scale Blend:
建议开启。在模型空间混合旋转，可以避免在局部空间混合时出现的关节扭曲问题，尤其是在混合不同方向的动画时。
Curve Blend Options: 决定动画曲线（如 Morph Targets）如何混合，通常保持默认。
3. 常见应用场景
场景 A：上半身动作覆盖（如边走边攻击）
Base Pose: 连接你的 Locomotion 状态机（走路/跑步）。
Blend Poses 0: 连接你的攻击动作（Montage 或序列）。
Branch Filter: 添加 spine_01。
结果： 腿部继续播放走路动画，腰部以上播放攻击动画。
场景 B：仅右臂动作（如招手）
Base Pose: 连接基础待机动画。
Blend Poses 0: 连接招手动画。
Branch Filter: 添加 clavicle_r（右锁骨）。
结果： 全身只有右臂在动，其余部位保持待机。
4. 性能与最佳实践
避免 Tick 内频繁更改： 尽量在编辑器里定死过滤骨骼，不要在运行时动态修改数组。
使用缓存姿态（Cached Poses）： 如果 Base Pose 的逻辑很复杂，先将其存入缓存，再多次连接到不同的混合节点，以优化性能。
检查骨骼名称： 骨骼名称必须与 Skeleton 资源中的完全一致，否则该分支将失效。
```



![653fe1b7-55b6-4a2c-9e6c-1ef0ca47414e](./images/653fe1b7-55b6-4a2c-9e6c-1ef0ca47414e.png)

然后在骨骼混合节点添加一下分层

![f46fd2f6-8a9c-4545-b873-107ae1b29e16](./images/f46fd2f6-8a9c-4545-b873-107ae1b29e16.png)

混合的原理就是对应的角标对应的就是该层级。可以设置该层级哪些骨骼。比如这里spine_01那么其骨骼分层下的子骨骼就会接受输入的动画。

然后深度默认0就是其子层级所有骨骼都全部应用输入的动画，如果是其他数字比如说3.那么就会在3层内递减的比例使用混合动画，更多的使用base 动画直到出了第三层就到0.

![d679efc8-80c7-4745-956f-d989d3c426ec](./images/d679efc8-80c7-4745-956f-d989d3c426ec.png)





### 多人游戏中的同步

现在的问题是服务器的yaw没有同步和部分pitch没有同步

```
为什么 YawOffset 传不过去？
Pitch (仰角) 的内置同步： ACharacter 类内部有一个内置变量 RemoteViewPitch。引擎会自动将服务器上的 Pitch 压缩成 1 个字节并同步给所有客户端。这也就是为什么通常上下看（Pitch）是正常的。
Yaw (水平偏转) 的缺失： 引擎默认没有提供 RemoteViewYaw。
同步逻辑断裂： 你在动画蓝图中计算 YawOffset 时，可能用的是本地的视角减去本地的 Actor 旋转。在你的屏幕上，这两个值都有数据；但在其他人的屏幕上，由于收不到你的 Controller 旋转，计算结果永远是 0，导致动画看起来是僵硬的

你需要创建一个被复制（Replicated）的变量，将服务器权威的瞄准数据分发给所有客户端。


你现在的 YawOffset 无法传递，是因为模拟端（Simulated Proxy）根本不知道该玩家的控制方向。通过 Character 将服务器上的瞄准数据同步给所有客户端是解决此问题的唯一标准做法。
```



至于为什么只默认同步了pitch

```
那为什么UE不同步yaw呢，明明拥有者的修改都会同步给服务器
这是一个非常经典的设计决策问题。Unreal Engine 之所以默认只同步 RemoteViewPitch 而不同步 Yaw（水平旋转），主要是基于带宽优化以及冗余数据消除（Elimination of Redundant Data）的架构考虑。

以下是深层技术原因：

1. 消除冗余：Yaw 通常等于 Actor Rotation
在大多数第三人称或第一人称游戏中，角色的 Actor Rotation（Actor 旋转） 本身就是由 Yaw 决定的。

UE 默认开启了 bUseControllerRotationYaw（或者通过 CharacterMovementComponent 的 bOrientRotationToMovement 实现转向）。
这意味着当玩家转动视角（Yaw）时，角色的身体本身就在旋转。
AActor 的位置和旋转是强制同步的基础数据。如果引擎再单独同步一个 ControllerYaw，那么对于模拟客户端来说，它会收到两个几乎完全相同的值。
为了消除（Eliminate）这种带宽浪费，引擎默认只同步 Actor 的旋转。
2. Pitch 与 Yaw 的物理意义不同
Pitch (仰角)： 改变视角高度通常不会带动整个角色模型的物理旋转（你抬头时，角色的脚不会离开地面旋转）。因为 Pitch 不改变 Actor 旋转，所以必须有一个专门的 RemoteViewPitch 来告诉其他客户端这个角色在往上看还是往下看。
Yaw (方位角)： 改变 Yaw 通常直接驱动角色的朝向。在同步了 Actor Rotation 后，其他客户端已经知道你面朝哪里了。
3. 带宽精简（Bandwidth Throttling）
Unreal Engine 的网络底层对 RemoteViewPitch 做了极端的压缩：它被转换为一个 1 字节（Byte） 的数据（将 0-360 度映射到 0-255）。 如果再增加一个 RemoteViewYaw，每个移动的 Actor 每秒都会多出额外的字节开销。对于拥有 100 个玩家的服务器，这种细微的节省能有效消除网络拥塞的风险。

4. 为什么你在做 Aim Offset 时会出问题？
当你实现 Aim Offset 时，你通常需要的是“控制器朝向”与“角色身体朝向”之间的差值（即：头转了但身体没转）。

在本地客户端： 你的视角转动是即时的，但身体旋转可能有延迟或限制，所以你能算出差值。
在模拟客户端： 由于引擎认为“既然你已经同步了 Actor 旋转，我就没必要告诉你控制器旋转了”，它切断了控制器 Yaw 的路径。
设计初衷： UE 的设计预设是：如果你需要做这种精细的、脱离身体朝向的瞄准逻辑（例如坦克炮塔独立旋转、或角色扭头看），这属于“具体业务逻辑”，应该由开发者根据需求决定同步频率和精度，而不是由引擎强制全局同步。
总结
引擎不同步 Yaw 是为了消除重复数据并节省流量。解决办法如前所述：

如果你的 Yaw 偏移只是暂时的（比如扭头），手动同步一个 Replicated 变量。
在动画蓝图里，利用已同步的 Actor Rotation 作为基准，仅同步那个差值（Delta），这是最节省网络资源的方案。
```

客户端的controller旋转通过rpc在服务器执行。但是服务器只复制了其他的一些属性不包括yaw给stimulus player

* **客户端 -> 服务器：** 通过 `CharacterMovementComponent` 的 `ServerMove` RPC 同步（极高频率）。
* **服务器 -> 其他客户端：** 默认只通过 Actor 同步**消除**后的结果（即 Actor 旋转），而不发送控制器原始 Yaw。
  
  

意思就是controller的yaw旋转没有复制函数。但是其控制旋转的操作会发送到服务器。所以服务器能够看到客户端的正确yaw。但是如果是p3也看不到p2的，以及p1的。所以我们需要把yaw做成可复制的。，然后在客户端算出来正确的yaw然后复制给每个客户端

![d3e379ee-ebf6-4aa4-8ad6-d5c8f966b60c](./images/d3e379ee-ebf6-4aa4-8ad6-d5c8f966b60c.png)

### 解决pitch的问题

通过打日志可以看出来。从0到负数时其值跳变为了

![152b6e69-9983-4d3c-91d4-62e14fb47e18](./images/152b6e69-9983-4d3c-91d4-62e14fb47e18.png)



其实上面也有提到就是在UE传输pitch这些旋转数据的时候为了减少网络带宽，所以把角度应映射为了一个比特

![7ad3dbe4-8960-4817-867b-9f0f60b978c9](./images/7ad3dbe4-8960-4817-867b-9f0f60b978c9.png)

但是问题是到了对端解压的时候，所有的负值都没有了。

所以需要手动处理一下映射

其实就是压缩的时候是从0-360压缩的，那么0 --90对应的就是270 - 360

![4e642125-093b-4983-848f-45c1fb8eddb5](./images/4e642125-093b-4983-848f-45c1fb8eddb5.png)





## fabrik ik 解决左手没有在武器正确的木托的问题

主要原理就是利用反向动力学，在各个武器的骨骼上做一个socket。然后把这个socket 的位置信息保存在Animation里。然后就可以给ik设定这个目标让其自动对其一下

![f43de6c2-6c1d-4a92-8b3d-d44953871544](./images/f43de6c2-6c1d-4a92-8b3d-d44953871544.png)

其实就是获取了socket的世界坐标点。然后将其转化成了相对于右手骨骼来说的相对坐标和偏移。存储起来然后给ik用

这里的end effector指的是末端求解器的坐标。由于我们是以右手为基准那么这里就要选右手骨骼在骨骼空间

然后SOLVER是指需要移动的骨骼，TIP时移动的首个骨骼，ROOT是指移动在哪里结束

然受输入的transform就是输入到了END EFFECTOR里 末端求解器相当于原本位置的变换信息，最终就会变换到socket的位置上。这样保证了只要我们的右手动画是正确的。不管如何左手都会在socket的位置

![dcc25bcf-02c5-43f0-b7b8-571a0bac8460](./images/dcc25bcf-02c5-43f0-b7b8-571a0bac8460.png)

并且由于在蓝图上使用transform时选择了no change rotation所以旋转对其没有用

然后调整武器上的socket就可以做到手正确的放在某个地方 



## 原地旋转

由于我们给角色在移动时默认使用yaw为0 ，静止时yaw区间为 -90 90 所以角色在原地只会转动那么多

超过-180之后会跳变回 90 所以本来在超过+-90度后就应该旋转了



搞了个枚举量

![f3491d3b-0daa-47a9-8b5f-13172a7fdc2a](./images/f3491d3b-0daa-47a9-8b5f-13172a7fdc2a.png)

就是说在动画蓝图里搞一个root rotation节点。然后在旋转到某个yaw值之后旋转root到yaw的我方向。然后切换旋转状态回不旋转。

同时这里的旋转的角度需要要做插值，不然就是一下就转过去了

这里只用输入yaw就好



```
是的，AnimGraph（动画图）每一帧都会被求值（Evaluate）。 只要你的动画蓝图处于激活状态，Rotate Root Bone 节点每秒会根据你的帧率（如 60FPS 或 120FPS）运行 60 或 120 次。它会不断地将你输入的旋转值应用到当前的姿态上。

2. 数值应用：它是“绝对偏移”而非“增量累加”
这是很多开发者产生误解的地方：

它不是 AddRotation： 如果你在节点里输入 Yaw = 1，它的意思是“将根骨骼旋转到偏离原始动画 1 度的位置”，而不是“每一帧都增加 1 度”。
表现结果：
如果你输入一个固定值（如 1），角色会保持在旋转 1 度的位置不动，看起来就像静态的偏移。
如果你想让角色“不停地转圈”，你必须在 Event Graph 里每一帧去增加变量的数值。
```



![0748f744-c33f-4f15-8c40-ee19bf58c51b](./images/0748f744-c33f-4f15-8c40-ee19bf58c51b.png)



![233889ef-0bd7-4702-af54-fd3f955650d4](./images/233889ef-0bd7-4702-af54-fd3f955650d4.png)



我无语了，yawoffset 和aimyawoffset搞混了



然后学他的修改ao_yawoffset还有一个好处就是，持枪动作不会突然跳变。因为yawoffset本身在变小，所以持枪的动作也在变小



## 修改网络传输频率



并且为stimulus的角色的动画蓝图实际上只有在收到网络数据时才会执行一次

所以在别人看来会有点卡卡的

如果想模拟低网环境的话就把最大传输频率改小就好了

然后那个最小复制频率其实就是当某个属性不经常修改时，会降低其复制频率



一般的网络设置是这么设置的

![8661265a-33fc-4233-a23f-eea69192978f](./images/8661265a-33fc-4233-a23f-eea69192978f.png)

当然也可以直接在C++里设置

![2db8553b-883d-4ed3-8f7b-bc2c9bf48626](./images/2db8553b-883d-4ed3-8f7b-bc2c9bf48626.png)



同时还可以在配置文件里修改服务器的默认tick。这是服务器将会每秒发送多少次数据给客户端

![15b79d3d-b089-4e98-8cb9-231406a59839](./images/15b79d3d-b089-4e98-8cb9-231406a59839.png)

```
[/script/onlinesubsystemutils.IpNetDriver] 
NetServerMaxTickRate=60
```





## 没有持有武器时的下蹲动画

可以修改旋转速率让其转身快一点 



然后jump是可以重写的，比如说在蹲下的时候按一下跳跃可以起立。记得重写之后要在绑定输入那里换绑定函数

![02c70a29-7fb8-435f-be49-50876ac41f08](./images/02c70a29-7fb8-435f-be49-50876ac41f08.png)





## 优化斜向前和斜向后动画

原本是在往左前和右后走的时候脚的方向不对。所以自己转了一下root和spine做了新动画贴到了-45和135的角度上

![806b0c4a-0c64-4551-ba2d-08440719281e](./images/806b0c4a-0c64-4551-ba2d-08440719281e.png)





## 添加脚步声和跳跃声音

打不开4.X的射击游戏。直接自己找素材做吧

这里再搞个随机数街道音高和音量上 

![4939236a-11fa-4457-bc7e-f27a1c4069e8](./images/4939236a-11fa-4457-bc7e-f27a1c4069e8.png)

```

```

# 武器开火

## 武器类型

主要是分为两种武器.投射物武器和射线检测武器

一个是真的会发射一个actor，一个是射线检测及时命中

![717204c8-16a7-446c-aa0b-2600e9645908](./images/717204c8-16a7-446c-aa0b-2600e9645908.png)

## 创建projectile  weapon子类继承于weaponClass

其多了一个盒型碰撞箱。这里没说是干嘛的。但是由于其开启了可视频道和静态频道以及设置为world dynamic通道。我才是子弹的碰撞箱



![1bbc6afe-18b0-44af-a10b-c4e29ad54ab3](./images/1bbc6afe-18b0-44af-a10b-c4e29ad54ab3.png)



## 创建开火蒙太奇

这个开火由于也需要叠加到offset上面所以他也得是addictive类型的动画。然后base pose就是分别的zeropose

然后就会算出对于zero pose的偏移量。然后加到动画蓝图里

![dde816c8-5da8-461c-bcaa-c5ed3549d765](./images/dde816c8-5da8-461c-bcaa-c5ed3549d765.png)



这里记得别用默认slot，新建一个slot用新的.然后使用的话需要先搞一个defaultSlot再改成改用的slot

![809568c7-c8a2-4c7c-bb04-f7f82d9672bb](./images/809568c7-c8a2-4c7c-bb04-f7f82d9672bb.png)

![a4530427-8059-46a7-84f1-2eaff0f64a29](./images/a4530427-8059-46a7-84f1-2eaff0f64a29.png)

然后把混入混出改一改。不然都基本看不出来

![538696f3-32d4-4877-8bce-0bcc14de95a2](./images/538696f3-32d4-4877-8bce-0bcc14de95a2.png)



### 然后需要做输入映射。来调用开火

即需要修改input和对应的绑定函数。这个函数在combat里实现



![05330bab-5a88-4148-b4eb-41a97b8a335f](./images/05330bab-5a88-4148-b4eb-41a97b8a335f.png)



操啊。难崩。在那里改了半天。发现在主动动画蓝图里调用slot就可以正确add但是在子动画蓝图里就不行。。。这是什么BUG。说是不同的动画蓝图间的蒙太奇数据是隔离的。所以最好是在主蓝图里加

![a2ef5aef-3c96-4411-a625-cc1d9b6bc7a1](./images/a2ef5aef-3c96-4411-a625-cc1d9b6bc7a1.png)

```
这涉及到 Unreal Engine 中 Linked Anim Graph（链接动画图表） 的一个核心架构特性：蒙太奇数据默认只在播放它的那个 AnimInstance 实例中有效。

当你调用 AnimInstance->Montage_Play 时，你通常是在主 AnimInstance 上调用的。而 Linked Anim Graph 实际上运行在一个子实例（Sub-AnimInstance）中，它们之间的数据是不互通的。

以下是原因分析及解决方案：

核心原因：实例隔离
主实例 (Main Instance)：接收到了 C++ 的指令，知道要播放蒙太奇，并且它的 Slot 节点会有数据。
链接实例 (Linked Instance)：它是一个独立的逻辑层。默认情况下，它不知道主实例正在播放什么蒙太奇。因此，你在子蓝图里放的 Slot 节点接收不到任何数据，自然无法产生叠加效果。
解决方案
方案 A：开启蒙太奇数据同步（最简单，推荐）
UE5 提供了一个开关，允许子实例共享主实例的蒙太奇评价数据。

打开你的 子动画蓝图（Linked Anim BP）。
在工具栏点击 Class Settings（类设置）。
在右侧 Details（细节） 面板中，找到 Animation 栏目。
勾选 Use Main Instance Montage Evaluation Data（使用主实例蒙太奇评估数据）。
编译并保存。
效果：开启后，主实例播放的任何蒙太奇，其插槽数据都会被同步到子实例的同名 Slot 节点中。

方案 B：在主蓝图处理 Slot（架构最清晰）
如果你的开火动作是通用的，通常建议将 Slot 节点放在 主蓝图 的 Linked Anim Graph 节点之后。

主蓝图图表结构：

Linked Anim Graph (Output Pose) -> Slot 'DefaultSlot' -> Apply Additive (Additive引脚)
Linked Anim Graph (Output Pose) -> Apply Additive (Base引脚)
Apply Additive -> Output Pose
这样做的好处：无论你切换哪种 Linked Layer（比如换成手枪姿态或步枪姿态），开火叠加逻辑都能统一生效
```





## 开火动画与特效

我们可以在动画里播放这个动画

只需要要在weapon类里加上一个动画资产属性

![703df496-598c-4579-b002-619088cb88f9](./images/703df496-598c-4579-b002-619088cb88f9.png)

然后定义一个开火功能来播放动画

![64ff259b-5ef4-4302-864f-938b5f7ea1b1](./images/64ff259b-5ef4-4302-864f-938b5f7ea1b1.png)



## 多人下的开火

### 通知按下了按钮

使用serverrpc通知服务器这个开火了

### 如何同步开火到各个客户端

实际上我们并不能够直接使用replicate notify因为那个是在数值改变的时候才会执行一次。如果我们的全自动武器一直按着，那么动画播完之后就不会再播了

可以看到，从服务器处发起的多播rpc会在所有的客户端上执行



相当于执行路径为 clinet按下按钮使用serverrpc ->server收到然后调用multicast rpc -> 在所有客户端上的这个player执行功能

![d336e4cf-2434-412e-ba2e-0277090fde27](./images/d336e4cf-2434-412e-ba2e-0277090fde27.png)

![5123f3f2-64e1-4ca6-9c1e-b33f0ffb636b](./images/5123f3f2-64e1-4ca6-9c1e-b33f0ffb636b.png)

![60fcaa41-a3a2-4647-a948-164bb389b7cf](./images/60fcaa41-a3a2-4647-a948-164bb389b7cf.png)



## 计算击中目标

原理是。获取屏幕的size然后算出中心点坐标。然后转换为世界坐标。然后使用linetrace来看看击中了什么

对于射击游戏来说一般是不希望角色在屏幕的正中间的。所以可以在杆子处socket offset设置一点。这会让摄像机偏移弹簧杆的socket一部分。然后杆子也可以缩短点

![3f09b5db-3706-4947-92e2-f44e871732e5](./images/3f09b5db-3706-4947-92e2-f44e871732e5.png)



![d4721dba-4d61-48d0-91c2-6bec6e5ea632](./images/d4721dba-4d61-48d0-91c2-6bec6e5ea632.png)





## 在开火时生成弹丸

然后搞一个蓝图类继承与Aprojectile作为弹丸生成

注意这里这个弹丸类其实就是自己创建的带一个BOX的ACTOR类

![68a43e58-bd4f-46d3-9f3d-f98da08c1eeb](./images/68a43e58-bd4f-46d3-9f3d-f98da08c1eeb.png)

![a9b5c4b8-8062-4bd6-b64c-ce7f009e5475](./images/a9b5c4b8-8062-4bd6-b64c-ce7f009e5475.png)

然后设置碰撞箱可见加粗

给弹丸武器类加一个成员变量为要生成的弹丸

![e8c85c26-e710-4a62-891e-5fffe43ced8c](./images/e8c85c26-e710-4a62-891e-5fffe43ced8c.png)

修改一下父类的开火函数。然后重写他

![a51501dd-00fb-4488-a949-16edf002a2c2](./images/a51501dd-00fb-4488-a949-16edf002a2c2.png)



然后需要在枪口生成弹丸。然后枪口已经有一个socket了可以复用那个

![060443ac-b252-4ba2-8d3f-56c988ad7494](./images/060443ac-b252-4ba2-8d3f-56c988ad7494.png)



这是我的版本

![5d0f77c6-eac6-42e7-ba7c-64a9da2bdf58](./images/5d0f77c6-eac6-42e7-ba7c-64a9da2bdf58.png)



## 为弹丸添加专属移动组件

有一点好的就是他和角色的运动组件一样，会处理复制

![9c7fbab3-9ca8-42aa-a7d8-c1f240eb3258](./images/9c7fbab3-9ca8-42aa-a7d8-c1f240eb3258.png)

![69e310f7-bc22-4688-9dde-4e204b1c74db](./images/69e310f7-bc22-4688-9dde-4e204b1c74db.png)



然后可以改初始速度

![0e9bbb30-61fc-4061-95f7-25dc81cd722a](./images/0e9bbb30-61fc-4061-95f7-25dc81cd722a.png)



## 添加子弹飞行特效

这就是为什么开启了可复制后。特效也可以一起复制的原因。因为其在被复制到客户端之后也完整的经历了一边初始化流程 



```
是的，构造函数会在客户端执行，且不建议在其中进行权限判断。

执行逻辑：当服务器通过网络复制生成一个 Actor 时，客户端会经历完整的类实例化过程。这意味着 C++ 构造函数会在客户端被调用一次，以创建组件和设置默认值。
权限判断的坑：在构造函数执行期间，Actor 的 NetRole（网络角色）尚未通过网络同步初始化完成。
如果在构造函数里写 if (HasAuthority())，结果通常是不可靠的（通常会默认为 true 或返回类默认值）。
后果：如果你在构造函数中编写了不带判断的代码，它会同时在服务器实例和每一个客户端实例上运行。
```

projectile tracer

并且其实生成子弹都应该交给服务器来做。比如说把目标位置通过RPC传给服务器然后广播出来

![a1fce684-52e7-439b-b802-9602c50e3277](./images/a1fce684-52e7-439b-b802-9602c50e3277.png)



![47b814d7-7974-47c8-9e75-e39ea9aafd87](./images/47b814d7-7974-47c8-9e75-e39ea9aafd87.png)



这里需要注意。在没有标注bReplicated的类里。其会与CS逻辑分离。他自己其实是拥有authority的，但是只要设置了可复制。那么就只有在服务器中是authority的



![de1042f8-cde3-4cb8-bbd2-b831acdb1203](./images/de1042f8-cde3-4cb8-bbd2-b831acdb1203.png)

记得给弹丸开启可复制



![6077200c-b566-44ea-9b22-2339d027d966](./images/6077200c-b566-44ea-9b22-2339d027d966.png)



## 复制target坐标

因为实际上stimuluis的本地角色的controller的旋转移动是不会同步的。所以其本地算出来的target只是直直的向前。所以可以直接同步target过去

所以实际上。因为stimulus角色的播放蒙太奇是通过多播实现的。可以直接通过多播的参数传数据过去



然后网络传输是就要注意了。这个是FVector在网络传输中优化的类型

![5e3c4af1-6c01-4d67-955a-686cd2a447e2](./images/5e3c4af1-6c01-4d67-955a-686cd2a447e2.png)



## Projectile碰撞事件

在碰撞到的时候应该销毁并且发出音效

做一个回调绑定到collision的Onhit委托上

![f57b0116-b8db-48dc-8c90-e241be08874d](./images/f57b0116-b8db-48dc-8c90-e241be08874d.png)





![5a2aceb9-337c-498b-97ca-cec2197629be](./images/5a2aceb9-337c-498b-97ca-cec2197629be.png)

需要播放受击粒子和受击音效

![aff85406-14e3-4515-8566-fe5651c422d7](./images/aff85406-14e3-4515-8566-fe5651c422d7.png)

![eddb4a02-01a8-4fac-9e50-86137cd5b4d9](./images/eddb4a02-01a8-4fac-9e50-86137cd5b4d9.png)

![2c45de8d-8047-4279-baa0-792e381ccdeb](./images/2c45de8d-8047-4279-baa0-792e381ccdeb.png)



但是这时候你会发现因为碰撞回调只在服务器上绑定了。所以特效和击中声音只能在服务器上听到。虽然可以用多播RPC让所有的客户端都播放。但是这样不是最高效的。尽量减少网络带宽需求

因为在播放后会destroy所以可以重构destroy，在各个客户端摧毁的时候播放特效和音量



所以在onhit里面直接destroy就好。然后在destroy里边播放效果

![7d0f5887-b93b-4f73-84fc-8862e3d29bdb](./images/7d0f5887-b93b-4f73-84fc-8862e3d29bdb.png)

## 产生子弹壳

模型是这个

![719e51e8-6167-4de1-a23c-9211fc30a04b](./images/719e51e8-6167-4de1-a23c-9211fc30a04b.png)

然后在枪械的模型上有一个socket



![cd35b59a-680e-48e2-a4ae-761cbe37ead4](./images/cd35b59a-680e-48e2-a4ae-761cbe37ead4.png)



然后简单的从actor继承一个类来做弹壳类



然后在武器类里加一个subclass成员为子弹类

然后再广播播放蒙太奇的时候再加上个生成ACTOR就好

![70e83192-532f-4d93-8ca5-492819c7d27c](./images/70e83192-532f-4d93-8ca5-492819c7d27c.png)

然后记得改一下弹壳的阻挡不要阻挡摄像机了



### 添加物理模拟和弹出特效和落地音效

开启模拟，开启重力，在生成时应用力。注意这里写的是Actor的向前向量。由于我们之前旋转子弹的时候把socket 的x轴旋转到了朝外边。所以应用向前就是向外

![22674654-d392-4abc-82d4-3e8c570b7098](./images/22674654-d392-4abc-82d4-3e8c570b7098.png)

然后这里的向前向量可能还需要乘以一个数值。单位向量太小了.这里比较好的实践是* 5



![09305e3a-d6b1-4820-a057-3325b81b9aeb](./images/09305e3a-d6b1-4820-a057-3325b81b9aeb.png)



#### 让子弹变红色一点，这需要复制材质

![4bad235b-50c3-4a33-aae1-a9633810ff7e](./images/4bad235b-50c3-4a33-aae1-a9633810ff7e.png)

实际上使用的这里。在基础材质那里。我们可以添加一个变量接到发光通道上。然后复制一个材质实例，给他修改为那个颜色。然后让子弹使用复制的材质.

按住4再按左键会出来一个4D向量.然后后右键转化为变量

![0f2b37d9-cf9e-40e8-b13f-4c59201d16d2](./images/0f2b37d9-cf9e-40e8-b13f-4c59201d16d2.png)

![244e9c4e-93f8-423a-9f3b-cbcabe2058c3](./images/244e9c4e-93f8-423a-9f3b-cbcabe2058c3.png)

然后在设置里把alpha拉满，改下颜色。会让子弹变成这个颜色

![b0ba9144-b008-4e7a-acc2-b3739ae6ce2e](./images/b0ba9144-b008-4e7a-acc2-b3739ae6ce2e.png)

#### 然后我可以做一个跟随事件减少alpha值的效果。让其回归正常颜色

其实就是根据基础材质生成一个动态材质。然后通过参数名获取参数。然后修改再回填

```
void ABulletShellBase::InitializeDynamicMaterial()
{
    if (BulletShellStaticMesh)
    {
        // 创建并应用动态材质实例
        DynamicMat = BulletShellStaticMesh->CreateAndSetMaterialInstanceDynamic(GlowMaterialIndex);
        if (DynamicMat)
        {


            // 获取材质中原本设定的颜色，确保 RGB 不会被覆盖为黑色
            bool bFound = DynamicMat->GetVectorParameterValue(ColorParamName, BaseColor);
            if (!bFound)
            {
                UE_LOG(LogTemp, Warning, TEXT("找不到材质参数: %s ! 请检查材质中的变量名。"), *ColorParamName.ToString());
            }
            bIsFading = true;
        }
        else
        {
            UE_LOG(LogTemp, Error, TEXT("无法创建动态材质实例！检查 GlowMaterialIndex 是否正确。"));
        }
    }
}

void ABulletShellBase::ModifyGlowAlpha(float DeltaTime)
{
    if (bIsFading)
    {
        // 我们根据 DeltaTime 计算本帧要扣除的量
        float DecreaseAmount = FadeRate * DeltaTime;

        // 更新 BaseColor 的所有通道 (R, G, B, A)
        // 使用 FMath::Max 确保它们不会减成负数
        BaseColor.R = FMath::Max(BaseColor.R - DecreaseAmount, 0.0f);
        BaseColor.G = FMath::Max(BaseColor.G - DecreaseAmount, 0.0f);
        BaseColor.B = FMath::Max(BaseColor.B - DecreaseAmount, 0.0f);
        BaseColor.A = FMath::Max(BaseColor.A - DecreaseAmount, 0.0f);

        if (DynamicMat)
        {
            // 将整体衰减后的颜色应用到材质
            DynamicMat->SetVectorParameterValue(ColorParamName, BaseColor);
        }

        // 检查是否所有通道都已经归零（实现完全消除 Elimination）
        if (BaseColor.R <= 0.0f && BaseColor.G <= 0.0f && BaseColor.B <= 0.0f && BaseColor.A <= 0.0f)
        {
            bIsFading = false;
            SetActorTickEnabled(false);

            // 如果弹壳完全不可见了，通常在这里执行销毁
            // Destroy(); 
        }
    }
}
```



#### 销毁ACTOR

因为这个其实是多播然后在本地生成的。所以不需要开启复制啥的。直接在本地销毁就好。也没啥特别的

使用Onhit掉落到地面之后开启destroy倒计时

因为开启的是mesh的onhit所以需要开一下这个函数



```
控制内容：它控制的是 UPrimitiveComponent::bNotifyRigidBodyCollision 这个布尔变量。

触发条件：启用后，当该组件与另一个物体发生基于物理模拟（Physics Simulation） 的碰撞时，引擎会生成碰撞事件。 注意是基于物理。

如何响应：

C++：你会重写 NotifyHit 函数，或者绑定 OnComponentHit 委托。
```



![3d52d774-00f7-487e-a0b0-afd8bf74f080](./images/3d52d774-00f7-487e-a0b0-afd8bf74f080.png)

碰撞之后就给他关了

![da22cbfc-8d07-4e04-a297-86809647f3c1](./images/da22cbfc-8d07-4e04-a297-86809647f3c1.png)



#### 添加音效

这里的资源其实就是从git上下载下来的

[GitHub - DruidMech/MultiplayerCourseBlasterGame: A complete multiplayer shooter project. This project accompanies the Udemy course that teaches how to create it. · GitHub](https://github.com/DruidMech/MultiplayerCourseBlasterGame)



然后做一下声音的衰减就好





# 武器瞄准

## blaster HUD与player controller  与准心绘制

![c0abefb7-681a-4637-8d84-f80a108a137d](./images/c0abefb7-681a-4637-8d84-f80a108a137d.png)

controller就是继承于player controller类就好

HUD如下

![e147ec67-4995-497c-aede-ad65e7dd1d24](./images/e147ec67-4995-497c-aede-ad65e7dd1d24.png)

然后重写这个函数。这个其实就是每一帧执行的UI更新函数

然后创建蓝图对象。然后设置到GameMode里

![b93e58f0-8a80-4a60-ab6c-5296f5711489](./images/b93e58f0-8a80-4a60-ab6c-5296f5711489.png)



然后准星的话应该是依托于武器的不同而不同。所以准星的图放在武器上

还搞了五个部分

![6e1e6b9e-6f65-438b-bc73-30c1e7f68dc3](./images/6e1e6b9e-6f65-438b-bc73-30c1e7f68dc3.png)



这些个资产也是放在git里的

然后直接托还拖不进去得再文件浏览器里复制粘贴到content。然后记得修改压缩设置为user2d![768054ed-238a-4426-ab12-577a7a309c99](./images/768054ed-238a-4426-ab12-577a7a309c99.png)

再HUD里自定义了一个结构体方便存放这几个准星

 ![f988800d-e792-450b-a3a3-272f91eb6e17](./images/f988800d-e792-450b-a3a3-272f91eb6e17.png)



然后可以由combatComponent在tick里调用。因为准星会受到速度等各种因素影响

![c4454b91-f9cb-4da6-acf9-88d19e0cf7bc](./images/c4454b91-f9cb-4da6-acf9-88d19e0cf7bc.png)

然后combat拿一下controller再由controller获取到HUD

![3357f926-ca6d-44f5-899c-483a9853e8a3](./images/3357f926-ca6d-44f5-899c-483a9853e8a3.png)

![0799c9f1-44a4-40d0-90c5-e211b0e0ce68](./images/0799c9f1-44a4-40d0-90c5-e211b0e0ce68.png)

![0ab9513b-5083-4285-8217-171d1dfd176f](./images/0ab9513b-5083-4285-8217-171d1dfd176f.png)



## 实际绘制准心

在HUD里对于每一个准心部件都做一个类似的操作。去绘制他。然后这几个其实都是完整的贴图。直接都贴到中心点就好

![9bda932a-d9ca-4f17-8ef4-afa6ee684d1b](./images/9bda932a-d9ca-4f17-8ef4-afa6ee684d1b.png)

## 根据速度缩放准星

可以在结构体里面加一个缩放比例。然后顺便定义一个最大缩放位移。然后根据比例算位移

![3913e3b2-95b0-43c3-b9d9-ecde1ac9ce7d](./images/3913e3b2-95b0-43c3-b9d9-ecde1ac9ce7d.png)

这样根据速度来计算出spread系数。然后映射到0-1来传给HUD来进行缩放。之前在算pitch的偏移的时候用过这个

![5a5779d8-f444-4f07-b86b-dd9c1fb609b6](./images/5a5779d8-f444-4f07-b86b-dd9c1fb609b6.png)

他这里还做了一个空中的插值。让其在空中跳跃的时候能够拓张的更大。我是觉得没啥必要，只要你算velocity的时候把z加上不久好了.

但是还是加上了。熟悉一下插值的使用

![c4cd8d25-b51d-4e34-b4aa-4c6706666eff](./images/c4cd8d25-b51d-4e34-b4aa-4c6706666eff.png)



## 修复武器和子弹射出方向不对的问题

可以通过这个方式来获取到枪管的朝向调试线。可以看到其瞄准方向和子弹射出去的方向不一样的

![f4b20d5d-4d1b-4507-9426-68644ee4f001](./images/f4b20d5d-4d1b-4507-9426-68644ee4f001.png)

![19c0933a-de80-41ac-bf88-b99ad8f0de09](./images/19c0933a-de80-41ac-bf88-b99ad8f0de09.png)



其实原理就是说可以获取右手骨骼的变换。然后计算出其转到目标所需要的旋转。然后把这个旋转在动画蓝图里应用到手骨上。让其枪口始终指向瞄准的目标。但是这样就必须在有武器的每一帧都计算旋转



![beac6d1c-b626-465c-9b1a-adbf24111491](./images/beac6d1c-b626-465c-9b1a-adbf24111491.png)



<img src="./images/9bed7f51-bcec-4893-b4e8-94e22c7834c8.png" title="" alt="9bed7f51-bcec-4893-b4e8-94e22c7834c8" data-align="right">

此时会发现fabrik没有正确的运行。因为我们在做了fabrik之后又旋转了其基准的右手。所以在旋转了右手之后再应用fabrik就好 。

因为动画蓝图实际上不会真正的修改骨骼的旋转。每次开始时fabrik使用的transform数据都是错误的

然后想要所有人都是同步的话，得给aimTarget加上replicate这会导致带宽很大，毕竟这玩意基本上每帧都在更新。所以直接放弃stimulus的更新。只搞monitonous的

计算target也要变成有武器时每帧计算



记得只在locallycontrolelr混合。因为其他的stimulus其实都没有target 这个值复制的



然后还有一点是。因为右手骨骼的x是朝向内部而不是外边。所以正好是相反的。我们给他应用旋转会导致其正好相反。

所以我们可以可以修改一下计算的end

![bb07b316-6dfe-41b4-96ee-49c921c24cb1](./images/bb07b316-6dfe-41b4-96ee-49c921c24cb1.png)

这样获取到反方向的一个目标.后者变为了一个向量。加到了前者的location上



然后还有一个问题是。如果突然瞄准的目标变了，比如说从很远的地方瞄准到了很近的地方，那么手就会突然跳变。这里也给rotator搞个插值



## 瞄准时放大



FOV: filed of view 视野范围 

希望不同的武器有不同的放大参数。写到武器类里就好

 ![8759afb0-39c0-482b-82c2-58f3812f10bf](./images/8759afb0-39c0-482b-82c2-58f3812f10bf.png)

然后在combat里边也搞了点FOV设置

![0aafa6f1-d890-427c-93d4-705ec47fd41a](./images/0aafa6f1-d890-427c-93d4-705ec47fd41a.png)





相机类里是有默认的FOV设置的。是一个成员变量

![5a615eb7-34b3-43df-a3a3-0dac74f9f6c1](./images/5a615eb7-34b3-43df-a3a3-0dac74f9f6c1.png)



然后再tick里使用插值和插值速度把FOV变成武器所设置的fov

然后不瞄准的时候应该插值回本来的默认FOV，但是这个切换的速度。我觉得应该和武器的一致

![8c719ef1-67cb-46f8-9c8a-5d3db012e863](./images/8c719ef1-67cb-46f8-9c8a-5d3db012e863.png)



但是还需要注意。这个设置FOV单纯的就是把图像放大了。所以看远处会有些模糊

然后在相机设置中。一个是景深，能够让远处的物体不模糊，一个让近处的物体不模糊

![60f97a84-ae5c-4468-84a1-aca7f5b91260](./images/60f97a84-ae5c-4468-84a1-aca7f5b91260.png)

![d665dfbb-e191-4530-9289-fdb51a19b064](./images/d665dfbb-e191-4530-9289-fdb51a19b064.png)

### 拓展。可以修改开镜时的鼠标移动速度减少。

在控制相机旋转的地方乘一个系数就好

就是给武器加一个鼠标速度参数。然后再

![425beed6-0caa-44b5-9213-facb50b2e209](./images/425beed6-0caa-44b5-9213-facb50b2e209.png)





## 在瞄准时收缩准星。在射击时扩散准心

其实就是在更新缩放参数是加一个影响部分而已。然后根据isaim做一下插值。

但是我在想这玩意如果不动直接瞄准岂不是会到负值。当然也可以简单的在factor里边加一个固定的正值来抵消缩放。但是这样明显是不合理的。因为迟早会到负值



所以我可能在最后会做一个映射。将factor的范围重新映射回 0-2 





然后开枪扩散的话也就是在开枪时不在服务器，直接在本地就可以设置这个factor。然后在update里一直interp他到 0。

![ce20af4e-f07d-45b8-9914-c3a4c9305658](./images/ce20af4e-f07d-45b8-9914-c3a4c9305658.png)



## 让准星在traceTarget击中的是实现了命中接口的对象时准星变红

我准备做一个can be hit的接口。这样就能检测是否被命中射线击中和是否变红之类的

然后击中检查的时候可以不用转换，其实提供了一个接口，不过注意需要传入U版本的接口类

![16f3ba04-0704-4bab-95eb-cc0b568fa59b](./images/16f3ba04-0704-4bab-95eb-cc0b568fa59b.png)



然后再绘制的时候不硬编码白色，而是根据一个变量来。当发现是实现了这个接口的actor时修改颜色就好，不是的话记得把颜色改回去





## 避免目标选中自己

如果当摄像机离墙壁近的时候我们其实是可以选中自己的

又或者别人·其实是挡到了摄像机，但是没有挡到人。子弹会向人的后方射去



解决方法就可以是。把linetrace的起点向前移动。移动距离就是spring arm的距离再加一点

又或者直接从socket作为开始点。然后end不变 不能使用socket因为其会从一个比较低的地方向远方检测。会导致最终的击中点都偏下方

所以我觉得还是最好依据springarm的长度在world direction的方向往前走点就好

这个长度可能需要调一下就是了

![ed791fff-24ae-46d6-bc08-9d3ed72e8ba9](./images/ed791fff-24ae-46d6-bc08-9d3ed72e8ba9.png)



### 然后还有一个问题是，当人物靠近墙体时应该隐藏人物在个人视角里

![0391cd36-9eec-4459-97cb-83768182b435](./images/0391cd36-9eec-4459-97cb-83768182b435.png)



## 具体击中角色

### 制作受击蒙太奇动画。以addictive的形式

其实就是原有的受击动画做成addcitive而已

然后做一下不同方向的受击动画。然后到时候算一下受击方向调用不同的动画

可惜接口里不能写变量。

只有做一个结构体传入了



然后在服务器出发了碰撞事件之后发一个RPC多播出来。让所有的客户端都播放对应的蒙太奇，不可靠都行。这个不重要

![bec83a8e-ecc1-40c4-9c09-48d4db7ac7c3](./images/bec83a8e-ecc1-40c4-9c09-48d4db7ac7c3.png)



此时有个问题是。我们后续想要做部位判断。那么就最好不要击中胶囊体

胶囊体目前和mesh都是pawn类型。一个办法是让胶囊体不block worlddynamic

还有一个方法是给胶囊提设置自定义类型

![5450894d-1ccd-4f06-8176-deaf30d0940f](./images/5450894d-1ccd-4f06-8176-deaf30d0940f.png)

最多18个，然后会按照顺序进行排序，但是这个使用数字不是很清晰。搞一个宏更方便的识别

![07fe52e9-7f2a-4245-bfd5-efcdeb96a959](./images/07fe52e9-7f2a-4245-bfd5-efcdeb96a959.png)

![d58152e6-1ab2-45c2-a5b3-2468c24c2ea0](./images/d58152e6-1ab2-45c2-a5b3-2468c24c2ea0.png)

然后设置子弹阻挡这个自定义通道就好,

![7b8e2a79-2d6c-4538-8a9d-750b73b70af7](./images/7b8e2a79-2d6c-4538-8a9d-750b73b70af7.png)

对mesh也要设置一下自己的类型

![6b1329a2-90a4-420c-a268-99cf520d61e7](./images/6b1329a2-90a4-420c-a268-99cf520d61e7.png)



## 平滑移动复制

之前就有注意到了。有时候sitimulus会奇怪的抖动

这是因为在复制root的移动。而动画蓝图的移动数据其实是每一次网络传输再更新一次



所以对于stimulus的对象来说我们最好做一个新的处理

他的处理其实就是直接放弃了再sitimulus角色上处理aimoffset_yaw转而是如果转了一定角度就播放旋转动画然后实际上跟随controller进行旋转

我是角色不太好就是了





即最终效果是。只有实际控制者才能看到aimoffset其他角色都是直接朝向目标方向的



## 全自动开火

要给加一个开火计时器，然后绑定一个回调

![41f3af62-c3c1-4f90-babb-d6d6520d6f6b](./images/41f3af62-c3c1-4f90-babb-d6d6520d6f6b.png)



![4dda1a0b-4e00-48e3-b796-3e391988e07f](./images/4dda1a0b-4e00-48e3-b796-3e391988e07f.png)

![37615c48-20c3-4f00-b23b-69c992587524](./images/37615c48-20c3-4f00-b23b-69c992587524.png)



但是并非所有武器都是全自动的。所以需要有个变量设置一下





我准备把input里面改成按下和结束而不是开始。然后做一个bool记录是否按下。在自动开火里检测是否按着的



然后我还在做了个开火模式切换功能



## 修复射速过高时音效丢失问题

这里有最多可存在实例。但是做好的解决方法还是用metasound。 动画蓝图这种播放方式还是太耗费资源了

![be32e283-6b7f-40eb-a82c-1554ab3c0203](./images/be32e283-6b7f-40eb-a82c-1554ab3c0203.png)

```
在制作高射速武器（如机枪或冲锋枪）时，音效出现“中断后再次播放”或“排队播放”的现象通常是由于 音频并发控制（Audio Concurrency） 或 音频资源设置 不当导致的。

当射速极高时，短时间内触发了过多的音效实例，引擎为了保护性能会限制同时播放的声音数量，从而导致旧的声音被强制关闭（Eliminate）或新的声音无法进入播放队列。

以下是解决该问题的专业步骤和建议：

1. 核心概念：音频并发与语音剔除
并发限制 (Concurrency Limit)： 引擎默认会限制同一个音效资产同时播放的数量。如果限制太低（例如 16），高射速下很快就会达到上限。
语音盗取 (Voice Stealing)： 当达到上限时，引擎需要决定是“停止最老的”、“停止最响的”还是“不播放新的”。
尾音重叠： 如果你的音效文件较长（包含环境余响），高射速下多个音效的余响会迅速堆积，触发引擎的性能保护机制。
2. 资源设置检查清单
请按照以下步骤优化你的音效资产：

创建/修改音效并发资产 (Sound Concurrency)：
在内容浏览器中右键点击 -> Audio -> Sound Concurrency。
将 Max Count 设置为一个合理的值（如 32 或 64）。
将 Resolution Rule 设置为 Stop Oldest（停止最老的）。这样可以确保最新的枪声总能被听到，而旧的尾音被自动消除（Elimination）。
检查音效波形文件 (Sound Wave)：
打开你的开火音效文件，观察波形图。
如果波形末端有很长的静音区域，请务必剔除。即便没有声音，只要播放头没停止，它依然占用一个语音通道。
调整音效类 (Sound Class)：
将武器音效指定到一个专门的 Sound Class（如 “Weapon”）。
确保该类的 Max Voice Instances（最大语音实例数）没有被设置得太小。
3. 高射速下的最佳实践：使用 MetaSounds
对于高射速武器，直接通过动画通知（AnimNotify）播放独立音效并不是最优解。建议使用 MetaSounds（UE5 的新一代音频系统）：

单一实例逻辑： 不要每次开火都播放一个新的声音。相反，创建一个 MetaSound，它接收一个“开火（Trigger）”输入。
内部循环： 在 MetaSound 内部使用 Trigger Repeat 节点，或者通过变量控制循环。
优势： 无论射速多快，它只占用 一个 语音通道，通过改变 MetaSound 内部的播放频率来实现连发，这样可以彻底消除（Eliminate）因并发限制导致的卡顿。
4. 逻辑实现建议（蓝图/C++）
如果你依然坚持在动画通知中播放音效，请尝试以下逻辑：

图表配方 (Graph Recipe)：

节点： Spawn Sound Attached（而不是 Play Sound at Location）。
变量： 保存返回的 Audio Component 引用。
逻辑： 在下一次开火前，检查上一个 Audio Component 是否正在播放。如果射速极高，可以考虑在播放新声音前手动调用 Stop。
5. 性能与优化建议
避免 Tick： 计算射速间隔应使用计时器（Timer）或动画蒙太奇的速率，避免在 Tick 中计算。
音频预取： 确保音效设置为 “Load on Retain” 或适当的加载组，防止因加载导致的微小延迟。
调试工具： 在编辑器运行时输入控制台命令 au.Debug.Sounds 1，你可以实时看到当前有多少个声音实例在运行，以及哪些声音被剔除了。
通过调整 Sound Concurrency 的 Stop Oldest 规则，你应该能立即看到明显的改善。如果需要处理极高射速（如每分钟 1200 发以上），请务必转向 MetaSounds 方案。
```







# 健康状态与玩家数据统计

![0119447a-8ceb-49e8-a0fc-759849c97bb7](./images/0119447a-8ceb-49e8-a0fc-759849c97bb7.png)



![b1e2ee0e-dc47-4350-9758-15b7765d8c37](./images/b1e2ee0e-dc47-4350-9758-15b7765d8c37.png)



![2b427885-5fd7-42b5-a8cb-1186baca4a54](./images/2b427885-5fd7-42b5-a8cb-1186baca4a54.png)



![69add7a2-2297-44be-a9af-3803f0ecf7c1](./images/69add7a2-2297-44be-a9af-3803f0ecf7c1.png)





## 健康值

replicate的传输速度时大于rpc的所以能用复制最好用复制

![1a424c8f-a0b5-4528-bd6a-22398188aa4e](./images/1a424c8f-a0b5-4528-bd6a-22398188aa4e.png)

![990d5a88-b8db-476a-acdd-13a3390e6146](./images/990d5a88-b8db-476a-acdd-13a3390e6146.png)





然后还需要创建一个生命值widget来显示

然后在HUD里获取一下类然后在初始化的时候初始化对象

HUD的begin play也叫这个

![7b00716e-1195-4fe3-aec8-c68803997b43](./images/7b00716e-1195-4fe3-aec8-c68803997b43.png)

![69cb1b93-7186-448e-be76-8b77a814af5a](./images/69cb1b93-7186-448e-be76-8b77a814af5a.png)



![0615afef-eb26-4aeb-abed-e8322a0a716d](./images/0615afef-eb26-4aeb-abed-e8322a0a716d.png) 



## 修改健康值

通过controller来访问其HUD再更新



![36a7f961-5a77-44dc-8dfa-705f5bb49b12](./images/36a7f961-5a77-44dc-8dfa-705f5bb49b12.png)

![1e08ddf9-ee1d-4bfa-8053-53cef5b5a540](./images/1e08ddf9-ee1d-4bfa-8053-53cef5b5a540.png)





## 实际上在被射中时修改健康值

这是他的实现方法。我主要是看一下应用伤害这个函数。然后具体的伤害我还要从别的地方算下来

![59c2ed5c-83c1-4c55-b784-64c064c9fdb3](./images/59c2ed5c-83c1-4c55-b784-64c064c9fdb3.png)





然后还需要创建一个接受伤害回调然后才能接收到伤害

就是一个固定的函数绑定给委托

![f94e0152-2196-40da-a240-5083c35d9565](./images/f94e0152-2196-40da-a240-5083c35d9565.png)



我感觉也得在回调里面算啊。因为还有防御力之类的

![69d29c6f-72f4-4fc4-8392-510d966ccf73](./images/69d29c6f-72f4-4fc4-8392-510d966ccf73.png)



然后再收到伤害那里我们修改当前生命值。可以检测生命值是否减少，当减少的时候就播放受击蒙太奇

然后这个播放蒙太奇的话就需要传入instigator来算播放哪个了



## GameMode

需要管理人物的死亡和重生

![1b13ec1b-4a0c-43c4-993e-84c426f846c9](./images/1b13ec1b-4a0c-43c4-993e-84c426f846c9.png)

注意基类是gamemode而不是gamemodebase



![45783e35-ed8e-49da-a35e-5fff98e52058](./images/45783e35-ed8e-49da-a35e-5fff98e52058.png)

在gamemode里省名一个功能函数为player淘汰，传入攻击者controller和受击者character和controller

然后也需要在character里做角色被淘汰是调用的函数

然后在受伤的时候判断最后血量有没有少于0.如果小于0了那么在gamemode里执行淘汰函数

![f6779ca9-748f-454c-9da2-98bdd9b64782](./images/f6779ca9-748f-454c-9da2-98bdd9b64782.png)





## 制作淘汰动画

就是把角色的平飞动画旋转了一下把他向上。跟飞升了似的

然后做成蒙太奇

然后同步的话。可以做一个bool表示是否被淘汰。然后复制这个。当这个改变时播放死亡蒙太奇。当然也可以做成rpc就是比较消耗资源就是了

但是复制就是有个问题。因为我还需要传递攻击者的controller。但是他们之间的传输不一定是按照我的期望来的。所以要么把需要一起传输的属性用struct封装一下。要么就用rpc

我甚至觉得可以专门作为一个姿势  或者直接把动画资产接到动画蓝图上.当然如果淘汰动画有多个那么还是蒙太奇更好

但是主要是想要屏蔽掉aimoffset这些的影响。所以其实可以拿以前存储的pose来做



![9262acfd-38dd-49db-8a9d-c3d8548b0cb4](./images/9262acfd-38dd-49db-8a9d-c3d8548b0cb4.png)



### 在播放动画的时候发现问题了。在服务器上的 其他客户端的 controller指针一直是空的

之前是因为更新hud不涉及服务器都是再本地更新的.怪不得教程里每次都要重新设置controller

原因是这么说的。在赋值charactor过去的时候即使已经执行了beginplay但是controller都可能还没有

```
在 Unreal Engine 的多玩家架构中，这是一个非常经典且容易踩坑的“初始化时序”问题。

为什么 BeginPlay 中 Controller 在服务器上是空的？
在服务器上，Actor 的生命周期和占有（Possession）过程是异步进行的：

Actor 产生：服务器调用 SpawnActor。
Actor 初始化：调用 BeginPlay。此时，这个 Character 还是一个“空壳”，GameMode 还没有把 Controller 塞给它。
Possession：稍后，GameMode 调用 Possess，此时服务器才会正式将 Controller 赋值给该 Pawn。
而在客户端（自主代理/Autonomous Proxy）上，当 Character 被同步过来时，往往伴随着它的 Controller 引用也已经被同步或在附近的时间点到达。加上客户端的 BeginPlay 触发时机通常比服务器逻辑稍晚，导致你产生“客户端能拿到，服务器拿不到”的错觉。

正确的解决方案
你不能依赖 BeginPlay 来获取 Controller。你需要使用专门处理“占有”逻辑的生命周期函数：

1. 服务器端：重写 PossessedBy
这是服务器上最安全、最准确的时机。当服务器成功将 Controller 绑定到这个 Pawn 时，系统会自动调用这个函数。

2. 客户端：重写 OnRep_Controller 或 Restart
由于 PossessedBy 只在服务器运行，客户端需要通过属性复制


的通知来获取。

修改后的代码示例 




//就在赋值的时候再更新一次
void ABlasterCharacter::PossessedBy(AController* NewController)
{
    Super::PossessedBy(NewController);
    BlasterController = Cast<ABlasterPlayerController>(Controller);
    UpdateHealth();
}
```







## 制作角色重生

这里就涉及到了重生时间和仅在服务器上运行

![119c5e1d-ea91-4f2e-a77d-24cb61fa0c40](./images/119c5e1d-ea91-4f2e-a77d-24cb61fa0c40.png)

![291c150b-a848-41ec-a4f7-3613ce46c25f](./images/291c150b-a848-41ec-a4f7-3613ce46c25f.png)



在gamemode里加上一个重生的实现，需要character和controller



![d68144c0-4dd3-4868-869a-29da296a4e0e](./images/d68144c0-4dd3-4868-869a-29da296a4e0e.png)



以及这里的reset其实就是将controller以及playerstate这些东西和character 分离。这就是为什么会存在playerstate这些东西



![6027edb0-dd01-4d81-94a2-6de2e4c0776b](./images/6027edb0-dd01-4d81-94a2-6de2e4c0776b.png)



![7af25087-e783-4586-a8b1-6d78afb09011](./images/7af25087-e783-4586-a8b1-6d78afb09011.png)



![0515c0b3-9f8c-438c-a05a-65ce209b71c4](./images/0515c0b3-9f8c-438c-a05a-65ce209b71c4.png)



以及还有一个设置。因为其实是从所有的playerstart点开始的。所以他可能会在生成时和别的player碰撞。得修改一下设置变成尝试修改，但是一定生成

![7c1d9145-6408-431c-a3c2-ec6ed1bc6fa3](./images/7c1d9145-6408-431c-a3c2-ec6ed1bc6fa3.png)

C++也可以

![9b757425-6db7-485d-8af8-6ec139d57488](./images/9b757425-6db7-485d-8af8-6ec139d57488.png)



**如果不小心删除了controller其实就是把客户端剔除了**

****



## 创建溶解材质

这个就没什么描述的必要了。手动超一下就好
[8. Dissolve Material_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1AN4y1f745?spm_id_from=333.788.videopod.episodes&vd_source=39ee10d0477672d37574ff253a917df3&p=98)

### 应用溶解材质

其实就是把刚才编辑的一系列节点复制到目前角色使用的材质上。然后把基础颜色接上



然后在角色死亡时再应用新材质。正常的时候还是应用正常材质



### 创建曲线

根据能够完全显示和完全消失的值来做一个曲线

基本是-0.5  0.5

![e52c4a5e-c44e-4d17-bf16-4e876f4cd883](./images/e52c4a5e-c44e-4d17-bf16-4e876f4cd883.png)



![1bbb7f78-2292-42ac-998d-a0f03b859578](./images/1bbb7f78-2292-42ac-998d-a0f03b859578.png)

然后鼠标中键可以添加key。2秒内从-0.5 到 0.5就好然后对应的消失去曲线就可以自己调一下

然后可以在C++中通过时间轴组件来实现这个曲线效果

记得构建timeline组件

![474d421f-f315-4336-a932-f78209b4d05f](./images/474d421f-f315-4336-a932-f78209b4d05f.png)



![759a366d-e029-429e-97a1-6986b2b6e223](./images/759a366d-e029-429e-97a1-6986b2b6e223.png)



![7a3c9db6-0686-40ee-826e-060475d1faa1](./images/7a3c9db6-0686-40ee-826e-060475d1faa1.png)



![8086b16b-8fb6-46f0-8c7c-379e565eeddc](./images/8086b16b-8fb6-46f0-8c7c-379e565eeddc.png)



## 当死亡时禁止移动、禁止碰撞、放下武器

![45f4ee1c-cb62-4863-9ea7-db1a94e59601](./images/45f4ee1c-cb62-4863-9ea7-db1a94e59601.png)



![feb5c6a1-589c-4a72-a2fe-ad88677df358](./images/feb5c6a1-589c-4a72-a2fe-ad88677df358.png)



### 放下武器。就需要在武器类里边实现一下

![9522ad5d-c6af-452f-9712-7212a5d455cc](./images/9522ad5d-c6af-452f-9712-7212a5d455cc.png)





![ae61ae1c-114f-4c88-a72d-6c3b907c079f](./images/ae61ae1c-114f-4c88-a72d-6c3b907c079f.png)



## 生成淘汰机器人

[Free Sound Effects Downloads | SFX (Sound FX) | Zapsplat](https://www.zapsplat.com/)

免费音源库

![3991ba9f-dc54-4706-ac62-f40ba10acf28](./images/3991ba9f-dc54-4706-ac62-f40ba10acf28.png)

![e54fb003-49ad-4718-b4d9-0ca4ab1c678e](./images/e54fb003-49ad-4718-b4d9-0ca4ab1c678e.png)

然后粒子系统产生之后还需要销毁。注意是所有客户端都需要销毁。同样的，我可以重写desctroy函数。当粒子系统被销毁后他会调用这个

![2fdbc710-ce93-46ef-ba74-bb7ab175e1ba](./images/2fdbc710-ce93-46ef-ba74-bb7ab175e1ba.png)



![774c6291-edd0-42e6-b50f-507a57ec2c41](./images/774c6291-edd0-42e6-b50f-507a57ec2c41.png)

然后还要修改一下特效的网格和耀斑生命周期。这个主要是让其播放完就消失，而不是等到重生的时候再消失





![852d91d6-a979-4db7-9258-4e7d6006b238](./images/852d91d6-a979-4db7-9258-4e7d6006b238.png)

我发现这个玩意好像在某些角度才能看到。但是我猜这个是粒子系统的问题。我只管生成就好



## on possess

所以有关controller的处理只在begin里处理是不够的。很多时候角色已经创建了。但是contoller还没有被赋予到角色上

![2e9070e1-8cfc-4c04-926a-76a9b81607e9](./images/2e9070e1-8cfc-4c04-926a-76a9b81607e9.png)





这个好像再两边都实现了。在controller有

![73ce56cd-5611-4ffe-8697-4fbfc3397757](./images/73ce56cd-5611-4ffe-8697-4fbfc3397757.png)

在character就是输入是controller



## platyerstate

用来持久保存玩家信息的。避免说character被销毁了之后就没有数据了

![a52dc7a5-0c02-4e87-b157-4a06e1ce4421](./images/a52dc7a5-0c02-4e87-b157-4a06e1ce4421.png)

这几个都是默认自带的。还做了复制

![ec4f735b-f06f-497f-896f-61c4e66e421d](./images/ec4f735b-f06f-497f-896f-61c4e66e421d.png)



但是playerstate没法直接访问controller还得从pawn里面间接获取

![d2b73852-d7fa-4c17-b5fc-b1210d5859bd](./images/d2b73852-d7fa-4c17-b5fc-b1210d5859bd.png)



这里存储controller和pawn的时候就要注意了。当重生时这两个指针指定是不能再用了。得需要在重生的时候更新，比如说onpossess



然后再HUD里加上一个text组件。然后更新就好



然后再gamemode里在淘汰的时候进行加分和统计

![c2f5ec36-45b0-4970-a574-bd6e4c72ec9f](./images/c2f5ec36-45b0-4970-a574-bd6e4c72ec9f.png)



然后记得创建新的playerstate蓝图赋值给gamemode     



同时。在角色出生和重生的时候和controller一样。playerstate也不是第一时间赋值上去的。我可能得看下这个赋值上去的时间和controller是否一致还是怎样。不然就只有看在tick里一直轮循到其设置成功不为null之后初始化一次。然后后续使用onRep更新



```
在服务器上，GameMode 控制着一切，过程是同步且有序的：

PostLogin: 创建 PlayerController 和 PlayerState。
RestartPlayer: GameMode 开始生成 Pawn。
Pawn Spawned: Character 被创建。
Possess: Controller 占有 Pawn。
关键钩子：AController::OnPossess(APawn* InPawn) 被调用。
关键钩子：APawn::PossessedBy(AController* NewController) 被调用。
此时状态：在 PossessedBy 执行时，服务端已确保 GetPlayerState() 是有效的。这是服务端初始化逻辑的最佳位置。 

`OnRep_PlayerState`

这是 Character 类中的一个虚函数，当 `PlayerState` 变量通过网络成功复制到该客户端的 Character 时，引擎会自动调用它。
```



```
总结
Controller 关联：服务端用 PossessedBy，客户端用 OnRep_Controller。
PlayerState 关联：服务端用 PossessedBy（此时 PS 已在 Controller 中），客户端用 OnRep_PlayerState。
避坑指南：绝对不要在客户端的 BeginPlay 中访问 PlayerState 或 Controller 进行初始化，因为网络同步的延迟会导致指针为空。
```



```
服务端：PossessedBy 调用时，Controller 和 PlayerState 已赋值。
客户端：PossessedBy 不会执行，需在 OnRep_PlayerState 或 OnRep_Controller 中处理。
```



![53796bf3-afe0-4af1-b97c-ca0636348445](./images/53796bf3-afe0-4af1-b97c-ca0636348445.png)



在处理HUD的绑定和初始化时

```
在客户端，HUD 的创建和绑定是一个异步过程。并不是 PlayerController 一出现，HUD 就立刻可用。

以下是客户端访问 HUD 的三个关键时机，按推荐程度排序：

1. 最推荐的时机：ClientRestart (PlayerController)
这是官方处理“角色占有并开始游戏”的客户端钩子。当服务器完成 Possess 后，会向客户端发送一个通知，触发此函数。此时 GetHUD() 通常已经有效。

优点：逻辑清晰，专门处理角色重生和初始占有。
注意：如果是极高延迟或刚进入关卡，仍需做一次空检查。 


 服务器上的玩家（Listen Server）会执行吗？
如果是监听服务器（既是服务器又是玩家）：因为他本身就是客户端，所以逻辑会直接在本地运行。
如果是专用服务器（Dedicated Server）：它也会执行该函数，但由于没有本地渲染和 HUD，函数内部涉及 UI 的逻辑会因为 GetHUD() 为空而安全跳过。
```





## 失败

就和score一样。不过这个是死亡计数。以及这个并没有默认复制。需要手动做一下复制





# 时间线总结 很重要

```
在虚幻引擎的底层设计中，ClientRestart 是一个标记为
 Client 的 RPC（远程过程调用）。这意味着：

针对性执行：服务器调用 ClientRestart 时，网络系统会查找该 PlayerController 关联的 Owning Connection（拥有权连接）。指令只会发送到控制该 Controller 的那个特定客户端。
本地性：只有在该客户端本地，该函数才会被触发执行。
客户端 A 的机器上只会运行 客户端 A 的 ClientRestart。
客户端 B 不会运行 客户端 A 的 ClientRestart。
监听服务器特例：在监听服务器（主机玩家）上，主机既是服务器也是客户端。由于他是“本地控制”的，他也会触发这个函数。
```

```
1. ClientRestart 可能被多次触发
在多人游戏中，ClientRestart 并不保证只执行一次。当服务器检测到网络抖动、角色重生、或者在监听服务器（Listen Server）环境下手动重连时，服务器可能会多次下发 ClientRestart 指令。

如果你的 HUD->Initialize() 内部没有检查 Widget 是否已经存在，而是直接执行 CreateWidget 和 AddToViewport，那么每次调用都会在屏幕上叠一层新的 UI。
```

```
那么调用的顺序基本上就是。服务器创建character 然后在绑定好controller和playerstate之后调用OnPossessBy 更新指针。然后由于是可复制的。所以会在客户端调用onRep 然后客户端的controller接管游戏后调用ClientRestart 此时HUD也初始化好了
你的总结非常精准，这正是虚幻引擎处理多人游戏角色生成与初始化的标准流水线。

为了让你在调试和编写代码时有绝对的把握，我将这个过程整理成一个确定的时间轴，特别标注了服务器与客户端的交互节点：

角色重生与初始化生命周期 (Lifecycle Roadmap)
第一阶段：服务器权威动作 (Server Side)
SpawnActor: GameMode 生成新的 Character 实例。
Possess: PlayerController 占用该 Character。
PossessedBy (Server):
在此执行：服务器端的数据初始化（如设置血量上限、从持久的 PlayerState 读取装备）。
你的代码：InitializeOnPossessedController() 会在这里成功运行，但必须跳过 HUD 逻辑，因为服务器没有 UI。
ClientRestart (Server 调用)：服务器向客户端发送“请在本地开始控制”的指令。
第二阶段：网络复制 (Replication Gap)
Character 的存在、PlayerState 指针、Controller 指针以及你在服务器修改的属性（如血量）开始向各个客户端同步。
注意：这些数据包到达客户端的顺序是不确定的。
第三阶段：客户端响应 (Client Side)
OnRep_PlayerState / OnRep_Controller:
客户端检测到指针更新。
在此执行：这是客户端最早能感知到“我是谁”和“我的数据在哪里”的时刻。
安全做法：在这里尝试进行 UI 数据绑定，但要判空。
ClientRestart (Client 执行):
核心节点：这是引擎保证客户端本地 Controller 已经完全接管 Pawn 的时刻。
你的代码：这是初始化 HUD 的最佳位置。此时 GetHUD() 和 GetPawn() 都是可靠的。
HUD Initialization: HUD Widget 被创建并添加到视口，从此时起，玩家可以看到更新后的血条和 UI。
关键结论与避坑点
关于消除 (Elimination)：当玩家被 消除 (Elimination) 时，旧的 Character 销毁，Controller 变回 nullptr。上述流程在玩家重生时会完整地再次触发一次。这就是为什么把 HUD 初始化放在 ClientRestart 而不是 BeginPlay 的原因——BeginPlay 只走一次，而 ClientRestart 每次重生都会走。
指针安全：在客户端的任何逻辑里，始终坚持 if (BlasterController) 和 if (PlayerState) 的检查。因为在高延迟下，ClientRestart 触发时 PlayerState 可能还在同步的路上。
解耦建议：
PossessedBy：处理“数值”（服务器算好）。
ClientRestart：处理“视觉与输入”（客户端显示）。
你现在的理解已经完全符合虚幻引擎的底层逻辑。按照这个顺序重构代码，之前遇到的 HUD 为空以及内存读取错误（Access Violation）都会被消除 (Elimination) 掉。
```



# 弹药

## 显示剩余弹药

就是在weapon上面可以带弹药属性。然后开枪的时候减少并更新到UI。以及在拾取和失去owner的时候都需要更新UI

当然是否被持有就可以根据这个owner来判断

![dedfcaae-d5fb-47b6-9c90-cc680cc3149b](./images/dedfcaae-d5fb-47b6-9c90-cc680cc3149b.png)



## 当手上有武器还再次捡起武器时应该先调用drop再调用装备



## 然后想再做一个丢弃功能

直接按键绑定就好了



## Can Fire

当子弹耗尽时不能开枪



## 然后还做了一个dry fire音效



## 携带的弹药

首先是HUD肯定要更新

我是角色没必要owner only 我希望所有的客户端都应该播放对应的换单动画

![896e0de9-bb15-48db-8961-f8117d67b3e0](./images/896e0de9-bb15-48db-8961-f8117d67b3e0.png)



以及玩家应该是对每一种弹药都有一个默认的携带弹药数。这里就需要做一个结构体还是啥的。直接拿了个tmap 也可行

注意tmap是不可复制的。因为其使用的hash算法，在不同的客户端时不一定的处相同的索引的。但是我们可以在服务器使用它。并且取出其目前正在使用的值进行更新和复制。

我更倾向于把这个做成蓝图可编辑的

然后可能武器里也需要带上这个武器类型。这样才能在代码里区分其类型

![03cd7a66-84d1-45a7-9940-1a2ed95c8733](./images/03cd7a66-84d1-45a7-9940-1a2ed95c8733.png)









## 重新装填

需要动画蒙太奇，输入映射。

我觉得这个蒙太奇可能得加到武器里。包含了角色的换单动作和武器的换单动作

或者在角色里添加多个蒙太奇。然后根据武器的enum来选择播放哪一个。这个是比较好的设计。完全隔离了



好像说是手部ik会影响换弹蒙太奇。所以要做一下战斗状态的state。当在换单的时候关掉ik。当然状态也需要同步，因为需要在客户端上更新动画蓝图



然后在装弹完成时应该可以发送一个通知。然后调用我们提供的蓝图可调用函数来把状态设为普通



## 然后装填时不能开火

在firecallback里判断一下状态就好

## 子弹的变化应该在装填完成之后

就在装填完成回调里做就好



## 添加武器拾取音效/丢弃音效

根据每个武器不同，可以有不同的武装音效



## 自动装弹功能

就是在打空和捡到空的时候先判断自己有没有弹药可以填装。如果有就自动装填



# 匹配状态

match 在这里的含义指的是比赛

## match CountDown

可以通过这个函数获取游戏时间

![3046958b-12cc-4eaa-a63e-799558e8511b](./images/3046958b-12cc-4eaa-a63e-799558e8511b.png)



但是对于每个client来说，进入的时间是不同的，所以其getWorld->GetTimeseconds也是不同的

![3238da43-748a-441f-9dbf-2a95f57a99d8](./images/3238da43-748a-441f-9dbf-2a95f57a99d8.png)

### 同步时间

![3a2266c7-7626-4489-b24a-b4686be0ec18](./images/3a2266c7-7626-4489-b24a-b4686be0ec18.png)

![8cc3b196-6b97-4f30-9d3d-516ef10338e6](./images/8cc3b196-6b97-4f30-9d3d-516ef10338e6.png)





![8ab7285a-0418-434a-9332-1a9f04c380ff](./images/8ab7285a-0418-434a-9332-1a9f04c380ff.png)



![e2bc7edb-86c4-42f3-b0d1-23183e84f80f](./images/e2bc7edb-86c4-42f3-b0d1-23183e84f80f.png)





![d6ca0b7a-c2fe-4e93-9b77-c5f235c13162](./images/d6ca0b7a-c2fe-4e93-9b77-c5f235c13162.png)

![6c19b10a-1017-4101-91f6-12a47b151153](./images/6c19b10a-1017-4101-91f6-12a47b151153.png)

![c1435db2-459f-4a87-9043-1389859a1526](./images/c1435db2-459f-4a87-9043-1389859a1526.png)

这个是最早可以获取controller的地方。虽然我觉得在possees那里做也可以

![758a24aa-ee1a-4d13-9c16-6596560a211b](./images/758a24aa-ee1a-4d13-9c16-6596560a211b.png)



然后定时更新一下这个deltatime。我觉得可以在localcontroled做一个定时器来解决。但是他是在tick里做的

![2ae9b7e0-0219-41cb-9de9-228ea47c8e4f](./images/2ae9b7e0-0219-41cb-9de9-228ea47c8e4f.png)





## Gamemode与Gamemodebase

![90cd61e8-9c77-4b4b-a823-9ad31cfeef36](./images/90cd61e8-9c77-4b4b-a823-9ad31cfeef36.png)



![8e28e82e-4fa8-4a0f-a45f-71f3a4066b93](./images/8e28e82e-4fa8-4a0f-a45f-71f3a4066b93.png)



![fbcd0dd8-7f57-4216-a1e7-7780ebd6978d](./images/fbcd0dd8-7f57-4216-a1e7-7780ebd6978d.png)





![107b62a5-1cb9-4681-8bd5-052384f14959](./images/107b62a5-1cb9-4681-8bd5-052384f14959.png)

然后这些对应的函数也是virtual 的，可以重写

![aa0b4f6c-42f6-4b54-8cdc-dc2c569b8be4](./images/aa0b4f6c-42f6-4b54-8cdc-dc2c569b8be4.png)



### 开始编辑

首先是需要在构造函数里，把延迟开始游戏设为true这样我们就可以手动调用StartMatch()来开始游戏

![1a24bb29-5a4a-4e5c-ac82-ba52c3d3009a](./images/1a24bb29-5a4a-4e5c-ac82-ba52c3d3009a.png)

在wait to start阶段不会生成指定的 pawn只会生成默认pawn。然后可以到处飞.controller是生成的了。但是pawn没有



#### 然后设置tick

定义一个热身时间，然后在tick里更新这个时间。到达时间之后开启游戏,

getTimeSecond返回的是整个游戏开始加载的时间。所以这里需要扣掉进入wait 的时间

然后开始游戏进入inprogess后。才会生成pawn和绑定controller

![4f1a1500-f650-4d62-ad93-0f3ff91b5626](./images/4f1a1500-f650-4d62-ad93-0f3ff91b5626.png)

#### 重写OnMatchStateSet

在这里面基类根据状态来调用其自己的状态更新函数。可重写

如果我们自己加了状态，那么也需要重写OnMatchStateSet来处理对应的状态切换



#### 在controller里做一个Fname

这样可以知道gamemode到哪一个状态了，然后也好更新UI

并且做成可复制的

然后客户端好更新UI



![784447da-f6eb-4c54-9d2f-5ac0412dd6a2](./images/784447da-f6eb-4c54-9d2f-5ac0412dd6a2.png)



需要注意的是。overlay这个组件不一定在到waittostart的时候就初始化完成了。可能还得等等



#### 制作一个新的widget

在不同的时期应该有不同的widget。所以直接做一个新的来显示就好

![3d478985-2aa1-4f2c-81f3-415662b596cf](./images/3d478985-2aa1-4f2c-81f3-415662b596cf.png)



#### 更新热身时间

可以在之前更新serverdelta的那里根据matchstate来确定走哪条路

并且我本来也角色游戏时间应该放到gamdemode里。这里确实放进去了

这样可以获得Gamemode

然后在当客户端加入游戏的时候需要获取到现在的游戏模式，以及各个阶段的开始时间

![1d351f5a-e36a-4701-94e6-8a56d6d9157c](./images/1d351f5a-e36a-4701-94e6-8a56d6d9157c.png)

对于大量的数据可以直接通过一套server/client Rpc发送给客户端



## 添加自定义state coolDownState可以做下赛后总结

在头文件中这样定义。代表其使用的我们的项目的API。不太清楚有什么用说是让其能够从DLL中读读取定义

![3e3439fd-706f-4783-944f-ca7293c6f7a8](./images/3e3439fd-706f-4783-944f-ca7293c6f7a8.png)

![f21fc3b3-10e5-42a2-913a-472d82263353](./images/f21fc3b3-10e5-42a2-913a-472d82263353.png)



然后在OnMatchStateSet里边用函数修改就好

然后在tick里边计算游戏时间是否结束。如果结束则直接切换模式到coolDown模式

![a4eabbd5-e224-4732-bda7-a3b850429f02](./images/a4eabbd5-e224-4732-bda7-a3b850429f02.png)

![178dda9f-d852-49fd-a6d5-70eaf9c35393](./images/178dda9f-d852-49fd-a6d5-70eaf9c35393.png)



然后显示文本就是显示的数据统计

我看他的意思好像是要从gamestate里边获取



### 在cool中禁止部分的输入

只希望可能够四处张望即lookup



他直接搞了个可复制变量然后在每一个输入里边判断了。

![3a3c6a2d0ff440738c63e2f5410c5d6f](/E:\UE5\NOTE\MultiPlayer/images/3a3c6a2d-0ff4-4073-8c63-e2f5410c5d6f.png)

```
但是我看这样子设置，也还是可以转动controller
    //禁止移动
        GetCharacterMovement()->DisableMovement();
        //禁止旋转
        GetCharacterMovement()->StopMovementImmediately();
        //禁用controller输入防止开火啥的
        if (BlasterController)
        {
            DisableInput(BlasterController);
        }



```

### 更新cooldown阶段的文本显示

记得做了gameState之后要把gamdemode的gamestate换掉

在游戏的过程中希望时时更新得分排名

game state在服务器和所有的客户端都有，所以可以给他添加可复制变量

但是注意。因为没有哪个客户端(除了在服务器上的) 拥有gamestate。所以不能向其发送rpc。所以只能通过controller之类的，间接获取一下

![698270ca-4f2e-4b68-bb94-736992aa1958](./images/698270ca-4f2e-4b68-bb94-736992aa1958.png)

在gamemode里这样可以获取到gamestate

![b8e38820-684c-450e-840f-b6d7f9f5ab06](./images/b8e38820-684c-450e-840f-b6d7f9f5ab06.png)

在controller里可以

![eca86538-7830-47ac-8318-9b0d31d1aafc](./images/eca86538-7830-47ac-8318-9b0d31d1aafc.png)



## 游戏结束后可以

游戏就会在当前关卡完全重载

![4a75102a-d6b9-4cd5-9584-c07936874b01](./images/4a75102a-d6b9-4cd5-9584-c07936874b01.png)



# 十种武器

```
当引擎创建一个 Actor（或 GameMode）时，执行顺序如下：

执行 C++ 构造函数：此时 IsDelayStart 是 C++ 中定义的默认值 true。你的赋值语句 bDelayedStart = IsDelayStart; 在这里执行，因此 bDelayedStart 被设为 true。
反序列化蓝图数据：构造函数执行完毕后，引擎才会将你在蓝图编辑器中修改的值（例如 false）覆盖到变量 IsDelayStart 上。
结果：此时 IsDelayStart 确实变成了 false，但 C++ 构造函数不会再次运行，所以 bDelayedStart 依然保持着构造函数运行时的旧值 true。
所以在构造函数里使用蓝图的值是没有用的
```

以及在初始化函数里，

gamemode已经暴露出来了是否延迟开始，所以不需要热身的时候记得设置

![36543630-b5c3-42dc-a7b3-266d398a5156](./images/36543630-b5c3-42dc-a7b3-266d398a5156.png)

## 火箭筒

### 设置造成伤害的方式

直接将其从C++中继承projectile

然后重写onhit，之前我们是直接使用takedamage造成的伤害，但是现在由于这玩意会爆炸。想做一个范围伤害。基本上还是一样的。因为造成伤害需要传入controller所以直接传入 instigator。然后范围伤害会对内圈范围造成全额伤害，对外圈到有效范围造成减少的伤害



![61ecd0e2-04dd-4828-ba75-4e8a34f91be2](./images/61ecd0e2-04dd-4828-ba75-4e8a34f91be2.png)



然后特效参数是这些。但是trace要自己做烟雾特效。先不填

![d4a2b68c-38c6-4e24-988c-8437f736d2e8](./images/d4a2b68c-38c6-4e24-988c-8437f736d2e8.png)



然后可以加一个mesh组件

![f95bce2f-eec6-4a6e-9e32-be8693034fbe](./images/f95bce2f-eec6-4a6e-9e32-be8693034fbe.png)

记得把属性设置完全

![e04d3ef8-339a-407c-9265-c96748df4482](./images/e04d3ef8-339a-407c-9265-c96748df4482.png)

然后可以适当的调一下重力影响s





### 发射器设置

直接继承制projectileWeapon就可以，做出来蓝图。C++里没有啥要改的

![c32f4576-b61f-4552-ba6e-3b892d10a53a](./images/c32f4576-b61f-4552-ba6e-3b892d10a53a.png)



声音资产是这个

![fe5c4b2c-dd63-43ab-9ebb-247222af9fa8](./images/fe5c4b2c-dd63-43ab-9ebb-247222af9fa8.png) 



然后需要增加武器类型，来加弹药啥的

还需要socket来保证手部在正确的地方

### 制作尾迹

他从头开始做的niagaraga材质。跟着做就好

[2. Rocket Trails_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1AN4y1f745?spm_id_from=333.788.videopod.episodes&vd_source=39ee10d0477672d37574ff253a917df3&p=130)



### 实际使用粒子系统

需要添加build.cs

![7c47fcbc-0bb3-46b9-a115-530dce3db2a7](./images/7c47fcbc-0bb3-46b9-a115-530dce3db2a7.png)

![fff5e8b8-6e42-4bff-af9d-d6b6cfbd741e](./images/fff5e8b8-6e42-4bff-af9d-d6b6cfbd741e.png)

然后再beginplay里播放

最后一个参数是是否自动销毁，设置成了false.我们想要手动控制其

![8a44e19b-e2af-4169-ac7e-ce2eaf22a35d](./images/8a44e19b-e2af-4169-ac7e-ce2eaf22a35d.png)



因为不想要其一被碰撞就销毁，导致粒子系统没有了。并且由于父类中是一碰就销毁。所以直接不调用super了。直接自己设置定时器。

然后播放特效音效。然后再时间结束后销毁粒子系统

然后自己重写destroy并且记得去掉销毁时播放音效。因为我们要再接触的时候手动播放

![8f2d0e70-bf0a-48ee-bda4-bb394db5344a](./images/8f2d0e70-bf0a-48ee-bda4-bb394db5344a.png)



但是由于不在destroy调用播放音效了。所以得再绑定的时候给所有的客户都绑定上碰撞事件，但是在计算伤害的时候，只有服务器计算伤害

![d4e58875-1c86-40f7-80e2-d412551b676b](./images/d4e58875-1c86-40f7-80e2-d412551b676b.png)

粒子系统在最开始附加的时候会产生一个组件。需要把这个组件给存下来

![8c5608c5-0bc3-48b6-8f08-fd766b803df4](./images/8c5608c5-0bc3-48b6-8f08-fd766b803df4.png)



还需要播放一个loop的飞行声音

需要设置其在听不到的地方飞进来，到了距离后也能听到。然后需要设置其在碰撞到时声音停止

![80e51dc4-c647-44f9-8dea-2157e8155d4d](./images/80e51dc4-c647-44f9-8dea-2157e8155d4d.png)

![e69c07d1-bbe8-49aa-a31e-335665d4798a](./images/e69c07d1-bbe8-49aa-a31e-335665d4798a.png)

![fccc54b1-0cb0-4f06-a896-2727df5b194e](./images/fccc54b1-0cb0-4f06-a896-2727df5b194e.png)

### 修改movement组件

本来projectile运动组件的默认设置是如果撞到了什么东西那么会停下来

所以其实只需要在onhit里面检查一下是否是自己，然后不操作。让其继续飞行就好



如果跑的比较快，火箭筒会装上自己爆炸。所以可以检查一下。当然我这里时应该检查instigator的

![ac48927b-68f3-4a13-af74-7f598571cc49](./images/ac48927b-68f3-4a13-af74-7f598571cc49.png)

但是现在会变成击中后虽然不爆炸，但是子弹会留在原地

![62b0549f-f692-46aa-98cd-2eeec8076438](./images/62b0549f-f692-46aa-98cd-2eeec8076438.png)

为了解决这个问题。我们需要重写

![cffd3143-6f64-4dd8-b58b-2ad43278d176](./images/cffd3143-6f64-4dd8-b58b-2ad43278d176.png)

![7233f692-dcce-46a8-b458-96eae15d3036](./images/7233f692-dcce-46a8-b458-96eae15d3036.png)

![79332c5e-c83f-4f5a-a6bf-27b3192d0a8d](./images/79332c5e-c83f-4f5a-a6bf-27b3192d0a8d.png)

### 添加换弹蒙太奇

## HitScanWeapon

即没有弹药，而是即时命中的武器

### 创建类，从baseWeapon里面出来

基本上不用写什么。之前传入的target是从摄像机射出去命中的target，在这里就要从枪口处进行追踪。

![b8714184-633d-4270-93f5-81f83c107d10](./images/b8714184-633d-4270-93f5-81f83c107d10.png)

![248f9c84-2ce8-44a3-b1fe-4683bb748d3d](./images/248f9c84-2ce8-44a3-b1fe-4683bb748d3d.png)

![cdf42a21-e529-4ca1-8163-d7a172ed0813](./images/cdf42a21-e529-4ca1-8163-d7a172ed0813.png)

![92f29782-9640-47f3-82f0-b748bf45009d](./images/92f29782-9640-47f3-82f0-b748bf45009d.png)



### 生成光线弹道

也是拿了一个现成的粒子特效。然后其中有一个参数是目标点

![d1eec585-a8a2-4a34-874a-f7acf9b463ef](./images/d1eec585-a8a2-4a34-874a-f7acf9b463ef.png)

注意这个轨迹不论是否击中都需要生成的

![ed6fe9cf-ddb9-450d-81ed-be3c126e1690](./images/ed6fe9cf-ddb9-450d-81ed-be3c126e1690.png)

## 冲锋枪

还是一样的，使用扫描武器模板就好

然后导入了一个4.x的素材。主要是想做其枪上布袋的抖动。其实就是挂件系统

然后由于其没有开火动画，所以需要自己播放一下开火特效和音效   

### 物理学

前提是，对应的网格需要有骨骼控制

然后需要对所有的骨骼创建网格资产

然后删除无用的骨骼的碰撞体

![4066217a-3897-45af-9288-328b11b61161](./images/4066217a-3897-45af-9288-328b11b61161.png)

然后自己创建一些简单的几何体覆盖其主体部分，主要是保持其被丢掉后的物理模拟正常

然后选中希望模拟物理的一系列物理资产改成模拟，以及启用质量，线性阻尼，角速度阻尼

![602d6994-8a02-495f-bfd2-e03bd6f7d3d2](./images/602d6994-8a02-495f-bfd2-e03bd6f7d3d2.png)

然后需要设置物理开启,然后避免被碰撞，以及启用重力

然后记得onrep里也要设置，客户端才能看到

![1e9fced7-5f00-4333-b80d-cec4c4a4dbf9](./images/1e9fced7-5f00-4333-b80d-cec4c4a4dbf9.png)



以及在丢弃的时候记得把碰撞设置改回去

![e3602510-88ef-4c0c-b362-f40e19991106](./images/e3602510-88ef-4c0c-b362-f40e19991106.png)

## 霰弹枪

主要目的是能够命中多个目标多次

原理是，在瞄准前方的一定距离生成了一个球体。然后随即在其中选定一部分点作为生成的目标点。

其实就是生成随机的单位向量，然后给单位向量大小乘以0 - 球体半径的大小。再然后给球心坐标加上这些向量，就可以得到在球体上的随机坐标点。然后修改球体的生成远近和球体的半径就可以修改散射量



![c82e8586-8f3f-4af3-96c3-3cbf775e09b1](./images/c82e8586-8f3f-4af3-96c3-3cbf775e09b1.png)



然后伤害结算的话，可能在扫描结束之后一起伤害结算要效率高一点.但是这样的话就只能判定一次伤害了。我还是单独计算吧。或者做成可选项

这样可以为单纯的击中音效添加一点动态变化

![764e6928-bb1d-4123-985e-0088a89fd751](./images/764e6928-bb1d-4123-985e-0088a89fd751.png)



## 武器散射

可以模仿霰弹枪的方式。给每个武器都加一个默认的圆球距离和半径。然后跟随fire时传入的偏移量大小来扩大和缩小这个基础偏移



## 狙击枪

没啥好说的。普通扫描武器，但是做了一下开镜移动速度和开镜倍率成正比

### 狙击镜效果

做了一个widget然后里边是两张图片

![ca01d8ec-6209-4f74-9af2-16201ea3eb64](./images/ca01d8ec-6209-4f74-9af2-16201ea3eb64.png)

然后之类可以对ui做动画，背景做一个透明度改变，准星做一个放大效果

![3648c55c-f1e4-4ed9-bb0d-afb871232629](./images/3648c55c-f1e4-4ed9-bb0d-afb871232629.png)

记得勾选为变量

![14ea9e1e-81b2-4f1e-aced-57cf2517c6cb](./images/14ea9e1e-81b2-4f1e-aced-57cf2517c6cb.png)



在蓝图里可以正着播放和反着播放这个动画

![0d096564-6213-4823-bb14-3359ddb19805](./images/0d096564-6213-4823-bb14-3359ddb19805.png)

![ab7f962b-829e-45fa-b7e4-01b082f76f0f](./images/ab7f962b-829e-45fa-b7e4-01b082f76f0f.png)



然后还可以播放放大和缩小音效

![a6b03149-c049-45e8-ad4e-47110fc561e7](./images/a6b03149-c049-45e8-ad4e-47110fc561e7.png)



然后记得在死亡的时候把这个玩意藏起来



### 个人理解。我觉得应该把widget和武器绑定而不是和character绑定。这部分需要在C++中实现。不然每次都要搞一堆蓝图

但是遇到了无法反向播放动画问题。他是直接回到了关瞄准ui

```
我该如何在C++中创建一个UUserWdiget并且播放其动画
在 Unreal Engine 5 中通过 C++ 创建 UUserWidget 并播放动画，最核心的技巧是使用 BindWidgetAnim 元数据。这允许 C++ 代码直接访问在 UMG 编辑器中定义的动画序列。

以下是实现这一功能的专业流程：

1. 配置项目依赖 (.Build.cs)
确保你的模块包含 UMG 相关依赖。打开你的项目 Build.cs 文件，在 PublicDependencyModuleNames 中添加：

C#
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "UMG", "Slate", "SlateCore" });
2. 定义 C++ Widget 类
你需要创建一个继承自 UUserWidget 的 C++ 类。通过 meta = (BindWidgetAnim)，引擎会自动将同名的 UMG 动画链接到该指针。

注意： 必须使用 Transient 关键字，因为动画是由 UMG 动态注入的。

C++
// MyUserWidget.h
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "MyUserWidget.generated.h"

UCLASS()
class MYPROJECT_API UMyUserWidget : public UUserWidget
{
    GENERATED_BODY()

public:
    // C++ 变量名必须与 UMG 中的动画名称完全一致
    UPROPERTY(BlueprintReadOnly, meta = (BindWidgetAnim), Transient)
    class UWidgetAnimation* FadeInAnim;

    // 播放动画的封装函数
    UFUNCTION(BlueprintCallable, Category = "UI")
    void PlayFadeInAnimation();
};
3. 实现动画播放逻辑
在 .cpp 文件中调用 PlayAnimation 函数：

C++
// MyUserWidget.cpp
#include "MyUserWidget.h"
#include "Animation/WidgetAnimation.h"

void UMyUserWidget::PlayFadeInAnimation()
{
    if (FadeInAnim)
    {
        // 参数依次为：动画、开始时间、循环次数(0为无限循环)、播放模式、播放速度
        PlayAnimation(FadeInAnim, 0.0f, 1, EUMGSequencePlayMode::Forward, 1.0f);
    }
}
4. 创建并显示 Widget
你通常会在 PlayerController 或 Character 中实例化该 Widget：

C++
// 在 Actor 类中
void AMyPlayerController::CreateMyUI(TSubclassOf<UMyUserWidget> WidgetClass)
{
    if (WidgetClass)
    {
        // 创建 Widget 实例
        UMyUserWidget* NewWidget = CreateWidget<UMyUserWidget>(this, WidgetClass);

        if (NewWidget)
        {
            // 添加到视口
            NewWidget->AddToViewport();

            // 播放动画
            NewWidget->PlayFadeInAnimation();
        }
    }
}
5. 在 UMG 编辑器中配置（关键步骤）
创建一个新的 Widget Blueprint。
进入 Class Settings，将 Parent Class 设置为你创建的 UMyUserWidget。
在左下角的 Animations 面板中创建一个动画，并重命名为 FadeInAnim。
重要： 如果名称不匹配，编译时会报错提示无法找到绑定。
性能与最佳实践
消除（Eliminate）Tick 依赖： 尽量使用动画系统的 OnAnimationFinished 委托来处理后续逻辑，而不是在 NativeTick 中检查动画状态。
内存管理： 使用 Transient 标记 UI 动画指针，防止将其意外序列化到资源文件中。
空指针检查： 始终在调用 PlayAnimation 前检查动画指针是否有效，以避免程序崩溃。


常用播放参数 (EUMGSequencePlayMode)
Forward: 正常播放。
Reverse: 倒序播放。
PingPong: 播放到底后自动反向播放。
```





```
void ABaseWeapon::PlayAimingAnimation(bool bIsAiming)
{
    if (! AimingWidgetClass)return;
    //CreateWidget()
    if (!AimingWidget)
    {
        AimingWidget = Cast<UAimScopeOverLayBase>(CreateWidget(GetWorld(),AimingWidgetClass));
    }
    if (!AimingWidget) return;

    if (bIsAiming)
    {
        // 添加到视口
        if (!AimingWidget->IsInViewport())
        {
            AimingWidget->AddToViewport();
        }

        // 播放动画
        // 参数依次为：动画、开始时间、循环次数(0为无限循环)、播放模式、播放速度
        AimingWidget->PlayAnimation(AimingWidget->Zoom, 0.0f, 1, EUMGSequencePlayMode::Forward, 1.0f);

        if (ZoomInSound)
        {
            UGameplayStatics::PlaySound2D(this,ZoomInSound);
        }
    }else
    {
        float EndTime = AimingWidget->Zoom->GetEndTime(); 
        AimingWidget->PlayAnimation(AimingWidget->Zoom, EndTime, 1, EUMGSequencePlayMode::Reverse, 1.0f);
        if (ZoomOutSound)
        {
            UGameplayStatics::PlaySound2D(this,ZoomOutSound);
        }
    }
}

```

## 榴弹发射器

发射器就和简单的射弹武器一致



这里需要注意。不能够使用自定义的movement，我们重写那个是希望哪些不会反弹的子弹能直接穿过自身还继续飞行。直到触发Onhit中的有效逻辑

但是这个他需要反弹，所以要用原本的组件。以及他反弹哪些是依赖于boxcollision对哪些block





但是子弹就需要一点特别了

首先其不是在碰到什么东西后才开启的计时器，而是一发射就开启计时器。然后其可以在场景中反弹。其实感觉可以给手榴弹通用了

![743afb44-cee9-45b7-afe1-1cacce496dd8](./images/743afb44-cee9-45b7-afe1-1cacce496dd8.png)

然后其还有在弹跳时回调的函数

![25579745-f3b3-4f12-8923-a0c3e6fd38b2](./images/25579745-f3b3-4f12-8923-a0c3e6fd38b2.png)

然后在弹跳的时候可以播放弹跳声音

![154d6977-fe36-4f64-90b2-b0fd7f4fefdd](./images/154d6977-fe36-4f64-90b2-b0fd7f4fefdd.png)

然后轨迹的niagra系统的话，直接把火焰的部分取消勾选就好





## 装弹动画

之前我们都一直播放的步枪的reload动画。现在给其他武器都做一下

记得去blender加一下根移移动动画

包含了这些动画

然后又很多的重装动画，可以自行看下。其他的好像都有啊。在枪械包里，就差狙击枪和火箭筒的

![97071d4e-da36-4c35-9b3d-b7043b14dd36](./images/97071d4e-da36-4c35-9b3d-b7043b14dd36.png)

然后装火箭弹的是从git上下载的。导入的时候记得改下速度

![db74cf86-2c8c-47ef-a2a7-0b29e0247beb](./images/db74cf86-2c8c-47ef-a2a7-0b29e0247beb.png)



## 霰弹枪的装弹

大部分游戏中霰弹枪都应该可以一颗颗装弹然后一颗颗的变多。并且用开火来打断剩下的装弹

简单来说，霰弹枪有其自己的装弹蒙太奇，并且我们可以在其中通过添加section的方式跳到end，然后以动画通知的方式一颗颗的添加弹药

然后当有子弹时可以开火发射

![9927aac3-4270-4529-bee0-7824ab023def](./images/9927aac3-4270-4529-bee0-7824ab023def.png)



然后这种单发装填的功能可以写道combatComponent里

遇到了很神秘的事情时服务器连续触发了两次notify

这个是Ai的解释 好像说是这种动画触发式的应该在客户端做触发判断后，发送rpc给服务器执行

```
客户端和服务器不是同一台电脑。实际上服务器不应该只在乎服务器上的客户端映射其蒙太奇播放到哪里了是否触发了notify吗
你的理解从逻辑上是非常合理的：服务器确实应该只关心它自己维护的那个“权威版本”的动画状态。但在 Unreal Engine 的 Character Movement Component (CMC) 架构中，为了处理预测（Prediction）和纠偏（Correction），情况变得复杂了。

服务器之所以会触发两次，是因为它在两个不同的逻辑路径上都在评估同一个角色的动画。

1. 路径一：常规动画更新 (The Standard Update)
服务器作为一个正常的程序，会按照它的帧率（比如 60FPS）对所有 Actor 进行 Tick。在这个路径下，服务器的 AnimInstance 会根据正常的 DeltaTime 向前推移，并触发 Notify。这是你预期的那次触发。

2. 路径二：客户端移动模拟 (Client-Driven Simulation)
这是导致“第二次触发”的元凶。当客户端玩家在自己电脑上移动时，它会发送 ServerMove RPC 给服务器。

服务器的行为：收到 ServerMove 后，服务器为了校验这个移动是否合法（尤其是带有 Root Motion 的蒙太奇），它不能等待自己的下一次常规 Tick。
立即执行：服务器会立即调用 MoveAutonomous。为了计算位置，它会强行让动画“跳”到客户端告诉它的那个时间点。
副作用：在 MoveAutonomous 内部，为了获取位移数据，它必须调用 Advance 更新动画采样。这个手动的、由于 RPC 触发的更新，会独立于路径一再次触发 Notify。
3. 为什么是“连续”的？
如果网络稍微有一点延迟或抖动（Jitter）：

服务器正常 Tick，动画播到了 1.9 秒，没到 Notify。
下一毫秒，服务器收到了客户端延迟发来的 ServerMove 包（里面包含 2.1 秒的信息）。
服务器为了校准，在当前帧立即把动画推到了 2.1 秒 —— 触发第一次 Notify。
紧接着，服务器完成了当前的帧逻辑，进入了常规的动画 Post-Update 流程。它检查发现动画指针跨过了 2.0 秒的 Notify 点 —— 触发第二次 Notify。
4. 关键点：服务器是“回放员”
在 Unreal 中，服务器对于客户端控制的角色，其实是在不停地“回放并校验”客户端发来的操作记录。

如果客户端的包来得不均匀，服务器就会频繁地在“手动校准动画”和“常规更新动画”之间切换。
由于 Notify 的扫描机制是基于“上一帧位置”和“当前帧位置”的区间扫描，这种频繁的指针跳跃极其容易导致同一个区间被扫描两次。
5. 行业标准解决方案
在 Unreal 联网游戏中，永远不要信任 AnimNotify 能在服务器上精确地只触发一次。开发者通常采用以下几种策略：

状态标志位（State Locks）： 在 C++ 逻辑中，当 Notify 触发时，检查一个布尔值（如 bEffectTriggered）。如果为 false 则执行并设为 true。在蒙太奇结束或开始时将其重置。
只在客户端触发，然后发 RPC 给服务器： 对于非敏感逻辑（如特效、声音），只在客户端运行。对于敏感逻辑（如伤害、弹药），由客户端 Notify 发起 ServerRPC，服务器接收后在逻辑层做校验（如 CD 检查、距离检查），而不是依赖服务器自己的动画 Notify。
NetExecutionCheck（网络执行检查）：
C++
// 在 Notify 回调中
if (GetNetMode() == NM_DedicatedServer) {
    // 专门针对纯服务器的过滤逻辑
}


总结： 两次触发不是因为你有两个映射，而是因为服务器在处理网络移动包（MoveAutonomous）和处理常规帧更新（Tick）时，各执行了一次动画扫描。这是为了保证 Root Motion 移动同步而付出的架构代价



```



## 武器轮廓线  这些是可以在很多场景用到的

不知道具体是什么原理问下ai把

```
在 Unreal Engine 中，后处理材质（Post-Process Material）实现轮廓线的核心原理是边缘检测（Edge Detection）。

它通过对比相邻像素的属性差异（如深度、法线或自定义模板值）来判断某一点是否处于物体的边缘，并根据判断结果涂上特定的颜色。

以下是实现轮廓线的具体方案和原理：

1. 核心实现原理：采样与差异比较
后处理材质作用于全屏的渲染缓冲区（GBuffer）。实现轮廓线的逻辑通常遵循以下步骤：

多点采样：对于屏幕上的每一个像素，材质不仅获取当前像素的属性，还会利用 SceneTexture 节点的 InvSize（像素的反向大小）偏量，获取其上下左右（或更多方向）相邻像素的属性。
计算梯度（差异值）：计算当前像素与相邻像素之间的数值差异。
阈值判断：如果差异超过了设定的阈值，则认为该点是边缘。
混合输出：在边缘处输出轮廓颜色，在非边缘处保持原有的 PostProcessInput0（场景颜色）。
2. 三种主流的检测数据源
根据你想要的效果，通常使用以下三种数据进行边缘检测：

A. 基于深度 (Scene Depth)
原理：比较相邻像素的深度值。如果深度值变化剧烈，说明此处存在物体的重叠或断层。
优点：能勾勒出物体与背景、物体与物体之间的轮廓。
缺点：在平整的平面相交处（如墙角）无法产生线条。
B. 基于法线 (World Normal)
原理：比较相邻像素的法线方向。如果方向偏差大（点积值小），说明此处是硬边或转角。
优点：能勾勒出物体内部的结构线（如方块的棱角）。
缺点：无法区分两个法线方向相同但处于不同深度的物体。
C. 基于自定义深度/模板 (Custom Depth / Stencil)
原理：利用 CustomDepth 缓冲。只有开启了“Render CustomDepth Pass”的物体才会被检测。
优点：可以实现特定的“透视描边”或仅针对特定物体描边。通过 CustomStencil 还可以给不同物体赋予不同颜色的轮廓。
3. 编辑器内的具体操作流程
第一步：创建材质
创建一个材质，将 Material Domain 设置为 Post Process。
在 Post Process Material 选项卡中，将 Blendable Location 设置为 Before Tonemapping（以避免 TAA 抗锯齿导致的线条抖动）。
第二步：构建图层节点（Graph Recipe）
以最简单的深度检测为例，逻辑如下：

SceneTexture: SceneDepth：获取当前像素深度（UV）。
SceneTexture: SceneDepth：获取偏移后的深度（UV + Offset）。Offset 通常是 SceneTexture: SceneDepth 的 InvSize 输出乘以一个标量（线宽）。
Subtract：将两个深度相减，取绝对值（Abs）。
Step 或 Component Mask：判断差值是否大于某个微小值。
Lerp：
A: PostProcessInput0（原始场景颜色）。
B: 轮廓颜色（如黑色）。
Alpha: 刚才计算出的边缘遮罩。
第三步：应用材质
在场景中放置一个 Post Process Volume（后处理体积）。
勾选 Infinite Extent (Unbound) 使其全局生效。
在 Rendering Features -> Post Process Materials 中添加刚才创建的材质。
4. 进阶技巧：消除“淘汰”（Elimination）虚影
在复杂的描边算法中，为了消除深度梯度在远距离下的精度问题，通常需要将深度值除以相机的远裁剪平面进行归一化，或者使用 Sobel算子（一种 3x3 的采样矩阵）来获得更平滑、精确的边缘检测效果。

总结
后处理轮廓线是通过采样相邻像素的 GBuffer 数据并计算数值突变来实现的。在 UE5 中，结合 Lumen 和 Nanite 时，建议优先使用法线+深度的混合检测方案，以获得最稳定的视觉效果。
```

有提供一个后处理材质

在这里设置

![0b4da058-0b81-4032-beab-1911f2accc79](./images/0b4da058-0b81-4032-beab-1911f2accc79.png)

勾选覆盖整个level

![326e0290-466a-40f7-be4a-43d86a7b08a5](./images/326e0290-466a-40f7-be4a-43d86a7b08a5.png)

![caac4241-d916-4339-a6bf-db1d6113877e](./images/caac4241-d916-4339-a6bf-db1d6113877e.png)

把他加到全局后处理材质之后。可以修改器其自定义深度来获取轮廓线材质

可以在构造函数里设置一个基本值。250 紫色 251 蓝色 252 tan这个是什么颜色

然后下一句是更新

![3bcc2f23-b7e5-40e5-ba43-3ebe4dddd684](./images/3bcc2f23-b7e5-40e5-ba43-3ebe4dddd684.png)



然后设置一个函数来开关他

![10a657d8-104f-49a2-be3c-8c0c1b973cce](./images/10a657d8-104f-49a2-be3c-8c0c1b973cce.png)



然后如果想要开启除了紫色其他颜色还需要设置这个

![180bb26d-61b8-4d38-bcf5-c5a0e8382624](./images/180bb26d-61b8-4d38-bcf5-c5a0e8382624.png)



## 投掷手雷

我感觉在上面做一个组件可能会更好一点。投射物组件..或者像子弹一样设置一个tarray来放一下投掷物

把之前的投掷手雷动画给删掉一点，让其更精简、然后创造蒙太奇

然后扔手雷是一个战斗状态。

然后需要映射新的按键



### 需要在扔手雷的时候把枪暂时放到左手扔完之后再放回来

甚至可以做几个socket让手雷挂在身上。然后每扔出去一个把一个设为不可见





# 可拾取BUFF

## 创建类

这样可以创建一个默认的根组件。这样就不用拖到世界里还要往上移动了

![e959bc62-9554-486c-96b8-17c0af4ffe3e](./images/e959bc62-9554-486c-96b8-17c0af4ffe3e.png)



对于子弹这种可拾取类直接做成actor然后设定碰撞事件就好

## buff

![0b8b2845-82f3-4b6a-8278-4968dd74be27](./images/0b8b2845-82f3-4b6a-8278-4968dd74be27.png)

让其一直存在

![9b992773-0c3a-47e8-a30e-e4fa4307ea8d](./images/9b992773-0c3a-47e8-a30e-e4fa4307ea8d.png)

![9895c3db-dd89-4a32-a1a3-198a09166c1e](./images/9895c3db-dd89-4a32-a1a3-198a09166c1e.png)









## 制作BUFF生成器

有这样一个委托。可以在BUFF被捡走销毁后调用回调

![c78c81af-a36f-49b9-89fc-39a40ddf1bdf](./images/c78c81af-a36f-49b9-89fc-39a40ddf1bdf.png)



但是如果你站在buff生成器上。其会继续生成buff但是下一个buff会在生成后立刻被销毁。这里后生成器都还没来得及绑定销毁委托。导致其不会再生产了。所以一个办法是让其出生时等待一段时间再绑定碰撞回调



## 做一下默认武器。然后当默认武器被丢掉或者换掉的时候销毁他

## 做一下第二种武器

在手持一种武器的情况下。会将其放到背包上。然后设置一个按键来切换

这个一般吧。没啥难度。不想自己做

## 做一下音效反馈

原理就是做一下clinetRPC让其自己播放音频







# 延迟补偿

## 概念

![6a0f5eef-f7cb-4239-b40d-51d09c83c68f](./images/6a0f5eef-f7cb-4239-b40d-51d09c83c68f.png)

大于50ms就能够感觉出来了。但是厂商通过lagcompensition技术来解决



UE中character MoveMentr组件有帮我们在客户端做这件事情

通过外推预测角色将要去的位置，在客户端上预测

通过插值，让其移动更加顺滑

通过橡皮经纠错，让明显的位置错误回到正确的地方

![ed2bd84e-c5d9-46bf-9030-9ed0dec3679f](./images/ed2bd84e-c5d9-46bf-9030-9ed0dec3679f.png)



在服务器端有一种类似于倒带的技术

![8c8cef34-a7b4-4d01-a048-9b73fc2e844d](./images/8c8cef34-a7b4-4d01-a048-9b73fc2e844d.png)



## 添加延迟警告

![78bdf74a-eaa0-404c-9ff2-88e524ed8d87](./images/78bdf74a-eaa0-404c-9ff2-88e524ed8d87.png)

在overlay上添加这个标志，然后给其加一个可循环的透明度动画让其闪烁







![c92d8f0a-41f3-49d4-a86f-eeb0af3c0f32](./images/c92d8f0a-41f3-49d4-a86f-eeb0af3c0f32.png)



播放动画的参数里有循环次数可以选择

![3abade62-9fe8-46d1-adfa-d7a2f7d7c2ee](./images/3abade62-9fe8-46d1-adfa-d7a2f7d7c2ee.png)





![829535d5-41dd-4ae9-8097-d94298242154](./images/829535d5-41dd-4ae9-8097-d94298242154.png)



除了我们之前可以通过getGameTime来手动获取RTT，我们也可以从playerState里手动获取ping，
但是这里要注意。这个ping是被压缩过的，实际上的数值需要*4 因为其压缩到了uint8 里



![a2ba3b8f-204e-4a6b-9c93-b31519429022](./images/a2ba3b8f-204e-4a6b-9c93-b31519429022.png)



### 在PIE编辑器游玩中模拟延迟



![9f3985b0-1f13-4517-a3bd-0d8c1e1bce5d](./images/9f3985b0-1f13-4517-a3bd-0d8c1e1bce5d.png)





## 本地开火特效

现在就能很明显的感觉到延迟，比如说开火的时候，要等一下才能有特效出来。

而这一部分我们就可以本地做，来减轻这种感觉 

还需要注意，在多播的时候已经在本地触发了动画的controller不应该再次触发



得益于之前的函数里都有做权限检查。所以可以直接把服务器执行的函数放到客户端执行一遍也没有问题。



## 本地显示武器的可拾取widget

其实就是把碰撞箱在所有客户端打开

然后再触碰时进行判断，只有在服务器才可以设置重叠武器。

在本地的话并且是被locall就显示widget



## 设置服务器和客户端的散射随机值一致

因为之前设置扫描武器的客户端也可以开火，以此来设置smokebeam。会导致两边计算的随机值不一样。虽然只有服务器的子弹能够造成伤害。但是主管看俩就有问题了

![b3db0c8c-c1d8-417e-bf63-29d4b4ac8a4e](./images/b3db0c8c-c1d8-417e-bf63-29d4b4ac8a4e.png)



解决方法就是在本地算出来散射目标之后，直接把散射目标传给服务器，让服务器根据这个散射目标来计算是否击中



以及对于霰弹枪也是一样的。要处理这部分

其实就是对于霰弹枪的话。需要计算出散射数组然后传给服务器处理



我实际上没做这部分。知道原理就好。单纯的重复劳作罢了



## 客户端预测

UE已经对移动应用了客户端预测

![567675a4-b7f2-4354-9b13-0c903b3f34da](./images/567675a4-b7f2-4354-9b13-0c903b3f34da.png)



就是每次收到服务器处理的rpc返回，我们都应用他，但是我们会重新应用之前没有处理的rpc来到达客户端的最新状况



## 使用客户端预测处理ammo

如果对于一个可复制变量不加客户端预测并且延迟很高，比如说弹药。你就可以看到抽搐了



实际上处理就和之前讲的预测理论差不多。但是由于子弹的特殊性，可以直接用序列号来代表子弹数量

首先直接取消可复制。然后客户端和服务器都可以减少弹药。但是服务器在减少时需要发送clientRPC让客户端同步，客户端则需要增加序列表表示做了这个操作

然后客户端在收到rpc时首先同步服务器认为的值，然后再根据未处理的序号来计算纠正后+客户端预测   目前的值该为多少



![2527370e-7e73-44c9-9a2d-7d43a50097af](./images/2527370e-7e73-44c9-9a2d-7d43a50097af.png)

当然要注意一下只在客户端运行，虽然这玩意本来也只会在客户端运行就是了

![afba177c-0c65-4475-b9bb-8ffac1e6af56](./images/afba177c-0c65-4475-b9bb-8ffac1e6af56.png)



弹药增加也是类似的，记得要考虑霰弹枪的情况。我觉得还是使用sequence来作为填弹数就好



## 修复高延迟下的瞄准后立即推出，会执行两次瞄准

由于我的isAming是在update里面更新，并且可复制的，所以在本地开镜然后取消之后，服务器的修改会通过on_rep过来。

所以得做另一个本地bool变量，表示是否按着右键



## 在本地播放换弹动画

差不多的原理我甚至和之前的换弹一起做了





## 服务器倒带

![ff5f3461-8626-4bd1-b477-5d771e050ac1](./images/ff5f3461-8626-4bd1-b477-5d771e050ac1.png)

同时也会出现这种情况，即使敌人已经躲起来了，但是我们击中的是没有躲起来的他导致了现在时间线的他死亡

![0961682f-062c-42cf-a14c-b9c9e47f2308](./images/0961682f-062c-42cf-a14c-b9c9e47f2308.png)



所以会有一个平衡点，在比较低的lag时启用倒带是可以的，敌人会认为自己没有完全躲进掩体。但是高了就不行了



## 服务器倒带组件

是基于actorComponent类创建的。里面会包含一些算法



我们的这个组件，需要存储每一个角色在每一帧的位置。其中包含时间信息，位置信息，碰撞箱信息等等



我们会在character上添加很多碰撞箱，并且跟随部位的移动和旋转。这样在存储位置信息的时候就只需要存储BOX就好

在这里我们会记录下来BOX信息。这样后续也好计算部位伤害



![2bbeaf38-c68a-4375-b165-1cd17574f0b3](./images/2bbeaf38-c68a-4375-b165-1cd17574f0b3.png)

并且在构造函数里初始化的时候需要将其附着到对应网格的骨骼上，第二个参数可以是socket也可以是骨骼名

并且其只是用来存储位置信息的。所以直接关闭碰撞

![790df3d6-a9f2-4dca-85b0-c752ba2d4bd5](./images/790df3d6-a9f2-4dca-85b0-c752ba2d4bd5.png)

然后所有的应该有的碰撞想都要这么设置

当然有哪些BOX是由人来决定的

然后需要手动调整这些BOX的大小，暂停动画来搞吧，不然有点痛苦

![38bf750c-149e-48b4-bf79-d62f12389b7d](./images/38bf750c-149e-48b4-bf79-d62f12389b7d.png)

然后设置其可视，一个个的调整

![098d2de5-070c-49e1-9453-59f2102ed6bc](./images/098d2de5-070c-49e1-9453-59f2102ed6bc.png)

修改的是这个extent而不是scale

![2651fc07-9223-4613-bf1d-97152993995c](./images/2651fc07-9223-4613-bf1d-97152993995c.png)



## 在倒带组件中构造数据结构来存储box时间与位置信息

![b0d255f7-7384-445c-afa9-6009eb38faf4](./images/b0d255f7-7384-445c-afa9-6009eb38faf4.png)





![9c0faefe-46d8-4324-a6ee-faf23765571e](./images/9c0faefe-46d8-4324-a6ee-faf23765571e.png)



### 初始化函数节点

这个玩意还不是会一直执行的。还只是执行一次

但会他会像这种。每次去访问这种可能还没有初始化完成的指针的时候会手动去初始化一下。然后判断是否有效再执行。也是还可以的方式

![186d29cb-b2e6-4ecb-9b33-bef545d22547](./images/186d29cb-b2e6-4ecb-9b33-bef545d22547.png)

```
PostInitializeComponents() 会在 Actor 的所有组件初始化完成后、BeginPlay() 之前被引擎自动调用。它是 Actor 生命周期中一个关键的初始化节点。

⏳ 调用时机
无论在哪种情况下，该函数的调用都遵循着相似的顺序，以下是其生命周期的关键阶段：

Actor 诞生：根据情况，通过 SpawnActor 动态生成，或从磁盘加载（如加载地图、关卡流送），亦或在编辑器中运行（PIE）。

组件初始化：引擎调用 PreInitializeComponents()，随后为每个组件调用 InitializeComponent()。

调用目标函数：在所有组件初始化完成后，引擎便会调用 PostInitializeComponents()。

游戏开始：最后，当关卡开始运行时，引擎调用 BeginPlay()。

⚠️ 重要注意事项
运行时调用：PostInitializeComponents() 仅在游戏运行时（Runtime）被调用，在编辑器（Editor）中不会执行。

调用顺序：其调用顺序位于 PreInitializeComponents() 之后，BeginPlay() 之前。

安全初始化：由于执行时所有组件都已就绪，这里是进行依赖于其他组件或自身组件状态的初始化的安全场所。

并非构造函数：此函数在对象完全构建后调用，而非在构造函数中。因此，此时可以安全地访问其他 Actor 和 World 等信息。

与蓝图互动：如果在蓝图中重写此事件，其执行逻辑与C++中的重写函数一致。

💎 总结
简单来说，PostInitializeComponents() 是 Actor 在“诞生”并完成“身体部件”（组件）组装后，正式“上岗”（BeginPlay）前，进行最后“调试和准备”的绝佳时机。
```



```
PostInitializeComponents 是进行与Controller无关的基础组件初始化的地方。

在单机或服务器端，与占有相关的初始化（如设置AI状态）应放在 Possessed (PossessedBy) 中。

在网络客户端，与玩家控制相关的初始化（如设置输入、UI）应放在 ClientRestart (或 PawnClientRestart) 中。
```







```
是的，你的理解完全正确。

这两个函数的调用位置是严格区分的，这也是UE网络架构中“服务器是权威”这一核心原则的体现。

Possessed (C++中为 PossessedBy)：只在服务器上调用。

ClientRestart：只在客户端上调用。

👑 Possessed (PossessedBy)：服务器的权威通知
Possessed 是一个只能在服务器上执行的函数。当服务器端的控制器（Controller）成功“占有”一个Pawn时，引擎会调用这个Pawn的 PossessedBy 函数，以此通知该Pawn它已经被谁控制了。

因此，任何与“被控制”相关的、且必须由服务器来做的权威性初始化逻辑（例如，初始化AI状态、设置游戏规则相关的属性等），都应该放在这里。

📞 ClientRestart：服务器的远程调用
ClientRestart 是一个在服务器上调用，但在客户端执行的RPC（远程过程调用）函数。

它的流程是这样的：

服务器在成功执行 Possessed 后，会调用客户端的 ClientRestart RPC。

这个RPC请求会被发送给 owning client（拥有此Pawn的客户端）。

客户端的Pawn收到请求后，会执行 ClientRestart 函数。

所以，ClientRestart 是服务器用来告诉客户端“你的Pawn已经被我分配好了，现在可以进行客户端的初始化了”的方式。因此，任何与玩家本地表现相关的初始化（如初始化玩家UI、设置输入控制、播放本地化的音效或特效等）都应该在这里处理。

💎 总结
函数    执行位置    本质    典型用途
Possessed (PossessedBy)    仅服务器    服务器端的权威通知    服务器端的游戏逻辑初始化（如AI状态）
ClientRestart    仅客户端    服务器发往客户端的RPC命令    客户端的表现层初始化（如UI、输入）
这个设计保证了游戏逻辑的权威性在服务器，而客户端的表现层逻辑则通过RPC来触发，确保了多人游戏状态的一致性。
```

### 创建存储数据算法和显示box算法

在character上还要留下这样一个map好方便获取所有的box和对应的fname  

![d30dfe89-5d8e-4055-8049-d242310a2387](./images/d30dfe89-5d8e-4055-8049-d242310a2387.png)





![2c201684-f9ae-480f-8a7d-bcce6a6641e9](./images/2c201684-f9ae-480f-8a7d-bcce6a6641e9.png)



![dc0ce198-a870-4e51-af56-98484ed7ea1c](./images/dc0ce198-a870-4e51-af56-98484ed7ea1c.png)



### 存储一段时间内的BOX数据

用双向链表来存的。然后不要的了手动销毁一下

![5c90c19c-7775-4ebf-bec1-ade096701738](./images/5c90c19c-7775-4ebf-bec1-ade096701738.png)



然后还需要一个最长纪录时间，最佳实践可能只会回退400ms 但是这里作为演示直接是4S

![16f6af3b-32bc-444f-96b0-aef23fd030e7](./images/16f6af3b-32bc-444f-96b0-aef23fd030e7.png)

![0ca5a203-60fb-4310-af6d-cad74719f2af](./images/0ca5a203-60fb-4310-af6d-cad74719f2af.png)



### 设计倒带算法

双向链表中的pre指的是从尾巴向头的方向叫做pre 从头到尾巴叫做next

首先检测是否已经超过了最远回溯时间

![e1d5da2a-aa4e-46ab-8023-f6eafc820a2b](./images/e1d5da2a-aa4e-46ab-8023-f6eafc820a2b.png)



会有两个指针来确定hitTime应该用哪个记录的数据

然后检查击中时间是不是比最新时间还要大，这基本上只可能说明我们是服务器。然后用最新的记录来做集中检测

![e9166e26-7104-4b2b-9da7-836c7bd3ab97](./images/e9166e26-7104-4b2b-9da7-836c7bd3ab97.png)

因为float几乎不会相等，所以只会有一个区间我们需要找到那个区间的两帧记录，然后选一个来作为击中判断

一直移动older指针知道其代表的time小于hittime

![b41cfca5-7ca1-47bf-85ae-0217eb25bd54](./images/b41cfca5-7ca1-47bf-85ae-0217eb25bd54.png)

我是觉得只要动old就好了，反正只要获取第一个比hittime小的节点不就好了

![43453699-89f7-413c-96dd-acf15f079a3f](./images/43453699-89f7-413c-96dd-acf15f079a3f.png)



![caa71e24-41d4-42fb-9ccc-5406cd309def](./images/caa71e24-41d4-42fb-9ccc-5406cd309def.png)

节点指针是这个

![ec63010b-d32f-4ad7-a6ef-161158373353](./images/ec63010b-d32f-4ad7-a6ef-161158373353.png)





![c101a4c5-0989-45e1-af97-2b1c41e28f63](./images/c101a4c5-0989-45e1-af97-2b1c41e28f63.png)





### 理解插值函数

![522003fb-531b-4bd9-ab27-89c1c518fc9a](./images/522003fb-531b-4bd9-ab27-89c1c518fc9a.png)



所以这里随便怎么写，只要她两乘起来为相关的比例就好了

最简单的就是deltatime 为1然后interSpeed为比例系数



![03ca0709-649a-4dad-beb2-95663320eb25](./images/03ca0709-649a-4dad-beb2-95663320eb25.png)



然后做一个插值函数，需要包含旋转，移动，extent的插值s

![41b7a31a-4c86-4662-ab60-42fb23fae03b](./images/41b7a31a-4c86-4662-ab60-42fb23fae03b.png)



![6307c6e7-a578-454e-ae9b-677a5abb8cbc](./images/6307c6e7-a578-454e-ae9b-677a5abb8cbc.png)

### 实现回溯命中判定

在收到客户端发来的认为自己击中了的判定时，将box在同一帧类移回到记录点。然后进行linetrace看是否击中。然后将box移回.并且由于这些都是在一个函数里处理的所以并不会影响到box的位置记录

![af24fb71-5c01-4d94-986e-45f79737a4b9](./images/af24fb71-5c01-4d94-986e-45f79737a4b9.png)



然后可以判断击中的部位了。比如说头部，或者身体四肢

将这些命中信息包裹进一个结构体返回

他这里只记录了是否爆头

![e37d34b3-57f5-4a24-b478-23809b4ac082](./images/e37d34b3-57f5-4a24-b478-23809b4ac082.png)



![cc7516bf-6fd6-49b6-907b-401d6dabb493](./images/cc7516bf-6fd6-49b6-907b-401d6dabb493.png)



![9764d08c-e7b6-4970-9152-09e85edc355a](./images/9764d08c-e7b6-4970-9152-09e85edc355a.png)



这个其实完全可以复用move关于collision的处理在主函数里线条追踪之后就手动关一下就好

![bdcc88d6-56db-48c9-af3c-a325aee71ac9](./images/bdcc88d6-56db-48c9-af3c-a325aee71ac9.png)



然后其部位判断的逻辑就是一个个开启碰撞箱然后进行追踪判断。但是我觉得这里有问题。你开启的时visibility通道的，不一定说有击中结果就是一定击中了碰撞箱子

![39f2993c-0ab7-4d1e-91bf-6aaff25b5dde](./images/39f2993c-0ab7-4d1e-91bf-6aaff25b5dde.png)

这里加了一个开关掉character的mesh的碰撞，以避免撞到网格。但是还是和我说的一样，你可能撞到其他的visibility通道物体。所以我感觉可以给box专门做一个通道。但是也不行啊。因为实际上确实需要考虑到是否是击中了掩体之类的

应该以这样的逻辑判断才是正确的

![4d4b06de-e7d8-4fde-b896-3edf36583f66](./images/4d4b06de-e7d8-4fde-b896-3edf36583f66.png)

![156264d1-c8ee-4d13-9e7d-0669ab41b7df](./images/156264d1-c8ee-4d13-9e7d-0669ab41b7df.png)

![37e22cb0-faf0-49fa-8155-2058103bbcf9](./images/37e22cb0-faf0-49fa-8155-2058103bbcf9.png)



然后这个命中结果可以直接从最主干的函数返回。



### 客户端发起服务器RPC请求处理命中

感觉可能直接就替换掉了之前的伤害处理方式。由客户端来判断自己有没击中，如果击中了就发rpc给服务器让其处理伤害

但是问题是这样没法处理projectile类的伤害，因为射弹类子弹自己都不知道是否，多久命中了谁。没法回溯



![6bf21a39-2a7e-4e7a-b132-014c2d0f7c07](./images/6bf21a39-2a7e-4e7a-b132-014c2d0f7c07.png)

这样可以选择是否启用延迟补偿

![c30d7281-57d7-4e5e-9cda-79b762727907](./images/c30d7281-57d7-4e5e-9cda-79b762727907.png)



如果要测试的话，之前的设置还是有用的，并且改的越高越有利于测试



## 预测弹丸路径

![25229090-b07b-4d63-9289-d8e9fafd4eff](./images/25229090-b07b-4d63-9289-d8e9fafd4eff.png)



![c698160d-a052-41db-a873-3f684ea16447](./images/c698160d-a052-41db-a873-3f684ea16447.png)

![b2441153-ad1e-489b-97a4-b8ccf977b337](./images/b2441153-ad1e-489b-97a4-b8ccf977b337.png)

![a4248065-5964-4b60-acf8-7e26611d2f52](./images/a4248065-5964-4b60-acf8-7e26611d2f52.png)

### 有的时候会发现属性改变了但是实际上蓝图没有改。比如说之前的轮廓线颜色

还需要包裹进一个宏判断里

![afc162d4-93ad-47ad-960e-8f34e53deb1e](./images/afc162d4-93ad-47ad-960e-8f34e53deb1e.png)

主要就是使用宏判断触发事件的属性名是否是系统的属性名，如果是的话就进行操作s

![da4cbd21-5684-46d8-a052-c2f6eac4a619](./images/da4cbd21-5684-46d8-a052-c2f6eac4a619.png)



### 之前对于projectile是在服务器生成的子弹，如果我们需要在本地预测是否击中的话就需要在本地生成pawn

本地生成的子弹和复制的子弹的区别就是其是不用复制的

为此，需要第二个class。但是这个class初始化的时候不开启复制



![f737afb6-c486-4c70-8672-8b9a53352743](./images/f737afb6-c486-4c70-8672-8b9a53352743.png)



### 射弹服务器倒带

![21d7a8be-a642-4ad0-bb58-99f1b0bc5e1d](./images/21d7a8be-a642-4ad0-bb58-99f1b0bc5e1d.png)



### 设置自定义碰撞类型

由于弹道预测检测的visibility通道。但是这个时候子弹的碰撞箱或者模型其实也是阻拦visiblity的。这会导致检测线提前结束。；

所以可以给box都修改成自定义类型。然后追踪这个自定义类型通道

当然这会导致其他的墙体无法阻挡检测。但是都做延迟补偿了。这一点也不怕了





### 何时调用击中请求

在客户端的onhit中发现击中的是chracter时就可以发送rpc请求了，并且将击中时的time发给服务器。
发射时的位置，速度  击中时的时间。然后在服务器进行计算





### 延迟限制，当延迟太高时，不进行回溯、我觉得那不就是吧存储的减少一点不久好了

其实就是把这个做成可复制的。然后在客户端发现自己的ping已经到了显示网络不好的阈值的时候就把预测关掉

![87ce6345-ec83-411c-b49d-f655a6532a18](./images/87ce6345-ec83-411c-b49d-f655a6532a18.png)



## 更多的网络模拟可选项

![13c9b843-09fc-4fce-b50b-33a72406bd93](./images/13c9b843-09fc-4fce-b50b-33a72406bd93.png)

![f03fbca6-23ec-4c3e-b65b-fd5d0bc4641b](./images/f03fbca6-23ec-4c3e-b65b-fd5d0bc4641b.png)

## 服务器数值验证避免作弊

如果返回了false其实会直接断掉玩家的连接

![cbedc452-2473-4f8d-8c01-c123b2fa4c96](./images/cbedc452-2473-4f8d-8c01-c123b2fa4c96.png)



比如说开火延迟。虽然不好验证是否其多久rpc 到达的服务器。但是我们可以在发送的时候直接发开火间隔也发过去然后检查

这种方式可以允许一个近似的值



![880af847-c2e0-4ffc-8c4c-660e7f4ea295](./images/880af847-c2e0-4ffc-8c4c-660e7f4ea295.png)





# 更多多人游戏类型

## 返回主菜单widget

其实就是做了一个新的widget

其父类有一个显示函数。主要就是添加到屏幕中心，设置输入模式为UI，设置可被focus以及设置该widget为focus，显示鼠标光标

![fa744fe3-3c61-4199-b807-b4fb49c16f28](./images/fa744fe3-3c61-4199-b807-b4fb49c16f28.png)



然后初始化的时候绑定一下点击事件

![86d5000e-a890-4a7e-9950-172e28765e2f](./images/86d5000e-a890-4a7e-9950-172e28765e2f.png)



然后当菜单隐藏的时候使用这个把他藏起来并且恢复之前的一些设置

![50e0f3e8-3bd6-4c3c-a047-4d53fc8032d5](./images/50e0f3e8-3bd6-4c3c-a047-4d53fc8032d5.png)



然后推出的话就是调用会话管理插件里的destroySession

在客户端调用这个函数会退出会话

还需要再build.cs里加上插件用到了的模块

![46d105cd-5f78-47e6-be89-74a6c3df12fb](./images/46d105cd-5f78-47e6-be89-74a6c3df12fb.png) 这样可以获取子系统

![f7c0a58e-aec4-4a70-8fe7-b9e9adcb24e6](./images/f7c0a58e-aec4-4a70-8fe7-b9e9adcb24e6.png)

然后由于销毁，也需要发送网络数据到服务器。然后收到回复之后才判断为OK。
在插件里做了销毁成功的委托。我们要把自己的处理退出函数绑定到销毁成功上来做处理

![bcb0ff4a-a0d6-4e09-aa7c-2d915fa7b780](./images/bcb0ff4a-a0d6-4e09-aa7c-2d915fa7b780.png)



![af743403-8524-47d6-98d6-d7cd960a4f76](./images/af743403-8524-47d6-98d6-d7cd960a4f76.png)



然后记得在等待销毁完成的时间里禁用销毁按钮

## 绑定HUD显示输入按键到controller

不绑定到character上。这样只要controller存在那么就可以唤出菜单退出

![a7e7aa91-0779-49be-b9c9-d8256ceb29a8](./images/a7e7aa91-0779-49be-b9c9-d8256ceb29a8.png)



![cb12c5cf-a9a3-43db-92be-508c199a66b3](./images/cb12c5cf-a9a3-43db-92be-508c199a66b3.png)ss



这里得这样到主线程执行，不然设置enable不会实时更新

```
1. 线程同步问题（最可能的原因）
MultiPlayerSessionSubsystem 的回调（通常源自 IOnlineSession::OnDestroySessionComplete）往往是在网络线程或后台线程中触发的。 Slate（Unreal 的 UI 系统）不是线程安全的。如果你在非游戏线程（Non-Game Thread）调用 SetIsEnabled，虽然内存中的变量值改变了，但 Slate 的渲染代理（Proxy）可能没有被标记为脏数据，导致画面不刷新。

解决方案： 使用 AsyncTask 将逻辑强制切换到游戏线程。
```

![e357c020-7932-4295-b41d-4a8bc15af75b](./images/e357c020-7932-4295-b41d-4a8bc15af75b.png)





## 但是这会controller是断开连接了。但是其携带的武器还没有处理 实际上会直接卡在空中



所以其实就是类似于委托和serverrpc的混合使用。只要在离开前处理武器和分数记录信息就好

流程为按下退出按钮时发送serverrpc要求其淘汰自己并且绑定委托。然后再淘汰计时结束之后不是重生而是发送广播让委托生效，去调用destroy  然后destroy继续执行自己的委托



我觉得这个服务器请求应该都放到controller上面，这样才能在准备阶段也退出，不然就只能在有character的时候退出也太蠢了



![383e7cec-bc32-43cb-bb43-fba5a0f54d4a](./images/383e7cec-bc32-43cb-bb43-fba5a0f54d4a.png)





![e0bd0a67-d7dd-405d-9b48-363a633dd637](./images/e0bd0a67-d7dd-405d-9b48-363a633dd637.png)



## 做一个王冠。目前得分最高的人的头上会生成这个

其实就是做两个多播一个显示一个关闭

需要注意的是，当领先的人被击杀了但是重生的时候光环也应该存在

以及记得使用

CrownComponent->DeactivateImmediate();

来关闭粒子。普通的edactive只是不要生成新的粒子。对于光环来说其生命周期很长。需要使用立即停止粒子来处理



## 淘汰信息

使用这个盒子

![caedad3f-995b-4c1c-9fd2-a4c45f13d627](./images/caedad3f-995b-4c1c-9fd2-a4c45f13d627.png)

一条消息就是单纯的设置文本就好，

主要我想知道的是如何做动态效果

定时消失的话可以用定时器做，但是如果定时器的回调想要传入参数的话就需要用绑定委托的方式。我想知道这样局部做委托和创建widget又不存储不会出问题吗

![3803f709-ce44-41bd-a458-91fa1b7e4e28](./images/3803f709-ce44-41bd-a458-91fa1b7e4e28.png)



然后移动的话，就是把所有的widget放到了一个数组里。当有新的消息出现时，先把数组里存在的都往其他地方挪一挪，然后再生成新的

这里的XY,是从左上角开始的。

![9177b3db-3da9-4e34-9448-7ed196a00902](./images/9177b3db-3da9-4e34-9448-7ed196a00902.png)





## 部位伤害

在普通的命中里。我们击中的是mesh下使用的物理网格。我们可以在hitresult里拿到击中了哪个物理体

![a581550f-fbcb-478b-8f44-9ae1a344c5e8](./images/a581550f-fbcb-478b-8f44-9ae1a344c5e8.png)

在代码里这样获取hitresult的部位

![14162e5c-13da-4791-9f02-db48c772cb11](./images/14162e5c-13da-4791-9f02-db48c772cb11.png)



### 对于射弹武器

onhit有一个输入参数就是hitresult那么直接用这个result获取bonename就好

![c190a698-b6f6-4cd8-809e-153c7232955b](./images/c190a698-b6f6-4cd8-809e-153c7232955b.png)



# 队伍

## 基础介绍

然后这个应该是可复制的，我们需要根据这个枚举来修改描边或者衣服的材质

就是给playerstate搞一个队伍变量



然后戴王冠可能需要根据队伍来分组。每个队伍最高分的人会出现王冠

然后再gameState里记录得分并且需要可复制，这样每个客户端才知道更新

## GameMode

其实就是直接继承了BlasterGameMode因为其中会有一些基础功能比如说个人的得分统计之类的，可以重复使用只是多了一些功能而已

然后重写了handleGameStart函数，在其中添加了分组等功能



![e0b9356b-bef3-4fec-a0ec-63f24fc579ed](./images/e0b9356b-bef3-4fec-a0ec-63f24fc579ed.png)



然后对于中途加入的玩家。可以重写postLogin来处理分组

![8bb3aa1d-6a4b-4390-9986-42f651732d63](./images/8bb3aa1d-6a4b-4390-9986-42f651732d63.png)



然后也需要重写logout来使得玩家退出的时候能够正确的从队伍中除名

然后我觉得加入信息和退出信息都应该能够显示到信息播报里边。哪个函数可能需要重写一个FString的通用输入

![485cfb21-437a-4c0a-91f5-280c0a2841b5](./images/485cfb21-437a-4c0a-91f5-280c0a2841b5.png)



## team color

然后这个颜色就是在分队伍的时候会使用不同的颜色材质。提供了一个红色的材质贴图。以及需要改一下淘汰时的淘汰材质的颜色

需要在character里设置这几个变量

然后提供共公共的函数接口来设置颜色
然后调用时机也很重要，因为得尽量早的进行材质替换。我角色是可以在possessed里和resatrt里调用。当然pollinit也可以

以及我觉得有可能你已经初始化了但是team的rep还没有复制到客户端。这里可能两边都需要嗲用设置

![d043c79b-4110-4d4b-9fa5-9fd5d53f6609](./images/d043c79b-4110-4d4b-9fa5-9fd5d53f6609.png)



## 预防队友伤害

其实就是在gamemode里做了一个虚函数，然后再伤害判定流程中调用一下这个函数，让其只能伤害对手

然后使用重载，这样就不用转化为某个固定的类

 

## 团队分数

就是单纯再gamestate里加分就好

然后ui里也要同步分数

然后我感觉其实团队分数ui应该由gamemode来处理。不行。得交给GameState这样才能在每个客户端上都存在

因为他是和游戏模式相关的而不是和角色本身相关

然后初始化的时候走onmatchSet的时候初始化



## 结束统计

同样的，使用multicast或者lcientRPC让客户端能够收到排名就好，使用gameState来做





# 夺旗

他主要是用了一个torch的动画

就是捡到道具之后需要把道具送到对面的基地里



![e03f9bd4-1b24-479e-ad89-3e95cf84dbfe](./images/e03f9bd4-1b24-479e-ad89-3e95cf84dbfe.png)



## 不同队伍的不同出生点

其实就是可以重写playerStart这个类然后加上队伍变量名

这样就可以在重生和出生的时候选择



对于出生的时候我们需要在PlayerState存在之后手动设置character的位置

设置到某一个随机队伍出生点的位置。所以在第一次出生的时候其实是在任意的位置出生的，不过一加载就被放到对应的队伍点里去了

当然如果你这样设置的话重生的时候也会被传送过来

![58322023-ab60-42b8-8b10-1e72938faa12](./images/58322023-ab60-42b8-8b10-1e72938faa12.png)

# 从主界面选择不同的人数和模式

其实就是加了几个复选框。然后在点击post的时候将参数参数subsystem的同时将参数保存。这样就可以随时随地通过GetGameInstance->GetSubSyste<>来获取子系统然后获取参数。在大厅里根据人数和游戏模式来判断是否跳转和是前往哪个地图







































































# BUG记录

## 不要在构造函数里获取owner因为这时候是获取的CDO类默认对象

你对其的修改都相当于在改蓝图。游戏内的修改是不会生效的



## 对于巨大的层级数据并且不需要在蓝图里修改父子级关系的直接使用visibility

edit的意思是其实是修饰的指针。即这个指针可以在这一部分被看到，EDIT就是可以修改，VISI就是只能看。然后指针内部的东西不受影响。本来是能修改就能修改

然后由于lag组件内部的结构体被设置为了uproperty所以其如果被设置为EDIT那么就会去尝试生成UI，一堆数据直接就卡死了

![94f1a34a-4656-42e1-8fed-cfe37391bca3](./images/94f1a34a-4656-42e1-8fed-cfe37391bca3.png)

```
这是一个非常深刻的虚幻引擎（UE）底层机制问题。将 EditDefaultsOnly 改为 VisibleDefaultsOnly 能够解决栈溢出，是因为这直接改变了属性编辑器（Property Editor）生成 UI 树的搜索深度和权限。

以下是技术细节分析：

1. Edit vs Visible 的本质区别
EditDefaultsOnly (编辑权限)： 编辑器认为你不仅要看这个组件，还可能想要替换它，或者深度修改它与父类之间的关系。为了支持“编辑”，详情面板会调用 FDetailItemNode::GenerateChildren。它会递归地扫描该组件内部所有被标记为 UPROPERTY 的成员（包括你那个复杂的 TMap 和嵌套结构体），试图为每一个成员生成 UI 控件。
结果：由于你的倒带组件内部数据结构层级较深，这种递归扫描触发了 UI 树生成的无限循环，最终导致栈溢出。
VisibleDefaultsOnly (只读权限)： 编辑器认为这个指针是固定不可变的。它仅仅会在界面上显示这个组件的名字和引用，而不会尝试去“钻取（Drill-down）”并展开该组件内部的每一个子属性来构建编辑界面。
结果：它在扫描到组件指针这一层就停止了递归，从而直接消除（eliminate）了导致死循环的路径。
2. 为什么其他组件（如 Camera）用 Edit 没事？
UCameraComponent 或 USpringArmComponent 是引擎的标准组件，它们的内部属性经过高度优化，且没有像你定义的 TMap<FName, FBoxMessage> 这样复杂的自定义嵌套结构。
你的 ServerLagCompensationComponent 内部包含了一个 TMap，而 Map 里的 FBoxMessage 又是自定义结构体。当编辑器尝试在“可编辑”模式下解析这种嵌套 Map 时，属性过滤器的开销和递归深度会呈指数级增长。
3. 反射系统的“深度遍历”陷阱
当使用 Edit 开头的说明符时，虚幻的 PropertyEditor 模块会执行以下逻辑：

发现属性是一个 ObjectPtr。
获取该对象的 UClass。
遍历该类的所有 Property 迭代器。
对每一个子属性再次调用 GenerateChildren。
如果你的组件（LagComponent）引用的 Actor（Character）又反过来拥有指向该组件的属性，或者 Map 中的数据量触发了某种复杂的 UI 刷新逻辑，递归就会失控。改为 Visible 后，步骤 3 和 4 被直接跳过。

总结
改为 VisibleDefaultsOnly 后，你依然可以在蓝图中看到这个组件，并可以在 C++ 中正常操作它，但你告诉了编辑器：“不要尝试去解析并生成这个组件内部每一行数据的编辑界面”。

这不仅解决了你的崩溃问题，还显著提升了点击 Character 时详情面板的加载速度。对于存储大量运行时数据（如倒带路径、战斗缓存）的组件，永远应该优先选择 VisibleAnywhere 或 VisibleDefaultsOnly。
```

## 对于controller和hud

HUD只有在本地有，controller是本地和服务器有，其他机子没有s



## 计算lag时间

由于我们一直在计算延迟来同步服务器时间，所以其实客户端+deltaservertime就是服务器的时间。我们可以由此算出开枪的时间

但是问题是。我们瞄准的模型位置，其实是halfround之前发过来的。即还需要减去半个 RTT才是模型真实存在的位置

![190cefff-7e29-4e1a-889d-9b8ab2395a6a](./images/190cefff-7e29-4e1a-889d-9b8ab2395a6a.png)

![628d2ae0-8cdf-4010-8e88-95d6e7e983de](./images/628d2ae0-8cdf-4010-8e88-95d6e7e983de.png)
