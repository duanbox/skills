# EndGods 自定义命令

对照 `Packages/com.elringus.naninovel/Runtime/Script/Compilation/Models/Command.cs`、`Docs/systemspec/story_commands.md` 和 `Assets/Game/Scripts/Story/Commands/`。当前分支采用 1.21。旧命令的 1.20 签名仅供版本历史比较。

## 声明与执行

- 在 `Game.Story.Commands` 继承 `Command`。参考 `AddItem.cs` 的 `[System.Serializable]`、`[Alias("addItem")]` 和字段 `[Alias("id"), RequiredParameter]`。脚本优先使用约定别名。无名参数按内嵌包用 `[Alias(NamelessParameterAlias)]`。
- 检查 `Assigned(p)` 再读取值，必要时校验空字符串、范围和资源键。字符串、整数、小数、布尔值分别用 `StringParameter`、`IntegerParameter`、`DecimalParameter`、`BooleanParameter`。命名参数与列表按同类已安装命令的字段类型推导。
- 同步签名为 `public override UnityEngine.Awaitable Execute(Naninovel.ExecutionContext ctx)`，按合同完成后返回 `Naninovel.Async.Completed`。异步实现参考 `StartBattle.cs`，在返回类型前加 `async`。业务层保留 UniTask。
- 在异步边界检查 `ctx.Token.ThrowIfCanceled()`。区分取消和 `ctx.Token.Completed` 的快速完成语义。跳过表现仍需保持必要状态与资源清理。
- 原生服务遵循包的初始化边界。玩法依赖通过 `CommandServices.Dependencies.cs` 的现有入口获得，如 `CommandServices.Inventory`。缺依赖时用 GameLogger 和明确失败路径。避免运行时查找服务、场景兜底或重复写入状态。

## 文本与资源

玩家可见文本、动态加载和释放参考 `Runtime/Commands/UI/ShowToastUI.cs`。用 `LocalizableTextParameter`、`Command.ILocalizable`，按需要实现 `Command.IPreloadable` 的 `Awaitable PreloadResources()` 与 `void ReleaseResources()`。静态预加载和动态值的资源生命周期分别处理。

## 验收

行为变化更新命令说明，核对别名冲突、注册、参数类型和脚本调用点。按 AGENTS.md 验证编译、导入与 Console。覆盖受影响的取消、跳过、重复进入和存读档路径。
