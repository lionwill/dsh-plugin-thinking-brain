# Changelog

本文件记录 `dsh-plugin-thinking-brain` 的版本变化。格式参考 Keep a Changelog，版本号遵循 SemVer。

## [0.1.2] - 2026-12-29

兼容 DSH `0.4.0-rc.1`（0.4.x 系列）。

### Changed

- `engines.dsh` 由 `>=0.2.2-rc.5 <0.4.0-0` 改为 `>=0.2.2-rc.5`：去掉上限，之后 0.4.x / 0.5.x 的小版本升级不会再因为版本闸门把插件整个禁用。
- 0.4.0 升级核对：本插件依赖的客户端接口（`ctx.modelDirectories.directoryFor()` 与 `ModelDirectory` store / `select()`、`conversation.input.right` 槽位、`hooks`/`inject`/`locale` 注入、`__ModuleLoader__.load` 注册格式、主题 token 与 `data-ds-dark-theme` 属性、React 19.3.1）均保持兼容，插件功能代码未改。
- README 兼容性说明同步更新为 0.2.2-rc.5 起（已在 0.2.2-rc.5、0.3.0-rc.2、0.4.0-rc.1 验证）。

### Verified

- 在 DSH `0.4.0-rc.1` 的 Web 客户端里重新启用插件后，`conversation.input.right` 槽位占用者 `thinking-brain` 为 active。
- React 19.3.1 + jsdom 回归：56 项检查全部通过。

## [0.1.1] - 2026-12-15

兼容 DSH `0.3.0-rc.2`（0.3.x 系列）。

### Changed

- `engines.dsh` 由 `^0.2.2-rc.5` 放宽为 `>=0.2.2-rc.5 <0.4.0-0`：0.3.0 把客户端运行时升级到 React 19、列表槽位新增 `[data-slot-item]` 包裹层、模型目录迁到 `models` Remote，但本插件依赖的客户端接口（`ctx.modelDirectories.directoryFor()`、`conversation.input.right` 槽位、`hooks`/`locale` 注入、`__ModuleLoader__` 注册格式、主题 token 与 `data-ds-dark-theme` 属性）均保持兼容。旧声明只覆盖 0.2.x，导致 0.3.x 上被判定为 `incompatible-version`。
- README 兼容性说明同步更新为 DSH `0.2.2-rc.5` – `0.3.x`，并记录在 `0.3.0-rc.2` 上重新验证。

### Verified

- 在 React 19.3.1 + jsdom 下重跑组件测试（50 项）全部通过。
- 在 DSH `0.3.0-rc.2` 的 Web 客户端里重新启用插件后，`conversation.input.right` 槽位占用者 `thinking-brain` 为 active。

## [0.1.0] - 2026-11-25

首个公开版本。

### Added

- 输入框模型选择器左侧新增脑子按钮（`conversation.input.right` 席位，28px），点击打开锚定在输入框上方的思考强度卡片。
- 分段滑轨：停点来自当前模型目录里的 `reasoning.efforts`；声明默认档的模型用加高停点 + 「默认」标签标出默认档；未声明默认档的模型额外提供 `Default` 停点（提交时省略 `reasoningEffort`，与自带模型菜单一致）。
- 与原模型/思考强度选择器共用同一份 `ModelDirectory` 状态：任一侧改动都会让另一侧跟随；选择失败在卡片内显示 Host 错误信息。
- Canvas 动效：DeepSeek 蓝填充 → 像素马赛克微光 → 顶级粒子 + 星芒；大脑滑块随档位换色；静止后停止重绘，支持 `prefers-reduced-motion`。
- 浅色 / 深色主题：卡片复用原生菜单表面材质（`--dsw-menu-surface-fill` + backdrop 模糊 + `--dsw-elevation-prominent`），画布调色板跟随 `data-ds-dark-theme`。
- 键盘与可达性：`←` `→` `Home` `End` `Esc`，ARIA slider 语义，关闭时按来源决定是否归还焦点。
- 插件管理元数据：中文/英文标题与描述、36×36 脑子图标、MIT 许可、浅色/深色预览图。
