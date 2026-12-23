---

## title: "GoF 23 种设计模式：面试速记"  
description: "按创建型、结构型、行为型整理 GoF 23 种设计模式：每种模式的意图、使用场景、核心角色、记忆口诀、Python Demo，以及模式之间的关系和易混对比。"  
category: 架构设计  
date: 2026-12-21  
readTime: 48 分钟  
icon: ◎  
featured: false  
draft: false

# GoF 23 种设计模式：面试速记

设计模式是对反复出现的设计问题给出的可复用解法。面试时先报分类，再报意图、场景和易混点，通常就够用。每个模式后面附一个独立业务场景的 Python Demo，方便对照记忆，也能直接映射到实际开发。

GoF（《设计模式：可复用面向对象软件的基础》）把 23 种模式分成三类：


| 分类  | 数量  | 解决什么            | 记忆                    |
| --- | --- | --------------- | --------------------- |
| 创建型 | 5   | 对象怎么创建          | 工厂、抽象工厂、建造者、原型、单例     |
| 结构型 | 7   | 类和对象怎么组装        | 适配器、桥接、组合、装饰、外观、享元、代理 |
| 行为型 | 11  | 对象之间怎么协作、职责怎么分配 | 其余 11 种               |


口诀：**创建 5、结构 7、行为 11。**

简单工厂经常一起被问到，但它是惯用写法，**不算** GoF 23 种。

---

## 0. 一张总表，先建立索引


| #   | 模式   | 英文                      | 一句话              | 典型场景              |
| --- | ---- | ----------------------- | ---------------- | ----------------- |
| 1   | 工厂方法 | Factory Method          | 把创建交给子类工厂        | 日志按文件/数据库落地       |
| 2   | 抽象工厂 | Abstract Factory        | 一次创建一整套相关产品      | 换一套 UI 主题：按钮+输入框  |
| 3   | 建造者  | Builder                 | 分步组装复杂对象         | 组装 HTTP 请求、SQL、套餐 |
| 4   | 原型   | Prototype               | 复制现有对象得到新对象      | 克隆配置、游戏角色模板       |
| 5   | 单例   | Singleton               | 全局只要一份实例         | 配置中心、连接池入口        |
| 6   | 适配器  | Adapter                 | 把已有接口转换成调用方要的接口  | 旧支付 SDK 接入新接口     |
| 7   | 桥接   | Bridge                  | 抽象和实现分成两维独立变化    | 形状 × 渲染方式         |
| 8   | 组合   | Composite               | 单个对象和组合对象用同一套接口  | 文件夹/文件、组织架构树      |
| 9   | 装饰   | Decorator               | 不改原类，层层叠加职责      | IO 流、中间件、咖啡加料     |
| 10  | 外观   | Facade                  | 给子系统一个统一入口       | 一键下单封装库存/支付/物流    |
| 11  | 享元   | Flyweight               | 共享内部状态，外部状态外置    | 棋子、字符、图标缓存        |
| 12  | 代理   | Proxy                   | 用替身控制对真实对象的访问    | 懒加载、权限、RPC Stub   |
| 13  | 责任链  | Chain of Responsibility | 请求沿链条传递，谁能处理谁处理  | 审批流、过滤器链          |
| 14  | 命令   | Command                 | 把请求封装成对象         | 撤销/重做、任务队列        |
| 15  | 解释器  | Interpreter             | 为简单语言定义文法并解释执行   | 规则表达式、简单查询语法      |
| 16  | 迭代器  | Iterator                | 顺序访问集合，不暴露内部结构   | 遍历列表、树、自定义容器      |
| 17  | 中介者  | Mediator                | 对象通过中介通信，避免网状依赖  | 聊天室、对话框控件联动       |
| 18  | 备忘录  | Memento                 | 保存快照，之后可恢复       | 编辑器撤销、游戏存档        |
| 19  | 观察者  | Observer                | 一对多通知，主题不依赖观察者实现 | 事件监听、订单状态广播       |
| 20  | 状态   | State                   | 状态变了，行为跟着变       | 订单状态机、TCP 连接状态    |
| 21  | 策略   | Strategy                | 同一目标，算法可替换       | 计价、排序、支付渠道        |
| 22  | 模板方法 | Template Method         | 父类定骨架，子类填步骤      | 框架生命周期、数据处理流程     |
| 23  | 访问者  | Visitor                 | 数据结构稳定，操作可以新增    | 编译器 AST、报表导出      |


---

## 1. 创建型：对象怎么来

创建型关心的是：**谁负责 new，创建过程如何对调用方隐藏。**

### 1.1 工厂方法 Factory Method

**意图：** 定义创建对象的接口，由子类决定实例化哪一个类。

**场景：** 同一产品有多种实现，且以后还会加新实现。例如日志写到文件或数据库，支付走微信或支付宝。

**角色：** 抽象产品、具体产品、抽象工厂、具体工厂。一个具体工厂通常只造一种产品。

**记忆：** 工厂方法 = 一种产品，多个工厂子类。加新产品时加一个工厂，符合开闭原则。

**关系：** 抽象工厂由多个工厂方法组成；工厂方法经常和模板方法一起出现，创建步骤留给子类。

**Demo 设计：按落地方式创建日志器**

业务要把日志写到文件或数据库。调用方只依赖 `Logger`，由具体工厂决定创建哪一种实现。以后要加「写到消息队列」，只需新增产品和工厂。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| 抽象产品 | `Logger` |
| 具体产品 | `FileLogger`、`DbLogger` |
| 抽象工厂 | `LoggerFactory` |
| 具体工厂 | `FileLoggerFactory`、`DbLoggerFactory` |

```text
Client
  └─ LoggerFactory.create()
        ├─ FileLoggerFactory → FileLogger
        └─ DbLoggerFactory   → DbLogger
```

```python
from abc import ABC, abstractmethod


class Logger(ABC):
    @abstractmethod
    def write(self, msg: str) -> None:
        pass


class FileLogger(Logger):
    def write(self, msg: str) -> None:
        print(f"[file] {msg}")


class DbLogger(Logger):
    def write(self, msg: str) -> None:
        print(f"[db] {msg}")


class LoggerFactory(ABC):
    @abstractmethod
    def create(self) -> Logger:
        pass

    def log(self, msg: str) -> None:
        self.create().write(msg)


class FileLoggerFactory(LoggerFactory):
    def create(self) -> Logger:
        return FileLogger()


class DbLoggerFactory(LoggerFactory):
    def create(self) -> Logger:
        return DbLogger()


factory: LoggerFactory = FileLoggerFactory()
factory.log("order paid")
```

开发里用配置项 `log.sink=file|db` 选择工厂，业务代码始终只调用 `Logger.write()`。产品种类很少且几乎不变时，简单工厂就够用；实现会持续增加时，再拆成工厂方法。

### 1.2 抽象工厂 Abstract Factory

**意图：** 提供一个接口，用来创建一系列相关或相互依赖的对象，调用方不指定具体类。

**场景：** 产品必须成套出现。Windows 风格的按钮和复选框要一起换；同一品牌的 CPU 和操作系统要配套。

**角色：** 抽象工厂声明一组创建方法；每个具体工厂生产一整套产品族。

**记忆：** 抽象工厂 = 产品族。换工厂，整套产品一起换。

**关系：** 比工厂方法多了一层“成套”。具体工厂内部常用工厂方法或单例。新增一种产品等级（例如再加一个“滚动条”）时，所有工厂接口都要改，这是它的主要代价。

**Demo 设计：整套切换浅色 / 深色 UI**

页面上的按钮和输入框必须同一主题。调用方只拿 `UIFactory`，换工厂就整套换肤，避免浅色按钮配上深色输入框。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| 抽象产品 | `Button`、`Input` |
| 具体产品 | `LightButton`、`LightInput`、`DarkButton`、`DarkInput` |
| 抽象工厂 | `UIFactory` |
| 具体工厂 | `LightFactory`、`DarkFactory` |

```text
Client → UIFactory
            ├─ create_button()
            └─ create_input()
LightFactory → LightButton + LightInput
DarkFactory  → DarkButton  + DarkInput
```

