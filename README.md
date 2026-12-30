# ApiMeter

Windows 桌面悬浮窗应用：把多个云平台的用量/余额/资源数据聚合到一个置顶小窗里，一眼看完。基于 **Tauri 2 + React + TypeScript + Rust**，数据在本机直连平台 API（或经内嵌 WebView 代抓），不经任何第三方服务器。

![1798622079398](image/README/1798622079398.png)

![1798622087553](image/README/1798622087553.png)

## 功能

### 悬浮窗

- 单窗多行：所有启用的监测项各占一行，状态点（正常/告警/异常）+ 数值 + 单位
- **吸边**：拖到屏幕左/右/上边缘自动吸附成窄条，悬停弹出
- **透明度**：设置页滑杆 20%–100%，保存即生效
- **点击穿透**：开启后鼠标穿过悬浮窗点到下层窗口（在设置页开关）
- 右键菜单：立即刷新 / 最小化到托盘 / 打开设置 / 退出
- 内容自适应尺寸，跨不同 DPI 显示器拖动无残影
- 数据等级着色：阈值可配（正常/警告/严重）

### 平台与监测

- 内置平台预设：**华为云、向日葵（Oray）、小米 MiMo、阿里云**，也可自定义（token / cookie 授权）
- 监测项：请求方法/路径/Query/Header/Body 可配，刷新频率按条目独立设置
- **多值提取**：一次请求按多个 JSON 路径取值，悬浮窗每个值一行，各自独立的格式化（单位/小数位/乘数/千分位/百分比/阈值）
- 请求通道：直连（reqwest）或 WebView 代理（同浏览器指纹防 WAF）；阿里云支持「页面代抓」模式——由页面自身发起请求，钩子收取响应
- 凭证失效自动重登：弹登录窗 → **自动填充账号密码并提交**（支持跨域 iframe 表单、可信输入事件）→ 成功判定 → 采集凭证写入系统钥匙串；登录成功后把**会话级 cookie 重写为 30 天持久化**，重启应用不失效

### 应用

- 系统托盘常驻：左键打开设置，右键显示悬浮窗/打开设置/退出
- 开机自启（注册表 Run 键，勾选立即生效；建议在安装版/免安装正式版中开启）
- **配置导入导出**：一键换设备恢复，导出内容不含凭证与登录账号密码
- 内置日志：请求/响应/取值/重登全流程可在设置页查看

## 数据存放位置


| 数据                           | 位置                                        | 说明                                 |
| -------------------------------- | --------------------------------------------- | -------------------------------------- |
| 配置（平台/监测项/悬浮窗设置） | `%APPDATA%\com.aache.api-meter\config.json` | 明文 JSON，可备份                    |
| 凭证（token/cookie）           | 系统钥匙串（Windows 凭据管理器）            | 分片存储，**不进配置文件、不随导出** |
| 登录账号密码（自动填充用）     | 系统钥匙串（`<平台id>#login`）              | 同上                                 |

导出配置时会额外剔除 `login_user`（登录用户名）与 `inject_cookies`（手动注入 cookie）。导入只覆盖配置，本机已有凭证保留：平台 id 不变可直接沿用，其余平台重新登录即可。

## 开发

```bash
npm install        # 安装前端依赖
npm run tauri dev  # 开发模式（vite + Rust 热重载）
```

## 构建发布

```bash
npm run tauri build
```

产物：

- `src-tauri/target/release/ApiMeter.exe` —— 免安装绿色版
- `src-tauri/target/release/bundle/nsis/ApiMeter_<版本>_x64-setup.exe` —— 安装器（另有 MSI）

## 目录结构

```
src/                  React 前端（设置页 App、悬浮窗 MeterView、平台/监测项表单）
src-tauri/src/
  lib.rs              应用入口、窗口生命周期、菜单事件
  windows.rs          悬浮窗管理（吸边/点击穿透/DWM 透明背景）
  tray.rs             系统托盘
  scheduler.rs        定时刷新调度（含立即刷新）
  fetch.rs            HTTP 直连 / WebView 代理 / 页面代抓
  auth.rs             登录窗自动填充、成功判定、凭证采集
  win_webview2.rs     WebView2 COM 调用（eval/cookie/DWM，均 dispatch 到主线程）
  credentials.rs      系统钥匙串分片存取
  models.rs           配置与事件数据模型（与 src/types.ts 同步）
  commands.rs          前端 invoke 命令
  config.rs / log.rs  配置落盘 / 日志
```

## 安全说明

- 所有凭证只存系统钥匙串；配置文件与导出 JSON 中不含任何 token/cookie/密码
- 日志中的请求头经过摘要处理，cookie 只记录名字不记录值

## IDE 建议

[VS Code](https://code.visualstudio.com/) + [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) + [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
