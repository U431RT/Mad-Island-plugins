# Mad Island Plugins / 疯狂岛插件

BepInEx 5.4.x (Mono) plugins for **Mad Island**.

**All downloads are in [Releases](../../releases). One release per plugin.**
**所有下载都在 [Releases](../../releases)，一个插件一个 Release。**

---

## Compatibility / 兼容版本

- Built and tested against **Mad Island V0.5.12.6 (Steam release build)**.
- **The beta branch is NOT supported.** The beta build differs in several APIs the plugins rely on, and was tested and found incompatible, so it was left out on purpose.
- New game updates are tracked on the **release branch**. When the release build changes, updated plugin builds are added here under new release tags; older tags stay for the previous game version.

中文：

- 本仓库的插件基于 **正式版 V0.5.12.6** 构建并测试。
- **不支持 beta 分支**：beta 版改动了一批插件所依赖的接口，实测存在不兼容问题，因此没有做适配。
- 后续游戏更新以**正式版**为准。正式版一旦变动，会按新标签发布适配后的版本；旧标签保留，对应旧游戏版本。

---

## Plugins / 插件

| Release | 插件 | What it does / 功能 |
|---|---|---|
| Four Attributes | 四维成长与闪避 | four attributes, dodge meter, endurance mitigation |
| Convenience | 方便性调整 | QoL: flag recipe, seed planting, craft range, and more |
| Gathering & Hunting | 采集与狩猎 | gather cap 5→30, drop curve, butchering |
| Enchanting Table | 附魔台 | MC-style enchants; left-click up, right-click down |
| Grid Snap & Plunder | 几何学辅助 | building grid snap, map-building retrieval |
| Universal Equip | 通用装备 | lift per-body equipment restrictions |
| Cheat Console | 作弊控制台 | single-player testing console (F8) |
| Character Template | 角色模板 | custom starting stat block |
| Skinsuit | 皮物 | wear NPCs as suits, control their bodies (grotesque; no sexual content) |
| Character Trait | 角色特质 | WC3-style primary attribute for the protagonists |

Each release carries **the compiled DLL and the matching source archive**.
每个 Release 里都有**编译好的 DLL 和对应的源码包**。

---

## Install / 安装

1. Install [BepInEx 5.4.x (x64, Mono)](https://docs.bepinex.dev/) into the game folder.
2. Download the DLL from the matching release and drop it into `BepInEx/plugins/`.
3. Launch the game once; a config file appears in `BepInEx/config/`.

1. 先装 BepInEx 5.4.x（x64 / Mono）。
2. 从对应 Release 下载 DLL，放进 `BepInEx/plugins/`。
3. 启动一次游戏，配置会生成在 `BepInEx/config/`。

**Back up `BepInEx/plugins` and `BepInEx/config` before installing.**
**安装前请备份 `BepInEx/plugins` 和 `BepInEx/config`。**

Building from source: edit `GameDir` in the archive's `Directory.Build.props`, then `dotnet build -c Release`.
从源码编译：先改包里的 `Directory.Build.props` 的 `GameDir`，再 `dotnet build -c Release`。

---

## Notes / 说明

- Single-player only. Use at your own risk. / 仅单机使用，风险自担。
- No game files and no decompiled game code are distributed here. Third-party mods are not included either.
  / 本仓库不分发游戏本体文件或反编译的游戏代码，也不包含他人模组。
- Content note: some plugins are grotesque/horror flavoured (skins, hollowed bodies) and are described as such in their own release notes. They contain no sexual content.
  / 内容说明：部分插件带猎奇/怪诞风格（皮物、空心化等），会在各自的 Release 说明里标注；不含色情内容。

## License / 许可

Source is published for reference and personal use. If you reuse code, keep the credits.
/ 源码供参考与个人使用；二次使用请保留出处。
