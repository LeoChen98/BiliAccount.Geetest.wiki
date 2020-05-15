## 公开方法
方法名|返回类型|描述
---|----|--
[Run](#Run)|void|启动代理

## 公开属性
属性名|类型|描述
---|--|--
Instance|[Proxy](#)|代理单例实例
IsRuning|bool|指示代理是否正在运行
Port|int|代理端口

## 私有方法
方法名|返回类型|描述
---|----|--
[GetFirstAvailablePort](#GetFirstAvailablePort)|int|获取第一个可用的端口号
[PortIsAvailable](#PortIsAvailable)|bool|检查指定端口是否已用
[PortIsUsed](#PortIsUsed)|IList|获取操作系统已用的端口号
[OnRequest](#OnRequest)|Task|处理请求过程
[OnResponse](#OnResponse)|Task|处理返回过程

## 构造函数
### Proxy()
#### 原型
```C#
private Proxy()
```

## 公开方法
### Run
#### 原型
```C#
public void Run()
```

## 私有方法
### GetFirstAvailablePort
#### 原型
```C#
private static int GetFirstAvailablePort(int BEGIN_PORT = 8000, int MAX_PORT = 10000)
```

#### 参数
参数名|类型|描述
---|--|--
BEGIN_PORT|int|开始端口
MAX_PORT|int|结束端口

#### 返回值
int
可用端口

### PortIsAvailable
#### 原型
```C#
private static bool PortIsAvailable(int port)
```

#### 参数
参数名|类型|描述
---|--|--
port|int|要检测的端口

#### 返回值
bool
是否可用

### PortIsUsed
#### 原型
```C#
private static IList PortIsUsed()
```

#### 返回值
IList
当前已用的端口

### OnRequest
#### 原型
```C#
private Task OnRequest(object sender, SessionEventArgs e)
```

#### 参数
参数名|类型|描述
---|--|--
sender|object|事件发起者实例
e|SessionEventArgs|传参

#### 返回值
Task
异步任务实例

### OnResponse
#### 原型
```C#
private async Task OnResponse(object sender, SessionEventArgs e)
```

#### 参数
参数名|类型|描述
---|--|--
sender|object|事件发起者实例
e|SessionEventArgs|传参

#### 返回值
Task
异步任务实例


