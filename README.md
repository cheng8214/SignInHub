# SignInHub · 每日签到中心

一个 Leno 桌面程序，把 Trae 与 WorkBuddy 的签到、状态查询、自动签到和日志汇总到一个 `.ui` 界面里。

- `main.leno`：入口，加载 `ui/main.ui` 并接线。
- `lib/trae/`：从 `d:/CLeno/LenoTrae` 复制的签到内核（登录态读取、设备号、历史、自动调度）。
- `lib/wb/`：从 `d:/CLeno/LenoWorkBuddy` 复制的签到内核（凭据信封、签到、成长中心、自动调度）。
- `app/`：统一状态、动作和日志聚合。
- `ui/main.ui`：主界面布局；`resource.toml` 打包时内嵌 `.ui` 与 `images/`。

账号和历史沿用原有数据目录：`%APPDATA%\TraeSignLeno`、`%APPDATA%\LenoWorkBuddy`。

## 运行

```bat
D:\CLeno\Leno\build\leno.exe main.leno
```

## 打包

```bat
D:\CLeno\Leno\build\leno.exe -p main.leno
```