```python
from abc import ABC, abstractmethod


class Button(ABC):
    @abstractmethod
    def render(self) -> str:
        pass


class Input(ABC):
    @abstractmethod
    def render(self) -> str:
        pass


class LightButton(Button):
    def render(self) -> str:
        return "light-button"


class LightInput(Input):
    def render(self) -> str:
        return "light-input"


class DarkButton(Button):
    def render(self) -> str:
        return "dark-button"


class DarkInput(Input):
    def render(self) -> str:
        return "dark-input"


class UIFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button:
        pass

    @abstractmethod
    def create_input(self) -> Input:
        pass


class LightFactory(UIFactory):
    def create_button(self) -> Button:
        return LightButton()

    def create_input(self) -> Input:
        return LightInput()


class DarkFactory(UIFactory):
    def create_button(self) -> Button:
        return DarkButton()

    def create_input(self) -> Input:
        return DarkInput()


def render_page(factory: UIFactory) -> None:
    print(factory.create_button().render(), factory.create_input().render())


render_page(DarkFactory())
```

开发里，主题、云厂商 SDK、数据库方言这类「必须配套」的对象适合抽象工厂。如果产品只有一种、只是实现类不同，用工厂方法更轻。不要为了“看起来高级”把单个产品硬做成产品族。

### 1.3 建造者 Builder

**意图：** 把复杂对象的构建和表示分开，同样的构建过程可以做出不同表示。

**场景：** 对象字段多、组装有顺序、有的字段可选。例如 HTTP Request、电脑配置、SQL 查询、套餐。

**角色：** Builder 负责一步步设置零件；Director 可选，负责规定组装顺序；最后 `build()` 交出产品。

**记忆：** 建造者管“怎么一步步装出来”。关注过程。

**关系：** 抽象工厂一次交出整套产品；建造者按步骤交出一个复杂产品。两者都隔离创建细节。

**Demo 设计：分步组装 HTTP 请求**

一次请求可能带方法、URL、Header、Body、超时。用链式调用逐步填字段，最后 `build()` 校验必填项，避免构造函数参数爆炸。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| 产品 | `HttpRequest` |
| 建造者 | `HttpRequestBuilder` |
| 指挥者 | 本 Demo 省略，调用方自己决定组装顺序 |

```text
Builder.method().url().header().body().timeout().build()
                                              └─ HttpRequest
```

```python
class HttpRequest:
    def __init__(self) -> None:
        self.method = "GET"
        self.url = ""
        self.headers: dict[str, str] = {}
        self.body = None
        self.timeout = 3

    def __repr__(self) -> str:
        return (
            f"HttpRequest({self.method} {self.url}, "
            f"headers={self.headers}, body={self.body}, timeout={self.timeout})"
        )


class HttpRequestBuilder:
    def __init__(self) -> None:
        self._req = HttpRequest()

    def method(self, method: str) -> "HttpRequestBuilder":
        self._req.method = method
        return self

    def url(self, url: str) -> "HttpRequestBuilder":
        self._req.url = url
        return self

    def header(self, key: str, value: str) -> "HttpRequestBuilder":
        self._req.headers[key] = value
        return self

    def body(self, body) -> "HttpRequestBuilder":
        self._req.body = body
        return self

    def timeout(self, seconds: int) -> "HttpRequestBuilder":
        self._req.timeout = seconds
        return self

    def build(self) -> HttpRequest:
        if not self._req.url:
            raise ValueError("url required")
        return self._req


req = (
    HttpRequestBuilder()
    .method("POST")
    .url("/orders")
    .header("Content-Type", "application/json")
    .body({"sku": "A1"})
    .timeout(5)
    .build()
)
print(req)
```

开发里，配置对象、查询条件、导出任务参数都可以用建造者。字段少且全部必填时，普通构造函数更直接。`build()` 里做校验，避免半成品对象流出去。

### 1.4 原型 Prototype

**意图：** 用原型实例指定要创建的对象种类，通过复制原型得到新对象。

**场景：** 创建成本高，或运行时才知道要哪种对象。例如复制一份已填好的配置再改两个字段，游戏里批量刷同类怪物。

**角色：** 原型声明 `clone()`；具体原型实现深拷贝或浅拷贝。

**记忆：** 原型 = 先有样板，再复制。

**关系：** 常和工厂一起用：工厂里存原型，创建时 clone。深拷贝要处理引用对象，否则两个实例会共享内部状态。

**Demo 设计：克隆报表配置再改筛选条件**

销售日报的列和默认筛选已经配好。华东、华南报表只需复制样板，再改城市，不必重新组装整份配置。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| 原型 | `ReportConfig.clone()` |
| 具体原型 | `ReportConfig` |
| 客户端 | 复制后再改 `filters` |

```text
base ReportConfig
   ├─ clone() → east  （改 city=杭州）
   └─ clone() → south （改 city=广州）
```

```python
import copy


class ReportConfig:
    def __init__(self, title: str, filters: dict, columns: list[str]) -> None:
        self.title = title
        self.filters = filters
        self.columns = columns

    def clone(self) -> "ReportConfig":
        return copy.deepcopy(self)

    def __repr__(self) -> str:
        return f"ReportConfig({self.title}, {self.filters}, {self.columns})"


base = ReportConfig("销售日报", {"city": "上海"}, ["sku", "gmv"])
east = base.clone()
east.filters["city"] = "杭州"
south = base.clone()
south.filters["city"] = "广州"

print(base)
print(east)
print(south)
```

开发里，运行时才知道要哪种对象、或初始化很贵时，先放一份原型再 clone。Python 里优先 `copy.deepcopy()`；如果对象里有文件句柄、锁、连接，要自己写拷贝逻辑。浅拷贝会让多个实例共享内部列表或字典。

### 1.5 单例 Singleton

**意图：** 保证一个类只有一个实例，并提供全局访问点。

**场景：** 进程内只该有一份的资源入口，例如配置、日志门面、部分缓存管理器。

**角色：** 类自己控制实例创建，构造方法对外关闭。

**记忆：** 单例 = 全局一份。面试要能说出饿汉、懒汉、双重检查、静态内部类，以及线程安全和反序列化破坏。

**关系：** 抽象工厂、外观、状态对象常常做成单例。单例让依赖变隐式，测试和并发时要小心。它解决的是实例数量，工厂解决的是创建哪一种。

**Demo 设计：进程内唯一的配置中心**

多个模块都要读 `env`、`timeout`。配置中心只加载一次，之后到处拿到的都是同一份实例。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| 单例 | `ConfigCenter` |
| 全局访问点 | `ConfigCenter()` 始终返回同一对象 |
| 客户端 | 业务模块通过 `get()` 读配置 |

```text
Module A ─┐
Module B ─┼─ ConfigCenter() → 同一实例
Module C ─┘
```

```python
import threading


class ConfigCenter:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls):
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    inst = super().__new__(cls)
                    inst._data = {"env": "prod", "timeout": 3}
                    cls._instance = inst
        return cls._instance

    def get(self, key: str):
        return self._data[key]


a = ConfigCenter()
b = ConfigCenter()
print(a is b)
print(a.get("env"), b.get("timeout"))
```

开发里，Python 更常见的做法是模块级对象：`config.py` 里创建一个实例，其他模块 `from config import settings`。类单例适合必须延迟初始化、或要兼容旧接口的情况。单例会把依赖藏起来，单测时优先允许注入替身，避免全局状态互相污染。

**创建型怎么选：**


| 你卡在哪          | 优先想到 |
| ------------- | ---- |
| 不知道该 new 哪个子类 | 工厂方法 |
| 要一整套配套对象      | 抽象工厂 |
| 对象很大，要分步组装    | 建造者  |
| 创建贵，已有样板可复制   | 原型   |
| 全局只能有一份       | 单例   |


---

## 2. 结构型：对象怎么拼

结构型关心的是：**接口怎么对齐，职责怎么叠加，复杂系统怎么对外收口。**

四个“包一层”最容易混：适配器、装饰、代理、外观。先记差别，再记其余三个。


