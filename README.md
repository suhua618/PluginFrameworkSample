# .NET Core 插件架构完整指南

## 基本插件架构概述

插件架构通常由三个主要组件组成：

1. **插件契约（共享接口）**
2. **宿主应用程序** 
3. **插件实现**

---

## 核心组件详解

### 1. 插件契约（接口定义）

这是宿主和所有插件之间的共享库。它定义了插件必须实现的契约。

```csharp
namespace PluginContract
{
    public interface ICommand
    {
        string Name { get; }
        string Description { get; }
        int Execute();
    }
}
```

**关键点：**
- 将此放在单独的类库项目中
- 宿主应用和所有插件都引用此库
- 充当宿主和插件之间的通信契约

---

### 2. 自定义 AssemblyLoadContext

这是 .NET Core 插件加载的基础。它将每个插件隔离在自己的加载上下文中。

```csharp
using System;
using System.Reflection;
using System.Runtime.Loader;

namespace PluginHost
{
    public class PluginLoadContext : AssemblyLoadContext
    {
        private readonly AssemblyDependencyResolver _resolver;

        public PluginLoadContext(string pluginPath) 
            : base(isCollectible: true)
        {
            _resolver = new AssemblyDependencyResolver(pluginPath);
        }

        protected override Assembly Load(AssemblyName assemblyName)
        {
            // 尝试使用 AssemblyDependencyResolver 解析程序集
            string assemblyPath = _resolver.ResolveAssemblyToPath(assemblyName);
            if (assemblyPath != null)
            {
                return LoadFromAssemblyPath(assemblyPath);
            }
            // 返回 null 使用默认加载行为
            return null;
        }

        protected override IntPtr LoadUnmanagedDll(string name)
        {
            // 解析非托管依赖项（如本机库）
            string unmanagedPath = _resolver.ResolveUnmanagedDllToPath(name);
            if (unmanagedPath != null)
            {
                return LoadUnmanagedDllFromPath(unmanagedPath);
            }
            return base.LoadUnmanagedDll(name);
        }
    }
}
```

**关键特性：**
- `isCollectible: true` - 允许插件被卸载
- `AssemblyDependencyResolver` - 正确解析插件依赖项
- 隔离的上下文防止版本冲突

---

### 3. 插件加载器

这个类负责动态发现和加载插件。

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Runtime.Loader;
using PluginContract;

namespace PluginHost
{
    public class PluginLoader
    {
        private readonly string _pluginDirectory;
        private readonly List<PluginLoadContext> _loadContexts = new();

        public PluginLoader(string pluginDirectory)
        {
            _pluginDirectory = pluginDirectory;
        }

        public IEnumerable<ICommand> LoadPlugins()
        {
            if (!Directory.Exists(_pluginDirectory))
            {
                Console.WriteLine($"插件目录未找到: {_pluginDirectory}");
                return Enumerable.Empty<ICommand>();
            }

            var commands = new List<ICommand>();

            // 在插件目录中查找所有 .dll 文件
            var pluginDlls = Directory.GetFiles(_pluginDirectory, "*.dll");

            foreach (var pluginDll in pluginDlls)
            {
                try
                {
                    // 为每个插件创建一个新的隔离上下文
                    var context = new PluginLoadContext(pluginDll);
                    _loadContexts.Add(context);

                    // 在隔离上下文中加载程序集
                    var assembly = context.LoadFromAssemblyPath(pluginDll);

                    // 查找所有实现 ICommand 的类型
                    var types = assembly.GetTypes()
                        .Where(t => typeof(ICommand).IsAssignableFrom(t) && !t.IsAbstract);

                    // 创建每个命令的实例
                    foreach (var type in types)
                    {
                        if (Activator.CreateInstance(type) is ICommand command)
                        {
                            commands.Add(command);
                            Console.WriteLine($"✓ 加载插件: {command.Name}");
                        }
                    }
                }
                catch (Exception ex)
                {
                    Console.WriteLine($"✗ 加载插件失败 {pluginDll}: {ex.Message}");
                }
            }

            return commands;
        }

