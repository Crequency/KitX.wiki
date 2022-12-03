[<< 返回主页](https://github.com/Crequency/KitX/wiki/0.-%E4%B8%BB%E9%A1%B5)

# 项目架构

clone 源代码并构建之后, 你会发现这些文件夹, 以下是这些文件夹与他们相对应的内容, `()` 内为对应的内容

```Tree
+---.github (GitHub 平台相关)
|   +---ISSUE_TEMPLATE (Issue 的模板)
|   \---workflows (工作流, 存放 GitHub 的 CI 流程)
+---.gitlab (GitLab 平台相关)
|   +---issue_templates (Issue 的模板)
|   \---merge_request_templates (Merge Request 的模板)
+---KitX Build (存放构建产物)
|   +---Contracts (存放 KitX Contracts 构建产物)
|   |   \---CSharp (存放 KitX.Contract.CSharp 构建产物)
|   +---Dashboard (存放 KitX.Dashboard 构建产物)
|   +---Dashboard Helper (存放 KitX.Dashboard.Helper 构建产物)
|   +---File Format Helper (存放 KitX File Format Helper 构建产物)
|   |   \---KXP (存放 KitX.KXP.Helper 构建产物)
|   +---Installer (存放 KitX Installer 构建产物)
|   |   \---Windows (存放适用于 Windows 平台的 Installer 构建产物)
|   |       \---.NET Framework (存放使用 .NET Framework 框架构建的适用于 Windows 平台的 Installer 构建产物)
|   +---Loaders (存放 KitX Loaders 构建产物)
|   |   +---MSVC.Windows (存放适用于 MSVC.Windows 的 Loader 的构建产物)
|   |   +---Winform.Core (存放适用于使用 .NET Core Winform 的插件的 Loader 的构建产物)
|   |   +---Winform.Framework (存放适用于使用 .NET Framework Winform 的插件的 Loader 的构建产物)
|   |   +---WPF.Core (存放适用于使用 .NET Core WPF 的插件的 Loader 的构建产物)
|   |   \---WPF.Framework (存放适用于使用 .NET Framework WPF 的插件的 Loader 的构建产物)
|   +---Plugins (存放 KitX Plugins 构建产物)
|   |   +---TestPlugin.WPF.Core (存放使用 .NET WPF Core 的 TestPlugin 的构建产物)
|   |   \---TestPlugin.WPF.Framework (存放使用 .NET Framework WPF 的 TestPlugin 的构建产物)
|   +---Rules (存放 KitX Rules 构建产物)
|   |   \---Web.Rules (存放 KitX.Web.Rules 构建产物)
+---KitX Contracts (协议, 指 Plugin 和 Loader 之间的协议, 一些接口什么的, 是 Loader 和 Plugin 所共有的库)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---KitX.Contract.CSharp (适用于 C# 语言的插件协议)
|   \---KitX.Contract.Java (适用于 Java 语言的插件协议)
+---KitX Dashboard (仪表盘, 整个项目的核心, 调度器)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---Assets (资源文件夹, 一些图标, 第三方声明等)
|   +---Commands (命令, MVVM 框架)
|   +---Converters (转换器)
|   +---Data (数据, 包括配置文件抽象类等)
|   +---Languages (语言, 包含官方的语言文件, 国际化)
|   +---Models (模型, MVVM 框架)
|   +---Names (名称, 名称库)
|   +---Properties (项目属性目录)
|   |   \---PublishProfiles (发布配置文件)
|   +---Services (服务, 包括网络服务, 设备服务等等较为核心的代码)
|   +---ViewModels (MVVM 框架, 窗体的 ViewModel 也在该目录下)
|   |   \---Pages (页面的)
|   |       \---Controls (控件的)
|   \---Views (界面代码, 窗体的 View 也在该目录下)
|       \---Pages (页面)
|           \---Controls (控件)
+---KitX Dashboard Helper (仪表盘帮助库)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---KitX.Assets (资产库, 包含一些长期不会变化的资源, 例如图片什么的, 拆分的目的是增量更新)
|   +---KitX.Fonts (字体库, 目前 KitX 使用了两种字体, 高达 50 MB, 所以进行拆分方便增量更新)
|   \---KitX.Updater (更新程序, 是一个单独的程序, 用于完成更新的最后一步 -> 替换旧文件)
+---KitX Docs (KitX 文档仓库)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---en-us
|   +---ja-jp
|   +---zh-cn
|   |   \---struct
|   \---zh-cnt
+---KitX File Format Helper (KitX 自定义文件格式库)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   \---KitX.KXP.Helper (.kxp 格式文件编解码库, .kxp 是用于进行插件封装的文件格式, 有利于服务器存储与分发)
+---KitX Installer (KitX 安装包项目们)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---Installer for Linux (适用于 Linux 平台)
|   \---Installer for Windows (使用于 Windows 平台)
|       +---KitX Installer for Windows in .NET Framework (使用 .NET Framework Winform 框架制作的版本)
|       |   \---Properties
|       \---KitX Installer for Windows in Win32 (使用 MSVC 直接调用 Win32 绘图的版本, 已放弃)
+---KitX Loaders
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---KitX.Loader.MSVC.Windows (适用于 MSVC 插件的加载器)
|   +---KitX.Loader.Python (适用于 Python 插件的加载器)
|   +---KitX.Loader.Winform.Core (适用于 .NET Core Winform 插件的加载器)
|   +---KitX.Loader.Winform.Framework (适用于 .NET Framework Winform 插件的加载器)
|   |   \---Properties
|   +---KitX.Loader.WPF.Core (适用于 .NET Core WPF 插件的加载器)
|   |   \---Properties
|   \---KitX.Loader.WPF.Framework (适用于 .NET Framework WPF 插件的加载器)
|       \---Properties
+---KitX Mobile (KitX 移动端, 使用 Flutter 框架制作)
|   +---.github
|   |   +---ISSUE_TEMPLATE
|   |   \---workflows
|   +---.gitlab
|   |   +---issue_templates
|   |   \---merge_request_templates
|   \---kitx_mobile
|       +---assets
|       +---lib
|       |   +---pages
|       |   |   \---test_pages
|       |   +---rules
|       |   +---services
|       |   \---utils
|       \---test
+---KitX Plugins (KitX 官方插件)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---TestPlugin.WPF.Core (.NET Core WPF 的测试插件)
|   |   +---Assets
|   |   |   \---Descr
|   \---TestPlugin.WPF.Winform (.NET Winform WPF 的测试插件)
|       \---Properties
+---KitX Publish (存放发布版本 KitX 的目录)
+---KitX Rules (定义 KitX 相关规则的目录)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   \---KitX.Web.Rules (KitX 网络通信相关规则)
|       +---Command
+---KitX Test (单元测试项目目录)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---KitX Contracts
|   |   \---KitX.Contract.CSharp.Test
|   +---KitX File Format Helper
|   |   \---KitX.KXP.Helper.Test
|   \---KitX Rules
|       \---KitX.Web.Rules.Test
+---KitX Tools (KitX 开发工具, 以后会是 SDK 的一部分)
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---KitX.Connector (连接工具, 用于进行网络连接诊断)
|   +---KitX.Dashboard.VisualEffectsTest (视觉效果测试项目, 在此处测试一些视觉效果)
|   +---KitX.Device.Simulator (设备模拟器, 使用该工具在 UDP 组播中发送 UDP 包, 用来模拟一个设备的存在)
|   +---KitX.KXP.Tool (.kxp 格式文件打包工具)
|   +---KitX.SameTime.Start (同时启动 KitX Dashboard 的工具)
|   \---KitX.Struct.Producer (生成 LoaderStruct.json 与 PluginStruct.json 的工具)
+---KitX Website (KitX 网站项目, 使用 Blazor 框架 Server 模式开发)
|   +---.config
|   +---.github
|   |   \---ISSUE_TEMPLATE
|   +---Data (数据)
|   +---i18ntext (国际化)
|   +---Pages (UI)
|   +---Properties
|   |   \---PublishProfiles
|   +---Shared (共享组件)
|   \---wwwroot (基础资源)
|       +---css
|       +---fontawesome
|       \---js
```