| 模式  | 包的目的         | 接口变不变      | 层数     |
| --- | ------------ | ---------- | ------ |
| 适配器 | 让不兼容的接口能一起工作 | 变成调用方要的接口  | 通常一层   |
| 装饰  | 动态增加职责       | 保持原接口      | 可以多层叠加 |
| 代理  | 控制访问         | 保持原接口      | 通常一层   |
| 外观  | 简化一组子系统      | 提供一个新的高层接口 | 对外一个入口 |


### 2.1 适配器 Adapter

**意图：** 把一个类的接口转换成客户期望的另一个接口，让原本不能一起工作的类可以协作。

**场景：** 旧系统、第三方 SDK、历史接口和新代码对不上。例如旧支付返回 XML，新订单服务要统一的 `PayResult`。

**角色：** Target 是调用方要的接口；Adaptee 是已有实现；Adapter 做转换。

**记忆：** 适配器 = 转接头。重点是接口转换。

**关系：** 装饰保持接口并加职责；代理保持接口并控制访问；适配器改接口。外观提供新接口，但它面向的是整个子系统。

**Demo 设计：旧支付 SDK 接入新订单接口**

新订单服务只认 `PaymentGateway.pay() -> PayResult`。旧 SDK 仍收 XML、回 XML。适配器负责组包、调用、拆包，订单代码不用改。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Target | `PaymentGateway` |
| Adaptee | `OldPaySdk` |
| Adapter | `OldPayAdapter` |
| 客户端 | 订单服务，只调用 `pay()` |

```text
OrderService → PaymentGateway.pay()
                    └─ OldPayAdapter
                          └─ OldPaySdk.execute(xml) → xml
```

```python
from abc import ABC, abstractmethod


class PayResult:
    def __init__(self, ok: bool, trade_no: str) -> None:
        self.ok = ok
        self.trade_no = trade_no

    def __repr__(self) -> str:
        return f"PayResult(ok={self.ok}, trade_no={self.trade_no})"


class OldPaySdk:
    def execute(self, xml: str) -> str:
        print(f"old sdk recv: {xml}")
        return "<result><code>0</code><id>T100</id></result>"


class PaymentGateway(ABC):
    @abstractmethod
    def pay(self, order_id: str, amount: int) -> PayResult:
        pass


class OldPayAdapter(PaymentGateway):
    def __init__(self, sdk: OldPaySdk) -> None:
        self.sdk = sdk

    def pay(self, order_id: str, amount: int) -> PayResult:
        xml = f"<pay><order>{order_id}</order><amount>{amount}</amount></pay>"
        raw = self.sdk.execute(xml)
        ok = "<code>0</code>" in raw
        trade_no = raw.split("<id>")[1].split("</id>")[0]
        return PayResult(ok, trade_no)


gateway: PaymentGateway = OldPayAdapter(OldPaySdk())
print(gateway.pay("O1001", 99))
```

开发里，第三方 SDK、遗留系统和内部统一接口对不上时，先加适配器，业务层继续依赖自己的接口。适配器里只做转换，不要顺手塞业务规则。接口已经一致、只是想加日志或鉴权时，用装饰或代理。

### 2.2 桥接 Bridge

**意图：** 把抽象和实现分离，让它们可以独立变化。

**场景：** 一个事物有两个独立变化的维度。形状和绘制 API、消息类型和发送渠道、遥控器类型和设备品牌。

**角色：** Abstraction 持有 Implementor；两边各自扩展，靠组合连接。

**记忆：** 桥接 = 两个维度，用组合搭桥。避免“形状×颜色”这种类爆炸。

**关系：** 适配器是事后补救接口；桥接是事前把两维拆开。策略也是组合替换算法，但桥接强调结构上的两维独立。

**Demo 设计：消息类型 × 发送渠道**

告警和营销是消息类型，短信和邮件是发送渠道。两边都能单独增加，不必写出 `AlertSms`、`AlertEmail`、`PromoSms`、`PromoEmail` 这种组合类。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Implementor | `Sender` |
| 具体实现 | `SmsSender`、`EmailSender` |
| Abstraction | `Message` |
| 扩展抽象 | `AlertMessage`、`MarketingMessage` |

```text
AlertMessage ──┐
               ├─ Sender.send()
MarketingMessage ┘     ├─ SmsSender
                       └─ EmailSender
```

```python
from abc import ABC, abstractmethod


class Sender(ABC):
    @abstractmethod
    def send(self, text: str) -> None:
        pass


class SmsSender(Sender):
    def send(self, text: str) -> None:
        print(f"sms: {text}")


class EmailSender(Sender):
    def send(self, text: str) -> None:
        print(f"email: {text}")


class Message(ABC):
    def __init__(self, sender: Sender) -> None:
        self.sender = sender

    @abstractmethod
    def notify(self, user: str) -> None:
        pass


class AlertMessage(Message):
    def notify(self, user: str) -> None:
        self.sender.send(f"[ALERT] {user}")


class MarketingMessage(Message):
    def notify(self, user: str) -> None:
        self.sender.send(f"[PROMO] {user}")


AlertMessage(SmsSender()).notify("alice")
MarketingMessage(EmailSender()).notify("bob")
```

开发里，先问变化是不是两个独立维度。是，就拆成抽象和实现，用组合连接。如果只是同一行为有多种算法可切换，用策略。桥接解决类数量相乘，策略解决 if-else 选算法。

### 2.3 组合 Composite

**意图：** 把对象组成树形结构，让客户对单个对象和组合对象使用同一套接口。

**场景：** 部分-整体层次。文件系统、菜单树、组织架构、UI 控件树。

**角色：** Component 统一接口；Leaf 是叶子；Composite 持有子节点并转发操作。

**记忆：** 组合 = 树，叶子和树枝看起来一样。

**关系：** 常配迭代器遍历；访问者可以在不改节点类的情况下给树加新操作；装饰和组合都能形成链/树，但装饰强调职责叠加，组合强调层次结构。

**Demo 设计：文件夹和文件用同一套 size 接口**

统计占用空间时，调用方不关心节点是文件还是目录。目录把自己的 `size()` 转发给子节点再求和。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Component | `Node` |
| Leaf | `File` |
| Composite | `Folder` |

```text
Folder(root)
  ├─ File(a.txt)
  └─ Folder(docs)
        └─ File(b.txt)
Client 只调用 node.size()
```

```python
from abc import ABC, abstractmethod


class Node(ABC):
    @abstractmethod
    def size(self) -> int:
        pass


class File(Node):
    def __init__(self, name: str, size: int) -> None:
        self.name = name
        self._size = size

    def size(self) -> int:
        return self._size


class Folder(Node):
    def __init__(self, name: str) -> None:
        self.name = name
        self.children: list[Node] = []

    def add(self, node: Node) -> None:
        self.children.append(node)

    def size(self) -> int:
        return sum(child.size() for child in self.children)


root = Folder("root")
root.add(File("a.txt", 10))
docs = Folder("docs")
docs.add(File("b.txt", 20))
root.add(docs)
print(root.size())
```

开发里，菜单、权限树、评论楼中楼、组织架构都可以让叶子和容器实现同一接口。调用方写递归或统一遍历即可。如果节点类型稳定、但经常要加“导出 / 统计 / 校验”这类新操作，再叠加访问者。

### 2.4 装饰 Decorator

**意图：** 动态地给对象增加职责。比生成子类更灵活。

**场景：** 职责要按需叠加，且叠加顺序可能变化。Java IO 流、HTTP 中间件、日志/鉴权/缓存包装同一个服务。

**角色：** Decorator 实现与被装饰对象相同的接口，内部持有一个 Component，先做自己的事再转发。

**记忆：** 装饰 = 同接口，层层加料。

**关系：** 和代理结构很像。装饰关注增强功能；代理关注控制访问。策略替换算法；装饰叠加行为。

**Demo 设计：给用户查询服务叠加日志和缓存**

核心服务只查库。日志、缓存按需包上去，接口仍是 `get_user()`。今天要缓存，明天只要日志，都不用改原类。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Component | `UserService` |
| ConcreteComponent | `DbUserService` |
| Decorator | `UserServiceDecorator` |
| 具体装饰 | `LoggingUserService`、`CachingUserService` |

