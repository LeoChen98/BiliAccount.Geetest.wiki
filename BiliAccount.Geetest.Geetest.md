## 公开方法
方法名|返回类型|描述
---|--|--
[StartValidate](#StartValidate)|void|开始验证（启动代理并初始化代理端口）

## 公开事件
事件名|委托类型|描述
---|--|--
OnValidate_Success|[Validate_Success_Handler](#Validate_Success_Handler)|验证成功事件

## 公开属性
属性名|类型|描述
---|--|--
Port|int|代理端口

## 公开委托
方法名|返回类型|描述
---|--|--
[Validate_Success_Handler](#Validate_Success_Handler)|void|验证成功委托

## 私有方法
方法名|返回类型|描述
---|--|--
[Call_Validate_Success](#Call_Validate_Success)|void|调起验证成功事件

## 公开方法
### StartValidate
#### 原型
```C#
public static void StartValidate()
```

## 公开委托
### Validate_Success_Handler
#### 原型
```C#
public delegate void Validate_Success_Handler(string challenge, string key, string validate);
```

#### 参数
参数名|类型|描述
---|--|--
challenge|string|challenge
key|string|key
validate|string|validate

## 私有方法
### Validate_Success_Handler
#### 原型
```C#
internal static void Call_Validate_Success(string challenge, string key, string validate)
```

#### 参数
参数名|类型|描述
---|--|--
challenge|string|challenge
key|string|key
validate|string|validate
