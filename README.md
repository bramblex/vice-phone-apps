# larp-phone-hub-plugins

Official binary plugin catalog & `.lpp` release distribution for **[larp-phone-hub](https://github.com/bramblex/larp-phone-hub)** (GTA VI in-game smartphone framework).

> 本仓库仅提供预编译 `.lpp` 插件包分发与在线商店清单 [`registry.json`](registry.json)，不包含各插件开发源码。

---

## 插件列表（Release `v0.1.0`）

| 插件 | 版本 | 体积 | 说明 | 直接下载 |
|---|---|---|---|---|
| **红果短剧** (`hongguo`) | `v0.1.0` | 159.64 MB | 红果短剧竖屏追剧插件（便携全量包，含离屏渲染与推流器，支持热调音量/快进步长/默认频道/帧率） | [hongguo.lpp](https://github.com/bramblex/larp-phone-hub-plugins/releases/download/v0.1.0/hongguo.lpp) |
| **黄果短剧** (`hghub`) | `v0.1.0` | 4.92 MB | 黄果短剧多源聚合插件（内置 33 个脱敏片源首次自动初始化并默认全开，支持桌面大窗管理订阅） | [hghub.lpp](https://github.com/bramblex/larp-phone-hub-plugins/releases/download/v0.1.0/hghub.lpp) |
| **GBA 掌机** (`gba-emu`) | `v0.1.0` | 0.52 MB | 纯 Rust GBA 掌机模拟器（内置 HLE BIOS 与测试卡带，支持 LB/RB 实体 L/R 键、动作按键释放、长按 R3/H 强退、.sav 电池存档与即时存档） | [gba-phone-plugin.lpp](https://github.com/bramblex/larp-phone-hub-plugins/releases/download/v0.1.0/gba-phone-plugin.lpp) |
| **X (Twitter)** (`x-phone`) | `v0.1.0` | 0.43 MB | X (Twitter) 竖屏插件（WebView2 轻量壳，支持外部登录窗口、代理配置与 Profile 独立登录态隔离） | [x-phone.lpp](https://github.com/bramblex/larp-phone-hub-plugins/releases/download/v0.1.0/x-phone.lpp) |
| **TikTok** (`tiktok-phone`) | `v0.1.0` | 0.43 MB | TikTok 竖屏短视频插件（WebView2 轻量壳，支持外部登录窗口、代理配置与 8 键上下刷视频） | [tiktok-phone.lpp](https://github.com/bramblex/larp-phone-hub-plugins/releases/download/v0.1.0/tiktok-phone.lpp) |

---

## 安装方式（任选其一）

### 方式 1：Phone Hub 浏览器商店一键安装（推荐）
1. 启动 `phone-hub.exe` 并打开 `http://127.0.0.1:19880/`；
2. 在 **「🛒 插件商店」** 卡片点击 **「刷新商店」**（默认源即指向本仓库 `registry.json`）；
3. 点击对应插件的 **「一键安装」**，Hub 自动下载、校验 SHA-256 并热加载到游戏手机桌面。

### 方式 2：手动拖拽 `.lpp` 安装
从 [Releases](https://github.com/bramblex/larp-phone-hub-plugins/releases/tag/v0.1.0) 下载 `.lpp` 文件，直接拖进 `http://127.0.0.1:19880/` 页面虚线框即可安装。

### 方式 3：命令行安装
```powershell
.\phone-hub.exe plugin install <本地路径或 Release URL>
```

---

## 注意事项
- **完全自闭环数据**：所有插件的运行数据、缓存、片源与 WebView2/Electron 登录态均自闭环保存在各自插件目录下的 `plugins\<id>\data\`（不写入系统 `%APPDATA%` / `%LOCALAPPDATA%`），通过 `.lpp` 覆盖升级时 Hub 自动保留 `data\` 与 `roms\`（含目录软链接/Junction）。
- **X (`x-phone`) / TikTok (`tiktok-phone`)**：首次使用前请在 WebUI 插件卡片点击 **「打开登录窗口」** 在桌面完成登录（如需代理请先在卡片设置中填写 `proxy` 并保存），登录态保存在 `plugins\<id>\data\webview2\`。
- **GBA 掌机 (`gba-emu`)**：内置开源测试卡带可即装即玩；自备 `.gba` ROM 请放入 `plugins\gba-emu\roms\`（支持将该目录做软链接/Junction 指向外部 ROM 库，或在 WebUI 修改 `rom_dir`）。
- **许可证**：每个 `.lpp` 压缩包内均附带对应组件的 `LICENSE` 文件。