```text
Client → CachingUserService
            └─ LoggingUserService
                  └─ DbUserService
```

```python
from abc import ABC, abstractmethod


class UserService(ABC):
    @abstractmethod
    def get_user(self, user_id: str) -> dict:
        pass


class DbUserService(UserService):
    def get_user(self, user_id: str) -> dict:
        print(f"db query {user_id}")
        return {"id": user_id, "name": "alice"}


class UserServiceDecorator(UserService):
    def __init__(self, inner: UserService) -> None:
        self.inner = inner

    def get_user(self, user_id: str) -> dict:
        return self.inner.get_user(user_id)


class LoggingUserService(UserServiceDecorator):
    def get_user(self, user_id: str) -> dict:
        print(f"get_user {user_id}")
        return self.inner.get_user(user_id)


class CachingUserService(UserServiceDecorator):
    def __init__(self, inner: UserService) -> None:
        super().__init__(inner)
        self.cache: dict[str, dict] = {}

    def get_user(self, user_id: str) -> dict:
        if user_id not in self.cache:
            self.cache[user_id] = self.inner.get_user(user_id)
        return self.cache[user_id]


svc: UserService = CachingUserService(LoggingUserService(DbUserService()))
print(svc.get_user("u1"))
print(svc.get_user("u1"))
```

开发里，HTTP 中间件、IO 流、服务增强都适合装饰。每一层只做一件事，并保持原接口。如果包装的目的是鉴权、懒加载、远程转发，优先看成代理。装饰层数过多时，用清晰的组装函数把顺序写在一处。

### 2.5 外观 Facade

**意图：** 为子系统中的一组接口提供一个统一的高层接口，让子系统更容易使用。

**场景：** 调用方不该了解内部多个模块的协作顺序。一键下单、一键开机、SDK 对外只暴露少量 API。

**角色：** Facade 接收简单请求，内部按顺序调用库存、支付、物流等子系统。

**记忆：** 外观 = 前台窗口。对外简单，对内编排。

**关系：** 中介者协调的是同事对象之间的多向通信；外观主要是单向简化调用。外观常做成单例。它降低耦合，子系统内部仍可继续用其他模式。

**Demo 设计：一键下单封装库存、支付、物流**

下单页只想调用 `place_order()`。锁库存、扣款、建运单的顺序和失败处理收口在外观里。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| 子系统 | `Inventory`、`Payment`、`Shipping` |
| 外观 | `OrderFacade` |
| 客户端 | 下单接口，只调用外观 |

```text
API → OrderFacade.place_order()
         ├─ Inventory.lock()
         ├─ Payment.charge()
         └─ Shipping.create()
```

```python
class Inventory:
    def lock(self, sku: str) -> None:
        print(f"lock {sku}")


class Payment:
    def charge(self, order_id: str) -> None:
        print(f"charge {order_id}")


class Shipping:
    def create(self, order_id: str) -> None:
        print(f"ship {order_id}")


class OrderFacade:
    def __init__(self) -> None:
        self.inventory = Inventory()
        self.payment = Payment()
        self.shipping = Shipping()

    def place_order(self, order_id: str, sku: str) -> None:
        self.inventory.lock(sku)
        self.payment.charge(order_id)
        self.shipping.create(order_id)


OrderFacade().place_order("O1001", "A1")
```

开发里，给前端、开放平台、脚本任务提供少量入口时，用外观收口。外观负责编排，不把库存细节漏给调用方。子系统之间如果开始互相回调，那是中介者要解决的问题，外观保持单向调用即可。

### 2.6 享元 Flyweight

**意图：** 运用共享技术，有效支持大量细粒度对象。

**场景：** 对象数量极大，且大部分状态可共享。棋盘上的棋子、文档里的字符、地图上的图标。

**角色：** 内部状态可共享，例如棋子颜色和形状；外部状态由调用方传入，例如棋子坐标。享元工厂负责复用已有实例。

**记忆：** 享元 = 共享不变的部分。省内存。

**关系：** 常和工厂、单例、组合一起出现。和单例不同：单例是整个类一份；享元是每一种内部状态一份。

**Demo 设计：棋盘上复用同色棋子**

一盘棋有很多落子，但黑子、白子各自只需要一份内部状态。坐标是外部状态，落子时再传入。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| 享元 | `ChessPiece` |
| 享元工厂 | `PieceFactory` |
| 外部状态 | `draw(x, y)` 的坐标 |
| 内部状态 | `color`、`shape` |

```text
PieceFactory.get("黑", "子") → 同一 ChessPiece
   ├─ draw(3, 4)
   └─ draw(5, 6)
```

```python
class ChessPiece:
    def __init__(self, color: str, shape: str) -> None:
        self.color = color
        self.shape = shape

    def draw(self, x: int, y: int) -> None:
        print(f"{self.color}{self.shape} @ ({x},{y})")


class PieceFactory:
    _pool: dict[tuple[str, str], ChessPiece] = {}

    @classmethod
    def get(cls, color: str, shape: str) -> ChessPiece:
        key = (color, shape)
        if key not in cls._pool:
            cls._pool[key] = ChessPiece(color, shape)
        return cls._pool[key]


a = PieceFactory.get("黑", "子")
b = PieceFactory.get("黑", "子")
a.draw(3, 4)
b.draw(5, 6)
print(a is b, "pool =", len(PieceFactory._pool))
```

开发里，先确认对象真的很多，并且大部分字段可共享。图标缓存、字符样式、枚举配置都常见。坐标、用户 ID、临时状态必须留在外部，否则共享对象会被一次调用改脏。对象不多时，普通实例更简单。

### 2.7 代理 Proxy

**意图：** 为其他对象提供一种代理，以控制对这个对象的访问。

**场景：** 远程代理（RPC Stub）、虚拟代理（懒加载大图）、保护代理（权限校验）、缓存代理、智能引用。

**角色：** Proxy 和 RealSubject 实现同一接口；调用先到代理，代理再决定是否、何时、如何转给真实对象。

**记忆：** 代理 = 替身，先过代理这一关。

**关系：** 和装饰都是同接口包装。代理控制访问；装饰增加职责。适配器改接口。外观面对的是多个子系统。

**Demo 设计：大图懒加载**

列表页先放很多图片占位。真正 `display()` 时才加载原图，避免一进页面就把所有大图读进内存。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Subject | `Image` |
| RealSubject | `RealImage` |
| Proxy | `LazyImageProxy` |

```text
Client → LazyImageProxy.display()
              └─ 首次调用才 new RealImage(path)
```

```python
from abc import ABC, abstractmethod


class Image(ABC):
    @abstractmethod
    def display(self) -> None:
        pass


class RealImage(Image):
    def __init__(self, path: str) -> None:
        self.path = path
        print(f"load {path}")

    def display(self) -> None:
        print(f"show {self.path}")


class LazyImageProxy(Image):
    def __init__(self, path: str) -> None:
        self.path = path
        self._real: RealImage | None = None

    def display(self) -> None:
        if self._real is None:
            self._real = RealImage(self.path)
        self._real.display()


img: Image = LazyImageProxy("cover.png")
print("page opened")
img.display()
img.display()
```

开发里，懒加载、鉴权、RPC Stub、缓存穿透保护都先走代理。代理和真实对象保持同一接口，调用方无感。如果目的是叠加日志、监控、重试，用装饰更贴切。保护代理里，权限失败应直接拒绝，不要把请求漏给真实对象。

**结构型怎么选：**


| 你卡在哪     | 优先想到 |
| -------- | ---- |
| 接口对不上    | 适配器  |
| 两个维度都要扩展 | 桥接   |
| 树形部分-整体  | 组合   |
| 功能要动态叠加  | 装饰   |
| 子系统太复杂   | 外观   |
| 对象太多太碎   | 享元   |
| 访问前要加控制  | 代理   |


---

## 3. 行为型：对象怎么协作

行为型关心的是：**请求谁来处理、算法谁来替换、状态谁来切换、多个对象如何通信。**

### 3.1 责任链 Chain of Responsibility

