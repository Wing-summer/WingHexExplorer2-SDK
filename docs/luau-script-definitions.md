# Luau 定义文件 / Luau definition files

SDK 23 将普通插件的宿主注册集中到 `onRegisterHostService`。宿主在 `init` 成功后调用一次，回调结束后再安装各项贡献。每次 `subscribe` 合并事件位，添加方法保留调用顺序。注册器仅在回调期间有效。无主窗口时仍可订阅事件。

In SDK 23 the host calls `onRegisterHostService` once after an ordinary plugin initializes. It installs the contributions after the callback returns. Each `subscribe` call adds event flags, and each add method preserves insertion order. The registrar is valid only during this call. Event subscriptions also work without a main window.

注册方法以 `Q_REQUIRED_RESULT bool` 返回结果。宿主在登记前清理名称和 ID 的首尾空白。返回 `false` 表示本次请求未登记，调用方负责处理被拒绝的对象。跨插件的 ID 冲突在安装界面时检查。

Registration methods return `Q_REQUIRED_RESULT bool`. The host trims names and IDs when registering contributions. A rejected request returns `false` and leaves ownership with the caller. The host checks for ID conflicts across plugins when installing the UI.

```cpp
void MyPlugin::onRegisterHostService(HostServiceRegistrar &services) {
    if (!services.subscribe(RegisteredEvent::AppReady)) {
        throw WingScriptBind::ScriptException(
            WingScriptBind::Exception::RegistrationFailed);
    }
    if (!services.uiAvailable()) {
        return;
    }
    if (!services.addRibbonToolBox(createTools()) ||
        !services.addDockWidget(createDock()) ||
        !services.setHexContextMenu(createMenu()) ||
        !services.addSettingPage(createPage()) ||
        !services.addEditorViewWidget(createViewFactory()) ||
        !services.addNumberTableItem(QStringLiteral("time_t"), formatTime)) {
        throw WingScriptBind::ScriptException(
            WingScriptBind::Exception::RegistrationFailed);
    }
}
```

普通插件和设备插件将 `onRegisterScriptObj` 更名为 `onRegisterScriptService`，继续使用同一个 `ScopeBuilder` 注册运行时接口和定义文件。

For ordinary and device plugins, rename `onRegisterScriptObj` to `onRegisterScriptService`. Use the same `ScopeBuilder` to register runtime objects and definitions.

定义文件必须在注册阶段提交；注册结束后追加文件会抛出 `RegistrationFailed`。

Submit definition files during registration; adding files after registration finishes raises `RegistrationFailed`.

```cpp
void MyPlugin::onRegisterScriptService(WingScriptBind::ScopeBuilder scope) {
    scope.addFunction("twice", [](double value) { return value * 2; });
    scope.finalizeDefinitionFile();
}
```

在插件顶层作用域完成所有注册后调用一次 `finalizeDefinitionFile()`。宿主根据签名生成函数、重载、属性、常量、类和子命名空间声明，不调用函数或读取属性。声明保存在只读内存文件中，卸载插件时自动释放。重复调用不会重复生成，生成后不能再添加成员。

Call `finalizeDefinitionFile()` on the top-level plugin scope after registering all members. The host derives declarations for functions, overloads, properties, constants, classes and nested namespaces without invoking functions or getters. The read-only file lives in memory until the plugin unloads. Repeated calls have no effect. Adding members after finalization is an error.

## 手写声明 / Manual declarations

自动生成的参数名为 `arg0`、`arg1` 等，成员名须为有效的 Luau 标识符。如需自定义参数名、精确描述无法推断的类型或处理多重继承，可将示例中的 `scope.finalizeDefinitionFile();` 换成以下调用。

Generated parameters are named `arg0`, `arg1`, and so on. Member names must be valid Luau identifiers. For custom parameter names, types that cannot be inferred, or multiple inheritance, replace `scope.finalizeDefinitionFile();` in the example with the following call.

```cpp
scope.addDefinitionFile(QStringLiteral(":/MyPlugin/script/api.d.luau"));
```

资源文件 `api.d.luau` 使用 Luau 定义语法；全局命名空间必须与插件实际 PUID 一致，例如 PUID 为 `MyPlugin`：

Use Luau declaration syntax in the resource file, matching the plugin's actual PUID rather than assuming its C++ class name:

```luau
declare MyPlugin: {
    twice: (value: number) -> number,
}
```

也可以传入可读文件的绝对路径。相同文件重复注册只加载一次；文件按注册顺序在宿主公共定义之后加载，并由语言服务提供补全、类型检查及定义定位。文件不作为脚本执行；它描述接口，不创建运行时对象。相对路径、缺失文件及不可读文件会抛出 `ScriptException`，定义语法错误通过语言服务诊断报告。

Readable absolute filesystem paths are supported as well as Qt resource paths. Duplicate files load once, in registration order after host public definitions. The language server uses them for completion, type checking and definition navigation. Definitions are never executed and do not create runtime objects. Relative, missing or unreadable files raise `ScriptException`; declaration errors are reported through language-server diagnostics.

对象树展开插件节点时复用已解析的定义，显示函数签名、独立重载及嵌套成员。类构造器返回的外部类型用于解析实例方法。未在定义中声明的运行时成员仍然显示；定义不会改变运行时注册内容。

Expanding a plugin in the object tree reuses the parsed declarations for signatures, separate overload rows and nested members. External types returned by class constructors supply instance method declarations. Runtime members without declarations remain visible; definitions do not change runtime registration.
