# 电池记录 BatteryLogger

iOS 16 · TrollStore（巨魔）专用 · 免越狱 —— **电池检测 + 耗电情况全局记录** App。

纯原生 SwiftUI，无第三方依赖，不联网。

## 功能

- **实时电池检测**（实时页）
  - 电量 % / 充电状态（充电中 · 已充满 · 使用电池中）
  - 功率（W）· 电流（mA）· 电压（mV）· 温度（°C）——读取 IOKit `AppleSmartBattery`
  - 健康度 % · 循环次数 · 设计容量 · 实际最大容量 · 当前容量 · 充电器功率
  - 低电量模式 · 机身热状态 · 电池序列号
- **全局记录**（记录页）
  - 后台按间隔自动采样（5 / 10 / 30 / 60 / 120 秒可选），退出 App 后仍继续写盘（`UIBackgroundModes: audio` + 静音 WAV 保活）
  - 记录写入 `Documents/battery_log.jsonl`（一行一条 JSON，重启自动加载，不丢数据）
  - 1 小时 / 6 小时 / 24 小时 / 全部 范围切换
  - 电量曲线 + 功率曲线（自绘 Sparkline）
  - 平均掉电 %/h、平均功率 W、平均温度 °C、预计可用小时
  - 记录明细列表（时间 / 电量 / 功率 / 温度 / 充电）
  - 一键导出 CSV（右上角分享按钮）
- **设置页**
  - 采样间隔、启动时自动记录、后台静音保活
  - 已记录条数 / 日志大小 / 清空全部记录

## 目录结构

```
BatteryLogger/
├── project.yml                       # XcodeGen 工程定义
├── Sources/
│   ├── BatteryLoggerApp.swift        # @main 入口
│   ├── ContentView.swift             # TabView（实时 / 记录 / 设置）
│   ├── DashboardView.swift           # 实时页
│   ├── HistoryView.swift             # 记录页（曲线 + 明细 + 导出）
│   ├── SettingsView.swift            # 设置页
│   ├── Components.swift              # MetricCard / BatteryRingView / SparklineView / ShareSheet
│   ├── BatteryInfo.swift             # UIDevice + IOKit AppleSmartBattery 读取
│   ├── BatteryRecorder.swift         # 定时采样 + JSONL 落盘 + CSV 导出
│   ├── BackgroundKeeper.swift        # 后台静音音频保活
│   ├── BatteryStats.swift            # 统计（掉电速度 / 平均功率 / 平均温度）
│   └── AppSettings.swift             # UserDefaults 设置
├── Resources/
│   ├── Info.plist
│   └── Assets.xcassets/AppIcon.appiconset/icon-1024.png
├── BatteryLogger.entitlements         # full：platform-application + no-sandbox
├── BatteryLogger.minimal.entitlements # 最小权限备用
├── Scripts/build_tipa.sh              # macOS 本机一键编译打包
└── .github/workflows/build-tipa.yml   # GitHub Actions 云端出 .tipa
```

## 怎么得到 .tipa

### 方式 A：GitHub Actions 云端自动构建（没有 Mac 也能用）

1. 把 `BatteryLogger/` 目录推到一个 GitHub 仓库的 `main` 分支。
2. 仓库 → **Actions** → `build-tipa` → **Run workflow**。
3. 完成后在该次运行页底部 **Artifacts** 下载 `BatteryLogger-tipa`，解压得
   `BatteryLogger.tipa` / `BatteryLogger.ipa`。
4. 传到 iPhone，用 **TrollStore** 打开安装。

### 方式 B：任意一台 Mac 本机构建

```bash
brew install xcodegen ldid-procursus
cd BatteryLogger
bash Scripts/build_tipa.sh
# 产物: build/BatteryLogger.tipa 和 build/BatteryLogger.ipa
```

若首次安装后**启动闪退**，改用最小权限重打：

```bash
ENT_MODE=minimal bash Scripts/build_tipa.sh
```

## 安装到 iPhone（TrollStore / 巨魔）

1. 确认设备已安装 TrollStore，系统为支持版本（iOS 14.0b2–16.6.1 / 16.7RC / 17.0）。
2. 把 `BatteryLogger.tipa` 用 AirDrop / 文件 App / 局域网传到手机。
3. 在 TrollStore 里点「+」或直接点开 `.tipa` → **Install**。
4. 回桌面启动「电池记录」。
5. 首次启动会请求「本地网络 / 通知」之类的系统弹窗（如有）可拒绝，不影响核心功能。

## 使用

- 打开 App 默认已开始记录（`启动时自动记录` 默认开）。
- **实时页**：看当前电量环、功率 / 电流 / 电压 / 温度 / 健康度 / 循环次数。
- **记录页**：看曲线和明细；右上角分享按钮导出 CSV。
- **设置页**：改采样间隔、开关后台保活、清空记录。
- 想一直「全局记录」：保持「后台静音保活」开着，然后直接划回桌面即可——App 会在后台继续按间隔采样写盘。

## entitlements 说明

- `BatteryLogger.entitlements`（full，默认）：
  `platform-application` + `com.apple.private.security.no-sandbox` + `com.apple.private.security.storage.AppDataContainers`
  让 App 免沙盒运行，可读取系统 IOKit 电池节点。
- `BatteryLogger.minimal.entitlements`：仅 `get-task-allow`，兼容性最好，作为 full 闪退时的备用。
- 已刻意避开 iOS 15 A12+ 上会导致启动崩溃的受限 entitlement
  （`com.apple.private.cs.debugger`、`dynamic-codesigning`、`com.apple.private.skip-library-validation`）。

## 常见问题

- **功率为负 / 正？** 负 = 放电（耗电），正 = 充电。功率 = 电压(mV) × 电流(mA) / 1e6。
- **温度数值奇怪？** iOS 的 `Temperature` 为 0.1K 单位（3000 → 26.85°C），代码已换算。
- **后台不记录了？** 确认设置里「后台静音保活」开着，且没有从多任务界面手动上滑杀掉 App。
- **启动闪退？** 用 `ENT_MODE=minimal` 重打。
- **想改 bundle id？** 改 `project.yml` 的 `PRODUCT_BUNDLE_IDENTIFIER`，重新 `xcodegen generate`。

## 免责声明

仅供本人在自有设备上做电池监测与开发学习使用。
