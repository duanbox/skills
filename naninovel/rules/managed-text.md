# Naninovel Managed Text

Keep English and Chinese localization in Naninovel. Story text uses the script localization workflow. UI and data store keys in their owning assets. Avoid a second I2 pipeline. Project policy lives in `Docs/rules/rules_tech_stack.md`.

## Resolve the document and key

Use `Runtime/ManagedText/TextManagerExtensions.cs` from the installed package. The owner loads the required document with `await manager.DocumentLoader.Load(path, holder)` and releases it with `manager.DocumentLoader.Release(path, holder)` using the same holder. Follow the lifecycle of `EndGodsSettingsMenu.cs`. Read `manager.GetRecordValue(key, documentPath)` or `manager.TryGetRecord(key, documentPath, out var record)`. Preserve explicit handling of a missing service, document or key. Resolve item names and descriptions separately.

Apply `await localizationManager.SelectLocale(locale)`. Manually bound UI must refresh on `OnLocaleChanged` and unsubscribe when released. An existing GameObject can wire ManagedTextProvider fields `Document`, `Key`, `Default Value` and `On Value Changed`. Static fields can use `[ManagedText("MyCategory")]`. For a script constant, put `t_WelcomeMessage` in the `Script` document and use `{t_WelcomeMessage}` on a generic text line. Preserve the actual key and case. Verify language switching, fallback and visible text for the affected owner.

## Naming Conventions

### UI Text
```
UI_[ScreenName]_[Element]
Examples:
- UI_Inventory_Title
- UI_Map_NodeSelected
- UI_Combat_AttackButton
```

### Data Text
```
[Category]_[ItemName]_[Field]
Examples:
- Item_IronCaltrop_Name
- Item_IronCaltrop_Desc
- Character_Nuwa_Name
- Skill_FlameStrike_Name
```

### System Messages
```
System_[Context]_[Message]
Examples:
- System_Save_Success
- System_Error_InvalidData
```