**意图：** 让多个对象都有机会处理请求，把这些对象连成链，沿链传递，直到有对象处理它。

**场景：** 审批按金额逐级上报；Servlet Filter、网关中间件、日志级别处理。

**角色：** Handler 持有下一个处理者；能处理就处理，否则向后传。

**记忆：** 责任链 = 击鼓传花，传到能接的人。

**关系：** 装饰和责任链都能形成链条。装饰通常每层都执行并转发；责任链可以在某一环中断。命令可以把请求对象沿链传递。

**Demo 设计：按金额逐级审批**

1000 以内组长批，10000 以内经理批，再往上总监批。提交人只把单据交给链头，不必自己写一长串金额判断。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Handler | `Approver` |
| 具体处理者 | `TeamLead`、`Manager`、`Director` |
| 客户端 | 把金额交给链头 |

```text
amount → TeamLead → Manager → Director
           ≤1000     ≤10000    其余
```

```python
from abc import ABC, abstractmethod


class Approver(ABC):
    def __init__(self) -> None:
        self._next: Approver | None = None

    def set_next(self, nxt: "Approver") -> "Approver":
        self._next = nxt
        return nxt

    def pass_on(self, amount: int) -> None:
        if self._next:
            self._next.handle(amount)
        else:
            print("rejected")

    @abstractmethod
    def handle(self, amount: int) -> None:
        pass


class TeamLead(Approver):
    def handle(self, amount: int) -> None:
        if amount <= 1000:
            print("team lead approved")
        else:
            self.pass_on(amount)


class Manager(Approver):
    def handle(self, amount: int) -> None:
        if amount <= 10000:
            print("manager approved")
        else:
            self.pass_on(amount)


class Director(Approver):
    def handle(self, amount: int) -> None:
        print("director approved")


lead = TeamLead()
lead.set_next(Manager()).set_next(Director())
lead.handle(800)
lead.handle(8000)
lead.handle(20000)
```

开发里，审批、风控规则、网关过滤都可以做成链。每一环只判断自己能不能处理。链尾要有兜底，避免请求掉地上。如果每一层都必须执行，例如日志后再鉴权再进业务，那更像装饰或中间件管道。

### 3.2 命令 Command

**意图：** 把请求封装成对象，从而支持排队、记录、撤销和重做。

**场景：** 编辑器操作、遥控器按键、任务队列、事务脚本、宏命令。

**角色：** Command 声明 `execute()`；ConcreteCommand 绑定接收者；Invoker 只负责触发命令，不关心业务细节。

**记忆：** 命令 = 把“做什么”变成对象。有了对象，才能存、才能撤。

**关系：** 撤销常配备忘录保存执行前状态。组合可以把多条命令做成宏命令。责任链可以决定哪条命令被执行。

**Demo 设计：编辑器插入文字并支持撤销**

“插入 hello”被做成命令对象。历史记录保存命令，撤销时调用 `undo()`，编辑器本身不用知道按钮是谁按的。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Command | `Command` |
| ConcreteCommand | `InsertCommand` |
| Receiver | `Editor` |
| Invoker | `History` |

```text
Button → History.run(InsertCommand)
              ├─ execute() → Editor.insert()
              └─ undo()    → Editor.delete()
```

```python
from abc import ABC, abstractmethod


class Editor:
    def __init__(self) -> None:
        self.text = ""

    def insert(self, s: str) -> None:
        self.text += s

    def delete(self, n: int) -> None:
        self.text = self.text[:-n]


class Command(ABC):
    @abstractmethod
    def execute(self) -> None:
        pass

    @abstractmethod
    def undo(self) -> None:
        pass


class InsertCommand(Command):
    def __init__(self, editor: Editor, s: str) -> None:
        self.editor = editor
        self.s = s

    def execute(self) -> None:
        self.editor.insert(self.s)

    def undo(self) -> None:
        self.editor.delete(len(self.s))


class History:
    def __init__(self) -> None:
        self.stack: list[Command] = []

    def run(self, cmd: Command) -> None:
        cmd.execute()
        self.stack.append(cmd)

    def undo(self) -> None:
        if self.stack:
            self.stack.pop().undo()


editor = Editor()
history = History()
history.run(InsertCommand(editor, "hello"))
history.run(InsertCommand(editor, " world"))
print(editor.text)
history.undo()
print(editor.text)
```

开发里，只要操作需要排队、审计、撤销、重做，就把请求收成命令对象。任务队列里存的是命令，不是散落的函数调用。复杂撤销如果会改很多内部字段，命令执行前先让接收者交出备忘录。

### 3.3 解释器 Interpreter

**意图：** 给定一种语言，定义它的文法表示，并提供解释器来解释句子。

**场景：** 规则简单、文法稳定的内部 DSL。例如权限表达式、简单查询条件、配置规则。

**角色：** 终结符表达式、非终结符表达式、上下文。每个语法规则对应一个类。

**记忆：** 解释器 = 语法树 + 逐节点求值。

**关系：** 表达式常用组合构成抽象语法树；迭代器可用来遍历；访问者可给语法树增加新操作。文法一复杂，类数量会迅速膨胀，这时更适合解析器生成器。

**Demo 设计：解释会员权限规则**

运营配置 `vip AND NOT banned`。每个语法节点自己求值，上下文提供当前用户变量。规则变了只换树，不改解释流程。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| 抽象表达式 | `Expr` |
| 终结符 | `Var` |
| 非终结符 | `And`、`Not` |
| 上下文 | `Context` |

```text
        And
       /   \
     Var    Not
    vip      |
            Var
           banned
```

```python
from abc import ABC, abstractmethod


class Context:
    def __init__(self, vars: dict) -> None:
        self.vars = vars


class Expr(ABC):
    @abstractmethod
    def interpret(self, ctx: Context) -> bool:
        pass


class Var(Expr):
    def __init__(self, name: str) -> None:
        self.name = name

    def interpret(self, ctx: Context) -> bool:
        return bool(ctx.vars[self.name])


class And(Expr):
    def __init__(self, left: Expr, right: Expr) -> None:
        self.left = left
        self.right = right

    def interpret(self, ctx: Context) -> bool:
        return self.left.interpret(ctx) and self.right.interpret(ctx)


class Not(Expr):
    def __init__(self, expr: Expr) -> None:
        self.expr = expr

    def interpret(self, ctx: Context) -> bool:
        return not self.expr.interpret(ctx)


rule = And(Var("vip"), Not(Var("banned")))
print(rule.interpret(Context({"vip": True, "banned": False})))
print(rule.interpret(Context({"vip": True, "banned": True})))
```

开发里，规则少、文法稳定时，解释器足够用，例如开关表达式、简单过滤条件。一旦出现括号优先级、函数调用、复杂查询，就改用解析器或现成规则引擎。不要为了一两条 if 去建一套语法树。

### 3.4 迭代器 Iterator

**意图：** 提供一种方法顺序访问聚合对象中的元素，同时不暴露其内部表示。

**场景：** 统一遍历数组、链表、树、自定义集合。Java `Iterator`、Python 迭代协议都是这个思路。

**角色：** Iterator 提供 `hasNext` / `next`；Aggregate 负责创建对应迭代器。

**记忆：** 迭代器 = 只负责怎么走完一圈，不关心容器内部长什么样。

**关系：** 组合结构几乎总会配迭代器。工厂方法常用来创建迭代器。访问者遍历结构时，也经常借助迭代器。

**Demo 设计：自定义书架按顺序吐出书名**

书架内部用列表存书，调用方只用 `for title in shelf`。以后改成链表或分页存储，遍历写法不用变。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Aggregate | `BookShelf` |
| Iterator | `BookShelfIterator` |
| 客户端 | `for title in shelf` |

```text
BookShelf.__iter__() → BookShelfIterator
                           ├─ __next__() 逐个返回
                           └─ 内部下标对外不可见
```

