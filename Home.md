# 解决方案结构
项目名|备注
--|--
[BiliAccount](//github.com/LeoChen98/BiliAccount/wiki/BiliAccount)|BiliAccount类库
[BiliAccount.Geetest](//github.com/LeoChen98/BiliAccount.Geetest/wiki)|用于处理B站账号操作过程中的极验验证码的类库
[BiliAccount.Geetest.Controls](//github.com/LeoChen98/BiliAccount.Geetest.Controls/wiki)|用于处理B站账号操作过程中的极验验证码的控件和窗体类库
[BiliAccount.TestProject](//github.com/LeoChen98/BiliAccount/wiki/BiliAccount.TestProject)|测试工程
[BiliAccount.TestProject.Winforms](//github.com/LeoChen98/BiliAccount.Geetest.Controls/wiki/BiliAccount.TestProject.Winforms)|Winform测试工程
[BiliAccount.TestProject.WPF](//github.com/LeoChen98/BiliAccount.Geetest.Controls/wiki/BiliAccount.TestProject.WPF)|WPF测试工程
[BiliAccount.Core31TestProject](//github.com/LeoChen98/BiliAccount/wiki/BiliAccount.Core31TestProject)|Core3.1命令行测试工程

## 支持与依赖
框架|版本|依赖|备注
---|---|---|---
.net framework|≥4.5|[BiliAccount](//github.com/LeoChen98/BiliAccount) (≥ 2.5.0.22)<br/>[Titanium.Web.Proxy](//github.com/justcoding121/Titanium-Web-Proxy) (≥ 3.1.1301)|（无）
.net standard|≥2.0|[BiliAccount](//github.com/LeoChen98/BiliAccount) (≥ 2.5.0.22)<br/>[Titanium.Web.Proxy](//github.com/justcoding121/Titanium-Web-Proxy) (≥ 3.1.1301)<br/>[Newtonsoft.Json](//github.com/JamesNK/Newtonsoft.Json) (≥ 12.0.3)|（无）
.net core|≥3.0|[BiliAccount](//github.com/LeoChen98/BiliAccount) (≥ 2.5.0.22)<br/>[Titanium.Web.Proxy](//github.com/justcoding121/Titanium-Web-Proxy) (≥ 3.1.1301)<br/>[Newtonsoft.Json](//github.com/JamesNK/Newtonsoft.Json) (≥ 12.0.3)|（无）

## 获取与使用

[![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/BiliAccount.Geetest?color=%23004080&logo=nuget)](https://www.nuget.org/packages/BiliAccount.Geetest/)
[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/LeoChen98/BiliAccount.Geetest?include_prereleases&logo=github)](https://github.com/LeoChen98/BiliAccount.Geetest/releases/latest)

**在使用以下命令时请将`Version`节点改为上述最新版本，否则可能会有错误。**

工具|命令/代码
--|--
Package Manager|`Install-Package BiliAccount.Geetest -Version 1.0.1.1`
.NET CLI|`dotnet add package BiliAccount.Geetest --version 1.0.1.1`
PackageReference|`<PackageReference Include="BiliAccount.Geetest" Version="1.0.1.1" />`
Packet CLI|`paket add BiliAccount.Geetest --version 1.0.1.1`

# 测试
## 方案1
将解决方案启动项目设置为`BiliAccount.TestProject`，正常调试。
## 方案2
1. 生成解决方案，将`BiliAccount`项目的调试设置为`可执行文件`
2. 将启动路径设置到`$(SolutionDir)BiliAccount.TestProject\bin\Debug\BiliAccount.TestProject.exe`
3. 将生成的`net45\BiliAccount.dll`复制到`$(SolutionDir)BiliAccount.TestProject\bin\Debug\`
4. 将解决方案启动项目设置为`BiliAccount`，正常调试。