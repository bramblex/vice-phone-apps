<img src="https://raw.githubusercontent.com/bramblex/vice-phone/main/brand/logo.png" width="96" height="96" alt="Vice Phone">

# Vice Phone Apps

[Vice Phone](https://github.com/bramblex/vice-phone) · **v1.0.0-rc.1** · Windows x64 · App protocol **v2**

Install the portable bundle first. Each **.lpa** adds one app. Use the matching RC host and back up your app folders before upgrading. Protocol v1 apps cannot start on this host.

先安装 Vice Phone 整合包，再按需选择应用。每个 **.lpa** 对应一个应用。请使用配套 RC 宿主，升级前备份整个应用目录。当前宿主不加载协议 v1 的应用。

[Release / 下载与校验](https://github.com/bramblex/vice-phone-apps/releases/tag/v1.0.0-rc.1) · [registry.json](registry.json)

---

## App Catalog / 应用列表（Release `v1.0.0-rc.1`）

| App / 应用 | Runtime / 运行时 | Version / 版本 | Size / 体积 | Description / 说明 | Download / 直接下载 |
|---|---|---|---|---|---|
| **红果短剧** (`hongguo`) | `webapp` | `v0.3.0-rc.1` | 43.33 MB | Vertical short-drama WebApp (bundled standalone Node.js runtime, out-of-the-box, VirtualHost + 10-key control) / 红果短剧竖屏追剧 WebApp（内置独立 Node 运行时开箱即用、零 Electron、VirtualHost 固定安全域名与 10 键控制） | [hongguo.lpa](https://github.com/bramblex/vice-phone-apps/releases/download/v1.0.0-rc.1/hongguo.lpa) |
| **黄果短剧** (`hghub`) | `webapp` | `v0.3.0-rc.1` | 5.46 MB | Multi-source short-drama aggregator WebApp (hybrid static UI + bundled Rust API backend + VirtualHost) / 黄果短剧多源聚合 WebApp（混合模式静态前端 + 内置 Rust 无头 API 后端 + VirtualHost，内置 33 个脱敏片源自动初始化） | [hghub.lpa](https://github.com/bramblex/vice-phone-apps/releases/download/v1.0.0-rc.1/hghub.lpa) |
| **GBA 掌机** (`gba-emu`) | `native` | `v2.0.0-rc.1` | 450.6 KB | Pure Rust GBA emulator (built-in HLE BIOS & test ROM, Dual Named Pipes, Gamepad + PC KBM, Hold Start quick menu & .sav saves) / 纯 Rust GBA 掌机模拟器（内置 HLE BIOS 与测试卡带，双 Named Pipe 直连，支持手柄与 PC 键鼠、长按 Start 菜单与 .sav 存档） | [gba-emu.lpa](https://github.com/bramblex/vice-phone-apps/releases/download/v1.0.0-rc.1/gba-emu.lpa) |
| **X (Twitter)** (`x-phone`) | `webapp` | `v0.3.0-rc.1` | 5.2 KB | Zero-.exe vertical X (Twitter) WebApp with desktop login window, proxy support & 10-key navigation / X (Twitter) 竖屏 WebApp（纯声明式零 .exe 包，支持桌面登录窗、代理配置与 10 键刷推） | [x-phone.lpa](https://github.com/bramblex/vice-phone-apps/releases/download/v1.0.0-rc.1/x-phone.lpa) |
| **TikTok** (`tiktok-phone`) | `webapp` | `v0.3.0-rc.1` | 5.1 KB | Zero-.exe vertical TikTok WebApp with desktop login window & proxy support / TikTok 竖屏短视频 WebApp（纯声明式零 .exe 包，支持桌面登录窗、代理配置与上下刷视频） | [tiktok-phone.lpa](https://github.com/bramblex/vice-phone-apps/releases/download/v1.0.0-rc.1/tiktok-phone.lpa) |
| **抖音** (`douyin-phone`) | `webapp` | `v0.2.0-rc.1` | 15.4 KB | Zero-.exe vertical Douyin WebApp with full-bleed 512x1024 feed, auto guest-modal dismiss, danmaku/clean-view toggle, dynamic Gamepad/KBM HUD & desktop QR login window / 抖音竖屏短视频 WebApp（纯声明式零 .exe 包，512x1024 全屏竖排推荐流、访客访问取决于站点策略、弹幕/纯净清屏切换、手柄与键鼠动态提示栏及桌面扫码登录窗） | [douyin-phone.lpa](https://github.com/bramblex/vice-phone-apps/releases/download/v1.0.0-rc.1/douyin-phone.lpa) |
| **优酱直播** (`bili-live`) | `webapp` | `v0.3.0-rc.1` | 38.4 KB | Zero-.exe Bilibili Live vertical WebApp with custom room hot-reload & 10-key controls / B 站竖屏直播 WebApp（纯声明式零 .exe 包，支持自定义房间号热重载、10 键静音/调音/刷新） | [bili-live.lpa](https://github.com/bramblex/vice-phone-apps/releases/download/v1.0.0-rc.1/bili-live.lpa) |

---

## English

### Installation
1. **Built-in Manager Store (Recommended)**: Open `Launcher.exe` → **Vice Phone Manager** (or run `larp-phone.exe manager`), click **Refresh Store**, and click **Install .lpa** (auto-verifies SHA-256 and hot-reloads onto the in-game phone desktop).
2. **Drag & Drop `.lpa`**: Download any `.lpa` from [Releases](https://github.com/bramblex/vice-phone-apps/releases/tag/v1.0.0-rc.1) and drop it into the Manager install box.
3. **CLI**:
   ```powershell
   .\larp-phone.exe app install <local-path-or-release-url>
   ```

### Notes
- Back up apps/<id>/data and roms before upgrading. Keep these private.
- **X (`x-phone`) / TikTok (`tiktok-phone`)**: Click **Open Login / Settings** in Manager on first use to sign in inside the isolated WebView2 window (set `proxy` first if needed).
- Douyin may require sign-in. Open Login / Settings in Manager to sign in.
- **GBA Emulator (`gba-emu`)**: Ships with an open-source test ROM; place your own `.gba` ROMs in `apps\gba-emu\roms\` (or configure `rom_dir` in Manager).

---

## 简体中文

### 安装方式（任选其一）
1. **Vice Phone 内置管理窗商店一键安装（推荐）**：打开 `Launcher.exe` → **「Vice Phone 管理窗口」**（或运行 `larp-phone.exe manager`），在 **「应用商店」** 点击 **「刷新商店」** → **「一键安装 .lpa」**，自动校验 SHA-256 并热加载到游戏手机桌面。
2. **手动拖拽 `.lpa` 安装**：从 [Releases](https://github.com/bramblex/vice-phone-apps/releases/tag/v1.0.0-rc.1) 下载 `.lpa` 文件，直接拖进管理窗虚线框即可安装。
3. **命令行安装**：
   ```powershell
   .\larp-phone.exe app install <本地路径或 Release URL>
   ```

### 注意事项
- 升级前请备份 apps/<id>/data 和 roms。请勿公开这些私人数据。
- **X (`x-phone`) / TikTok (`tiktok-phone`)**：首次使用前请在管理窗点击 **「打开登录/设置窗口」** 在内置 WebView2 窗口完成登录（如需代理请先在卡片设置中填写 `proxy` 并保存）。
- 抖音可能要求登录，可在管理窗口打开登录或设置窗口扫码。
- **GBA 掌机 (`gba-emu`)**：内置开源测试卡带可即装即玩；自备 `.gba` ROM 请放入 `apps\gba-emu\roms\`（支持软链接/Junction 或在管理窗修改 `rom_dir`）。
- **许可证**：每个 `.lpa` 压缩包内均附带对应组件的 `LICENSE` 文件。