```python
class BookShelf:
    def __init__(self) -> None:
        self._books: list[str] = []

    def add(self, title: str) -> None:
        self._books.append(title)

    def __iter__(self):
        return BookShelfIterator(self._books)


class BookShelfIterator:
    def __init__(self, books: list[str]) -> None:
        self._books = books
        self._i = 0

    def __iter__(self):
        return self

    def __next__(self) -> str:
        if self._i >= len(self._books):
            raise StopIteration
        title = self._books[self._i]
        self._i += 1
        return title


shelf = BookShelf()
shelf.add("设计模式")
shelf.add("重构")
for title in shelf:
    print(title)
```

开发里，Python 直接实现 `__iter__` / `__next__` 就是迭代器。自定义容器、树的前序遍历、分页拉取都可以藏在迭代器后面。调用方不要依赖内部列表下标。需要多种遍历顺序时，让聚合对象提供多个迭代器工厂方法。

### 3.5 中介者 Mediator

**意图：** 用一个中介对象封装一系列对象交互，使对象之间不必显式互相引用。

**场景：** 聊天室、机场塔台、对话框里多个控件互相影响。对象之间如果直接互调，会变成网状依赖。

**角色：** Mediator 定义同事对象之间的通信；Colleague 只认识中介者。

**记忆：** 中介者 = 所有人只跟中间人说话。多对多变一对多。

**关系：** 观察者是一对多单向通知；中介者是多向协调。外观简化的是子系统调用入口；中介者处理的是同事之间的交互。中介者本身可能变成上帝对象，职责要收住。

**Demo 设计：聊天室转发私信**

用户之间不保存对方引用。发消息只告诉聊天室，由聊天室找到接收者并投递。加人、禁言、广播都收口在中介者。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Mediator | `ChatRoom` |
| Colleague | `User` |

```text
Alice.send("bob", "hi")
   └─ ChatRoom.send()
         └─ Bob.receive("alice", "hi")
```

```python
class ChatRoom:
    def __init__(self) -> None:
        self.users: dict[str, "User"] = {}

    def register(self, user: "User") -> None:
        self.users[user.name] = user

    def send(self, sender: str, receiver: str, msg: str) -> None:
        self.users[receiver].receive(sender, msg)


class User:
    def __init__(self, name: str, room: ChatRoom) -> None:
        self.name = name
        self.room = room
        room.register(self)

    def send(self, to: str, msg: str) -> None:
        self.room.send(self.name, to, msg)

    def receive(self, sender: str, msg: str) -> None:
        print(f"{self.name} got from {sender}: {msg}")


room = ChatRoom()
alice = User("alice", room)
bob = User("bob", room)
alice.send("bob", "hi")
bob.send("alice", "hello")
```

开发里，多个控件联动、多个服务互相通知、工作流节点互相触发时，先引入中介者。同事对象只依赖中介者接口。中介者只做协调，具体业务仍留在同事对象里，避免它膨胀成上帝类。

### 3.6 备忘录 Memento

**意图：** 在不破坏封装的前提下，捕获并保存对象的内部状态，之后可以恢复。

**场景：** 编辑器撤销、游戏存档、事务回滚前的快照。

**角色：** Originator 创建和恢复备忘录；Memento 保存状态；Caretaker 保管备忘录，但不修改里面的内容。

**记忆：** 备忘录 = 拍快照，以后按快照还原。

**关系：** 命令负责“做了什么”，备忘录负责“做之前是什么样”。两者一起实现撤销最常见。迭代器保存遍历位置，也可以看成一种轻量备忘录。

**Demo 设计：编辑器按快照撤销**

每次输入后保存一份文本快照。撤销时把快照交回编辑器恢复。历史记录只保管备忘录，不直接改编辑器内部字段。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Originator | `TextEditor` |
| Memento | `EditorMemento` |
| Caretaker | `History` |

```text
TextEditor.save() → EditorMemento → History.push()
TextEditor.restore(History.pop())
```

```python
class EditorMemento:
    def __init__(self, text: str) -> None:
        self._text = text

    def get_text(self) -> str:
        return self._text


class TextEditor:
    def __init__(self) -> None:
        self.text = ""

    def type(self, s: str) -> None:
        self.text += s

    def save(self) -> EditorMemento:
        return EditorMemento(self.text)

    def restore(self, memento: EditorMemento) -> None:
        self.text = memento.get_text()


class History:
    def __init__(self) -> None:
        self.stack: list[EditorMemento] = []

    def push(self, memento: EditorMemento) -> None:
        self.stack.append(memento)

    def pop(self) -> EditorMemento:
        return self.stack.pop()


editor = TextEditor()
history = History()
history.push(editor.save())
editor.type("hello")
history.push(editor.save())
editor.type(" world")
print(editor.text)
editor.restore(history.pop())
print(editor.text)
```

开发里，撤销、存档、失败回滚都先拍快照。备忘录对外只读，避免保管者偷偷改状态。快照很大时，只保存差量，或限制历史长度。命令记录“做了什么”，备忘录记录“当时是什么样”，两者经常一起出现。

### 3.7 观察者 Observer

**意图：** 定义一对多依赖：主题状态变化时，所有观察者都会得到通知并自动更新。

**场景：** 事件监听、消息订阅、MVC 中 Model 通知 View、订单状态变化后通知库存/短信/积分。

**角色：** Subject 维护观察者列表并 `notify()`；Observer 实现 `update()`。主题依赖观察者接口，不依赖具体观察者类。

**记忆：** 观察者 = 你变了，订阅你的人都会知道。

**关系：** 中介者用中心节点协调多方；观察者让主题广播。状态或策略对象变化后，也常用观察者通知界面。跨进程时，这个思路会演进成发布订阅和消息队列。

**Demo 设计：订单状态变化后广播给短信和库存**

订单只负责改状态并通知订阅者。短信、库存各自实现 `update()`，以后再加积分监听，也不用改订单类。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Subject | `Order` |
| Observer | `Observer` |
| 具体观察者 | `SmsNotifier`、`InventoryListener` |

```text
Order.set_status("paid")
   ├─ SmsNotifier.update()
   └─ InventoryListener.update()
```

```python
from abc import ABC, abstractmethod


class Observer(ABC):
    @abstractmethod
    def update(self, order_id: str, status: str) -> None:
        pass


class Order:
    def __init__(self, order_id: str) -> None:
        self.order_id = order_id
        self.status = "created"
        self._observers: list[Observer] = []

    def attach(self, obs: Observer) -> None:
        self._observers.append(obs)

    def set_status(self, status: str) -> None:
        self.status = status
        for obs in self._observers:
            obs.update(self.order_id, status)


class SmsNotifier(Observer):
    def update(self, order_id: str, status: str) -> None:
        print(f"sms {order_id} -> {status}")


class InventoryListener(Observer):
    def update(self, order_id: str, status: str) -> None:
        print(f"inventory sync {order_id} {status}")


order = Order("O1001")
order.attach(SmsNotifier())
order.attach(InventoryListener())
order.set_status("paid")
```

开发里，领域事件、UI 刷新、缓存失效都可以让主题只发通知。观察者之间不要互相调用，否则会重新变成网状依赖。跨进程、要重试和堆积时，把同一思路换成消息队列。通知失败要隔离，避免一个观察者异常打断整条广播。

### 3.8 状态 State

**意图：** 允许对象在内部状态改变时改变它的行为，看起来像换了一个类。

**场景：** 订单从待支付到已支付再到已发货，每个状态允许的操作不同；TCP 连接、审批单、游戏角色状态。

**角色：** Context 持有当前 State；具体状态类实现该状态下的行为，并负责切换到下一状态。

**记忆：** 状态 = 现在是什么身份，就按什么规则办事。切换通常由状态自己或上下文按条件触发。

**关系：** 和策略结构几乎一样，都是把可变行为抽到独立类里。策略由调用方主动选择；状态由对象内部状态驱动切换。状态机复杂时，状态类数量会上升。

**Demo 设计：订单在不同状态下允许不同操作**

待支付时可以付款，不能发货；已支付后可以发货；已发货后两个操作都拒绝。订单对象把 `pay()`、`ship()` 委托给当前状态。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Context | `Order` |
| State | `OrderState` |
| 具体状态 | `PendingPay`、`Paid`、`Shipped` |

```text
Order.pay()/ship()
   └─ current State
         PendingPay --pay--> Paid --ship--> Shipped
```