        public void UnloadPlugins()
        {
            foreach (var context in _loadContexts)
            {
                context.Unload();
            }
            _loadContexts.Clear();
        }
    }
}
```

**关键特性：**
- 在插件目录中搜索 `.dll` 文件
- 为每个插件创建隔离的加载上下文
- 使用反射查找 `ICommand` 的实现
- 包含错误处理和插件卸载功能

---

### 4. 宿主应用程序

加载和执行插件的主应用程序。

```csharp
using System;
using System.Linq;
using PluginHost;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("=== 插件宿主应用程序 ===\n");

        // 创建插件加载器
        var loader = new PluginLoader("./plugins");

        // 加载所有可用的插件
        var commands = loader.LoadPlugins();

        if (!commands.Any())
        {
            Console.WriteLine("未找到插件！");
            return;
        }

        Console.WriteLine($"\n找到 {commands.Count()} 个插件\n");

        // 显示可用的命令
        foreach (var command in commands)
        {
            Console.WriteLine($"命令: {command.Name}");
            Console.WriteLine($"描述: {command.Description}\n");
        }

        // 执行所有插件
        Console.WriteLine("执行插件...\n");
        foreach (var command in commands)
        {
            try
            {
                int result = command.Execute();
                Console.WriteLine($"✓ {command.Name} 执行成功 (退出代码: {result})\n");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"✗ {command.Name} 执行失败: {ex.Message}\n");
            }
        }

        // 卸载插件
        loader.UnloadPlugins();
        Console.WriteLine("插件已卸载。");
    }
}
```

---

### 5. 示例插件实现

为每个插件创建单独的类库项目。

```csharp
using PluginContract;
using System;

namespace HelloPlugin
{
    public class HelloCommand : ICommand
    {
        public string Name => "Hello";
        
        public string Description => "显示一条问候消息";

        public int Execute()
        {
            Console.WriteLine("来自 Hello 插件的问候！");
            return 0;
        }
    }
}
```

---

## 项目结构

```
YourSolution/
├── PluginContract/              (共享库)
│   └── ICommand.cs
├── PluginHost/                  (宿主应用程序)
│   ├── Program.cs
│   ├── PluginLoader.cs
│   └── PluginLoadContext.cs
├── Plugins/
│   ├── HelloPlugin/             (示例插件 #1)
│   │   └── HelloCommand.cs
│   └── GoodbyePlugin/           (示例插件 #2)
│       └── GoodbyeCommand.cs
└── plugins/                     (已编译插件的输出目录)
    ├── HelloPlugin.dll
    └── GoodbyePlugin.dll
```

---

## 架构优势

| 特性 | 优势 |
|------|------|
| **隔离性** | 每个插件有自己的依赖项 |
| **版本独立性** | 不同的插件可以使用不同的库版本 |
| **热重载** | 插件可以动态加载/卸载 |
| **卸载能力** | 卸载未使用的插件以释放资源 |
| **故障隔离** | 插件崩溃不会导致宿主崩溃 |
| **可扩展性** | 添加新插件无需重新编译宿主 |

---

## 推荐的官方资源

1. **[微软官方教程](https://learn.microsoft.com/en-us/dotnet/core/tutorials/creating-app-with-plugin-support)** - 详细的分步指南
2. **[GitHub 示例 - AppWithPlugin](https://github.com/dotnet/samples/tree/main/core/extensions/AppWithPlugin)** - 完整的工作示例
3. **[Jeremy Bytes 博客](https://jeremybytes.blogspot.com/2020/01/dynamically-loading-types-in-net-core.html)** - 深入的技术解释
4. **[Makolyte 的通用加载器](https://makolyte.com/csharp-generic-plugin-loader/)** - 高级模式和边界情况

---

## 最佳实践

### ✅ 应该做的：
- 保持插件契约接口最小化和稳定
- 为每个插件使用单独的项目文件
- 在插件加载期间处理异常
- 实现适当的清理和卸载
- 对契约接口进行版本控制

### ❌ 不应该做的：
- 在宿主和插件之间共享具体实现
- 传递不在契约中的复杂类型
- 忘记处理插件依赖项解析
- 在插件加载中跳过错误处理

---

## 为什么使用 AssemblyLoadContext？

- **隔离和依赖管理：** 插件可以有自己的依赖项，即使存在冲突的版本，也不会干扰宿主或其他插件。
- **卸载：** 可以在不再需要插件程序集时卸载它们，释放资源，就像旧 .NET Framework 中的 AppDomains 一样。

---

## 关键要点总结

- 契约接口必须存在于宿主和所有插件都引用的共享程序集中
- 使用 `AssemblyDependencyResolver` 以正确解析子依赖项
- 在自定义加载上下文上使用 `isCollectible: true` 以启用卸载
- 始终释放对插件类型的引用以允许 GC 卸载它们
- 每个插件在自己的隔离上下文中运行，以获得最大的可靠性

---

## 参考链接

- [natemcmaster/DotNetCorePlugins](https://github.com/natemcmaster/DotNetCorePlugins) - 成熟的 NuGet 包
- [PluginCore](https://yiyungent.github.io/PluginCore/) - 轻量级 ASP.NET Core 插件框架
- [dynamic-plugins GitHub 主题](https://github.com/topics/dynamic-plugins) - 更多项目和实现

---

*生成日期: 2026-02-28*
*适用于 .NET Core 和 .NET 5+ 应用程序*