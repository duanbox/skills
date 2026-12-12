# EndGods 剧本与系统交接

适用当前内嵌 Naninovel 1.21。脚本命令参数见 `Packages/com.elringus.naninovel/Runtime/Commands/` 对应实现。角色 ID、脚本路径和资源键保留原有大小写，嵌套使用四个空格。分支跳转不替代项目状态机。

## 对白与等待

普通对白用 `XiHe: 你好。` 或裸旁白。通用文本由 `GenericLineCompiler` 处理，通常在末段等待输入。句中等待可用 `[-]`，独立等待用 `@wait i`，需要直接进入选项时可用 `[>]`。显式 `@print` 只用于确实需要特定参数的情形。区分命令等待（`wait`、`WaitByDefault`）与玩家输入（`waitInput`、打印机 `AutoWait`）。矿洞战前曾因连续显式打印而跳读，验收要检查实际节奏。

命令单独成行或用合法的方括号内联形式。保留静态本地化 ID，不手工批量改号。纯动态行的空编号例外见 `Docs/Knowledge/naninovel_script_management.md`。显示名覆盖可用 `XiHe: 你好。[< as:"神秘人"]`，格式用 `@format <b>%TEXT%</b>` 和 `<br>`，避免已移除的命令。

## 选择、跳转与条件

内嵌包 `Branching/RequireChoice.cs` 会在连续选项链的最后一个可执行项后停轨，选中后继续。条件需可重复判定，避免所有选项均不可用。嵌套回调不混用 `goto`、`gosub` 或 `set`。同脚本用 `#Label`，跨脚本用 `Script#Label`。

```nani
接下来去哪里？[>]
@choice "去集市" goto:#Market
@choice "先问路"
    XiHe: 前面有人。
```

上例需在脚本内提供目标标签。已有 `@addChoice` 只注册选项，按原控制流保留必要的 `@stop`。不要给 `@choice` 无条件再加 `@stop`。子程序用 `@gosub #Sub` 和 `@return`。条件示例为 `@if FactionProgress("TongTian")>50`，后接 `@else if:...`，表达式值内避免裸空格。注释独占一行，以 `;` 开头。

## 轨道与系统

`@sync` 把目标轨定位到当前行并释放宿主。无限循环的后台轨要有可达的停止路径。进入剧情前核对引擎初始化与项目桥接职责。主轨入口用 `MainTrack.LoadAndPlay(path, playlistIndex)`，标签入口用 `LoadAndPlayAtLabel(path, label)`。订阅 `IScriptPlayer.OnPlay` / `OnStop` 时按 `IScriptTrack` 过滤主轨并对称解绑。选项停轨、入口跳转、脚本结束、退出清理及地图输入恢复各有不同条件。由桥接层判定交接，禁止用无条件重置引擎替代。

遇到黑屏、点击失效、重复音源时，核实真实相机层、输入触发器、绑定和有效 AudioListener。横向位置 `pos:50` 表示居中。角色和背景转场按实际资源核对，如 `@char Kohaku.Default via:CircleReveal` 和 `@back River.DropFade` 仅示意语法。BGM 停止示例为 `@stopBgm fade:1.5`。

## 导入与故障

迁移 Scenario Root、脚本路径或目录后重新导入全部脚本，防止旧 Script.Path 导致本地化资源无法加载。Windows 终端显示乱码时用 UTF-8 复读原件，核对 Console。项目 `@addItem` 参数为 `id`、`count`、`bag`。自定义表达式函数使用 `[ExpressionFunction]`。

### Command Parameters and Import-Time Errors

- Distinguish built-in Commands from project Commands before declaring an implementation missing.
- Inspect the concrete Command class for its own parameters. Do not copy a parameter from another Command.
- `@toast` (`ShowToastUI`) accepts its defined text/appearance/time parameters and does not accept `wait`; `@back ... wait!` being valid does not make `wait` universal.
- `unsupported parameter` and other parse errors occur during import, not normal runtime playback. A build may therefore appear healthy while stale imported Script assets hide errors.
- After broad syntax or Command-parameter changes, run `Tools/EndGods/Naninovel/Reimport All Scripts`, then read the Unity Console. If full reimport reveals old errors, use `git blame` before attributing them to the current change.

### Map, Town, and System Handoff

- One location script presents one location event; do not chain region scripts to replace map progression.
- Town entry scripts show the town-level first impression. Keep the background switch immediate (`time:0`) and do not duplicate POI-specific description or NPC dialogue.
- Use project Commands to request state changes, and verify their aliases and parameters against `story_commands.md` and the C# implementation.
- Custom Commands resolve gameplay services through `CommandServices.Dependencies.cs`; do not scatter new runtime `ServiceLocator.Get` calls or search scene objects to conceal missing bootstrap.

### Background and Audio Incidents

- In the current configuration, `@bgm none` and `@back none` are not safe generic cleanup commands. Follow `Docs/design/audio.md` for BGM stop/restore and `rules_nani_bg.md` for background cleanup.
- Pair looped SFX with `@stopSfx`. When a sound must occur on a specific word, prefer an inline `[sfx X]` command after verifying the command and asset key.
- Preserve the single-source BGM contract. A script that temporarily owns BGM must follow the documented `@bgm`/`@stopBgm` interceptor pairing.
- If the map camera jumps when dialogue returns control, inspect stale drag/input state such as the last pointer position before adding camera cache/restore or delay workarounds.
- If an old/green background persists after returning to gameplay, inspect whether all active Naninovel background and character actors are cleaned up on mode exit; do not hide only the currently observed actor.

### Text Effects

Use Febucci tags as focused narrative emphasis, usually one or two short phrases per dialogue screen. Preserve effective existing tags unless the user asks to reduce them.

- `<wave>`: unease, dream, echo
- `<shake>`: pain, fear, anger, impact
- `<wiggle>`: supernatural perception or uncertainty
- `<bounce>`: playful or emphatic voice
- `<pend>` / `<fade>`: hypnosis, mystery, weakness, disappearance
- `<rainb>`: explicit multicolor spiritual energy
- `<decrypt>`: rare overload, ancient-device, or system-anomaly moments

Use `@char`, `@shake`, and other actor Commands for actor/camera motion; text tags only animate text. Keep long passages readable and do not wrap ordinary route or transaction instructions in effects.