```python
from abc import ABC, abstractmethod


class OrderState(ABC):
    @abstractmethod
    def pay(self, order: "Order") -> None:
        pass

    @abstractmethod
    def ship(self, order: "Order") -> None:
        pass


class PendingPay(OrderState):
    def pay(self, order: "Order") -> None:
        print("paid")
        order.state = Paid()

    def ship(self, order: "Order") -> None:
        print("cannot ship before pay")


class Paid(OrderState):
    def pay(self, order: "Order") -> None:
        print("already paid")

    def ship(self, order: "Order") -> None:
        print("shipped")
        order.state = Shipped()


class Shipped(OrderState):
    def pay(self, order: "Order") -> None:
        print("already shipped")

    def ship(self, order: "Order") -> None:
        print("already shipped")


class Order:
    def __init__(self) -> None:
        self.state: OrderState = PendingPay()

    def pay(self) -> None:
        self.state.pay(self)

    def ship(self) -> None:
        self.state.ship(self)


order = Order()
order.ship()
order.pay()
order.pay()
order.ship()
order.ship()
```

开发里，`if status == ...` 越堆越多时，把每个状态的行为收进独立类。切换规则放在状态类或一张显式状态表里。调用方主动挑选算法时用策略；对象自己因为内部状态换行为时用状态。

### 3.9 策略 Strategy

**意图：** 定义一系列算法，把它们分别封装起来，并且使它们可以互相替换。

**场景：** 会员价/满减/原价，不同排序，不同支付渠道，不同压缩算法。调用方按条件选择算法。

**角色：** Strategy 声明算法接口；ConcreteStrategy 实现具体算法；Context 持有策略并委托执行。

**记忆：** 策略 = 同一件事，多种做法，运行时换一种。

**关系：** 和状态结构相似，意图不同。工厂常用来创建策略对象。策略替换的是算法；模板方法固定骨架，只让子类改某些步骤。

**Demo 设计：结算时切换原价、会员价、满减**

收银台只问策略“这单应付多少”。促销规则各自封装，新增一种折扣不必改结算流程。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Strategy | `PriceStrategy` |
| 具体策略 | `OriginalPrice`、`VipPrice`、`FullReduce` |
| Context | `Checkout` |

```text
Checkout.total(price)
   └─ PriceStrategy.pay_amount()
         ├─ OriginalPrice
         ├─ VipPrice
         └─ FullReduce
```

```python
from abc import ABC, abstractmethod


class PriceStrategy(ABC):
    @abstractmethod
    def pay_amount(self, price: float) -> float:
        pass


class OriginalPrice(PriceStrategy):
    def pay_amount(self, price: float) -> float:
        return price


class VipPrice(PriceStrategy):
    def pay_amount(self, price: float) -> float:
        return round(price * 0.9, 2)


class FullReduce(PriceStrategy):
    def pay_amount(self, price: float) -> float:
        return price - 20 if price >= 100 else price


class Checkout:
    def __init__(self, strategy: PriceStrategy) -> None:
        self.strategy = strategy

    def total(self, price: float) -> float:
        return self.strategy.pay_amount(price)


print(Checkout(OriginalPrice()).total(120))
print(Checkout(VipPrice()).total(120))
print(Checkout(FullReduce()).total(120))
```

开发里，计价、路由、压缩、鉴权方案都可以做成策略，再用工厂按配置选出具体策略。策略之间应可替换，输入输出保持一致。如果变化的是流程中的某一步，而整条骨架不变，用模板方法。

### 3.10 模板方法 Template Method

**意图：** 在父类中定义算法骨架，把某些步骤延迟到子类。

**场景：** 框架生命周期、数据处理“读取-处理-写出”、饮料冲泡流程。流程稳定，局部步骤可变。

**角色：** AbstractClass 实现模板方法和默认步骤；ConcreteClass 覆盖可变步骤。钩子方法允许子类决定某步是否执行。

**记忆：** 模板方法 = 好莱坞原则：别调用我们，我们会调用你。父类掌握流程。

**关系：** 工厂方法常常就是模板方法里的一个创建步骤。策略用组合替换整个算法；模板方法用继承改部分步骤。

**Demo 设计：数据处理固定走读取、处理、写出**

CSV 任务和 API 任务的读取、写出不同，但流程都是 `read → process → write`。父类锁住顺序，子类只填差异步骤。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| AbstractClass | `DataJob` |
| 模板方法 | `DataJob.run()` |
| ConcreteClass | `CsvJob`、`ApiJob` |
| 钩子 | `hook_metrics()` |

```text
DataJob.run()
   ├─ read()      ← 子类实现
   ├─ process()   ← 父类默认，可覆盖
   ├─ write()     ← 子类实现
   └─ hook_metrics()
```

```python
from abc import ABC, abstractmethod


class DataJob(ABC):
    def run(self) -> None:
        raw = self.read()
        data = self.process(raw)
        self.write(data)
        if self.hook_metrics():
            print("metrics reported")

    @abstractmethod
    def read(self) -> str:
        pass

    def process(self, raw: str) -> str:
        return raw.strip()

    @abstractmethod
    def write(self, data: str) -> None:
        pass

    def hook_metrics(self) -> bool:
        return True


class CsvJob(DataJob):
    def read(self) -> str:
        return " a,b "

    def write(self, data: str) -> None:
        print(f"csv: {data}")


class ApiJob(DataJob):
    def read(self) -> str:
        return '{"ok": true}'

    def write(self, data: str) -> None:
        print(f"api: {data}")

    def hook_metrics(self) -> bool:
        return False


CsvJob().run()
ApiJob().run()
```

开发里，导入导出、测试夹具、框架生命周期都适合模板方法。父类方法不要被子类随便改顺序。步骤差异很大、还要运行时替换整套算法时，改用策略加组合。

### 3.11 访问者 Visitor

**意图：** 表示一个作用于某对象结构中各元素的操作，在不改变元素类的前提下定义新操作。

**场景：** 对象结构稳定，操作经常增加。编译器对 AST 做类型检查、代码生成、打印；报表对同一批节点做导出、统计、校验。

**角色：** Visitor 为每种元素声明 `visit`；元素接受访问者并回调 `visit(this)`，这叫双重分派。

**记忆：** 访问者 = 数据结构不动，把新操作从外面加进去。

**关系：** 常访问组合树。解释器处理语法树时，也可以把不同处理做成不同访问者。新增一种元素类型时，所有访问者都要改，所以它适合“元素种类稳定、操作经常变”的情况。

**Demo 设计：同一棵文件树分别做统计和打印**

文件和目录结构很少变，但报表要不断加“算总大小”“打印目录”。节点只负责 `accept()`，新操作写成新的 Visitor。

| GoF 角色 | Demo 中的名字 |
| --- | --- |
| Element | `Node`、`File`、`Folder` |
| Visitor | `Visitor` |
| 具体访问者 | `SizeVisitor`、`PrintVisitor` |

```text
Folder.accept(visitor)
   ├─ visitor.visit_folder()
   └─ child.accept(visitor)
         └─ visitor.visit_file()
```

```python
from abc import ABC, abstractmethod


class Visitor(ABC):
    @abstractmethod
    def visit_file(self, file: "File") -> None:
        pass

    @abstractmethod
    def visit_folder(self, folder: "Folder") -> None:
        pass


class Node(ABC):
    @abstractmethod
    def accept(self, visitor: Visitor) -> None:
        pass


class File(Node):
    def __init__(self, name: str, size: int) -> None:
        self.name = name
        self.size = size

    def accept(self, visitor: Visitor) -> None:
        visitor.visit_file(self)


class Folder(Node):
    def __init__(self, name: str) -> None:
        self.name = name
        self.children: list[Node] = []

    def add(self, node: Node) -> None:
        self.children.append(node)

    def accept(self, visitor: Visitor) -> None:
        visitor.visit_folder(self)
        for child in self.children:
            child.accept(visitor)


class SizeVisitor(Visitor):
    def __init__(self) -> None:
        self.total = 0

    def visit_file(self, file: File) -> None:
        self.total += file.size

    def visit_folder(self, folder: Folder) -> None:
        pass


class PrintVisitor(Visitor):
    def visit_file(self, file: File) -> None:
        print(f"file {file.name}")

    def visit_folder(self, folder: Folder) -> None:
        print(f"folder {folder.name}")


root = Folder("root")
root.add(File("a.txt", 10))
docs = Folder("docs")
docs.add(File("b.txt", 20))
root.add(docs)

size_visitor = SizeVisitor()
root.accept(size_visitor)
print("total =", size_visitor.total)
root.accept(PrintVisitor())
```

开发里，AST、报表节点、权限树这类结构稳定的模型适合访问者。新增导出、校验、统计时只加 Visitor。如果节点类型经常增加，访问者接口会跟着改，这时把操作留在节点类里更简单。

**行为型怎么选：**


| 你卡在哪            | 优先想到 |
| --------------- | ---- |
| 请求要经过多级处理       | 责任链  |
| 操作要记录、排队、撤销     | 命令   |
| 有一套简单语法要执行      | 解释器  |
| 要统一遍历，又不想暴露内部结构 | 迭代器  |
| 多个对象互相调用太乱      | 中介者  |
| 要保存现场并恢复        | 备忘录  |
| 一处变化，多处跟着更新     | 观察者  |
| 行为随内部状态切换       | 状态   |
| 同一目标有多种算法       | 策略   |
| 流程固定，步骤局部可变     | 模板方法 |
| 结构稳定，操作经常新增     | 访问者  |


---

## 4. 模式之间的关系，方便串起来记

面试里“这两个模式有什么区别/联系”比单独背定义更常见。按家族记：

### 4.1 创建家族

```text
简单工厂（非 GoF）──产品少、逻辑集中
        │
        ▼
   工厂方法 ──一种产品，多个工厂
        │
        ▼
   抽象工厂 ──一套产品，多个工厂
        │
建造者 ──分步组装一个复杂对象
原型   ──复制已有对象
单例   ──控制实例数量
```

- 工厂方法、抽象工厂、建造者都在隐藏 `new`。
- 抽象工厂里的每个创建方法，都可以看成工厂方法。
- 工厂和建造者经常返回单例或原型。

### 4.2 包装家族

```text
适配器：改接口
装饰：  加职责，接口不变，可叠加
代理：  控访问，接口不变
外观：  收口子系统，给新的简单接口
桥接：  抽象和实现拆成两维
```

记忆顺序：**先问接口要不要变，再问包装是为了增强、控制，还是简化。**

### 4.3 替换算法 / 切换行为

```text
策略：调用方选择算法，算法之间平等
状态：内部状态驱动行为，状态之间会迁移
模板方法：继承体系里固定流程，子类改步骤
```

策略和状态的类图几乎一样，答题时一定要落到“谁决定切换”。

### 4.4 通信与解耦

```text
观察者：一对多广播
中介者：多对多改成通过中心节点
责任链：一对一沿链传递
外观：  调用方只面对一个入口
```

### 4.5 经常一起出现的组合


| 组合            | 为什么一起用               |
| ------------- | -------------------- |
| 命令 + 备忘录      | 命令记录操作，备忘录保存可恢复状态    |
| 组合 + 迭代器      | 树要能被统一遍历             |
| 组合 + 访问者      | 树结构稳定，操作要不断新增        |
| 抽象工厂 + 单例     | 一套产品族的工厂通常只需一份       |
| 策略 + 工厂       | 工厂按条件创建具体策略          |
| 装饰 + 责任链 / 代理 | 中间件既可能层层增强，也可能中途拦截   |
| 观察者 + MVC     | Model 变化后通知多个 View   |
| 模板方法 + 工厂方法   | 流程固定，其中“创建对象”这一步留给子类 |


---

## 5. 易混对比，面试优先背这些

### 5.1 工厂方法 vs 抽象工厂 vs 建造者


| 对比项  | 工厂方法    | 抽象工厂          | 建造者            |
| ---- | ------- | ------------- | -------------- |
| 产物   | 一个产品    | 一族相关产品        | 一个复杂产品         |
| 关注点  | 创建哪一种   | 创建哪一套         | 按什么步骤组装        |
| 扩展方式 | 加产品就加工厂 | 加产品族容易，加产品等级难 | 加一种表示就加一个具体建造者 |


### 5.2 适配器 vs 装饰 vs 代理 vs 外观


| 对比项  | 适配器    | 装饰    | 代理    | 外观      |
| ---- | ------ | ----- | ----- | ------- |
| 目的   | 兼容旧接口  | 增强功能  | 控制访问  | 简化调用    |
| 接口   | 转换成新接口 | 保持原接口 | 保持原接口 | 提供高层新接口 |
| 对象数量 | 通常包一个  | 可包多层  | 通常包一个 | 面对多个子系统 |


### 5.3 策略 vs 状态 vs 模板方法


| 对比项    | 策略            | 状态       | 模板方法       |
| ------ | ------------- | -------- | ---------- |
| 变化点    | 算法            | 状态对应的行为  | 流程中的某些步骤   |
| 复用方式   | 组合            | 组合       | 继承         |
| 谁决定用哪个 | 调用方 / 上下文主动选择 | 状态迁移自动切换 | 父类骨架决定调用顺序 |


### 5.4 观察者 vs 中介者 vs 责任链


| 对比项    | 观察者      | 中介者      | 责任链       |
| ------ | -------- | -------- | --------- |
| 通信形状   | 一对多      | 多对多经中心转发 | 一对一传递     |
| 发送方知道谁 | 只知道观察者接口 | 只知道中介者   | 只知道下一任    |
| 典型结果   | 大家都收到通知  | 中介者决定谁响应 | 某一环处理或继续传 |


### 5.5 桥接 vs 策略

两者都用组合把变化隔离出去。桥接解决的是**结构上的两个独立维度**；策略解决的是**同一行为的多种算法**。看到“形状和渲染”“消息类型和发送渠道”，优先桥接；看到“满减和折扣可切换”，优先策略。

---

## 6. 面试口述模板

每个模式按四句话答，不容易漏：

1. **它是什么：** 一句话意图。
2. **什么时候用：** 一个具体场景。
3. **怎么协作：** 两三个核心角色。
4. **和谁容易混：** 一个对比。

示例，观察者：

> 观察者定义一对多依赖，主题变化后通知所有订阅者。订单支付成功后，库存、短信、积分都要反应，就可以让订单只发通知。主题维护观察者列表，观察者实现更新接口。它和中介者的差别是：观察者是广播，中介者是多方交互都经过中心节点。

示例，装饰和代理：

> 两者都保持原接口并包装对象。装饰用来叠加职责，比如给服务加上日志和缓存；代理用来控制访问，比如鉴权、懒加载、远程调用。

---

## 7. 收束：按问题检索


| 面试官的问题           | 你先抛出的模式      |
| ---------------- | ------------ |
| 如何避免到处 `new` 具体类 | 工厂方法 / 抽象工厂  |
| 复杂对象参数太多         | 建造者          |
| 全局只要一份           | 单例           |
| 旧接口接不进新系统        | 适配器          |
| 继承层次爆炸           | 桥接 / 装饰 / 策略 |
| 树形结构统一处理         | 组合           |
| 不想改原类又要加功能       | 装饰           |
| 子系统调用太繁琐         | 外观           |
| 大量相似小对象占内存       | 享元           |
| 访问前要鉴权或懒加载       | 代理           |
| 审批或过滤要一级级传       | 责任链          |
| 要撤销重做            | 命令 + 备忘录     |
| 集合遍历不想暴露内部结构     | 迭代器          |
| 对象互相引用成网         | 中介者          |
| 一处改、多处刷新         | 观察者          |
| if-else 状态判断越来越多 | 状态           |
| if-else 算法分支越来越多 | 策略           |
| 流程固定、细节不同        | 模板方法         |
| 类结构稳定，但操作老要加     | 访问者          |


先记住分类和总表，再记住五组易混对比，最后用“意图 + 场景 + 角色 + 对比”口述。每个模式后面的 Python Demo 用来把角色和调用顺序落到代码上。23 种模式就能在面试和实际开发里被快速检索出来。
