# 平台与硬件兼容

## 选择安装包

Windows x64 和 32 位 x86 使用同一个安装器或便携包。启动器根据操作系统自动选取对应程序。

| 系统 / 架构 | 处理与验证状态 |
| --- | --- |
| Windows 11 x64 | 已核对本机 CPU / GPU 实际采样、完整窗口和发布程序集 |
| Windows 11 WOW64 x86 | 32 位发布程序集、存储/序列化/安全/备份/还原检查已运行 |
| Windows 10 1709+ x64 / x86 | 目标范围，尚待对应实体系统验收 |
| Windows 10 ARM | 自动选择 x86 仿真程序，尚待实体设备验收。CPU 增强采集显示不支持 |
| Windows 11 ARM | 自动选择 x64 仿真程序，尚待实体设备验收。CPU 增强采集显示不支持 |
| Windows Server 桌面环境 | 未验收 |
| Windows 7 / 8 / XP | 不支持 |
| macOS / Linux | 当前没有安装包 |

ARM 通过系统仿真运行，架构选择依据微软提供的运行能力。 [微软 Windows on ARM 说明](https://learn.microsoft.com/en-us/windows/arm/apps-on-arm-x86-emulation)

## 运行环境

- .NET Framework 4.8 或更新版本：[微软官方下载](https://dotnet.microsoft.com/download/dotnet-framework/net48)。
- 完整界面：WebView2 Runtime 120 或更新版本：[微软官方下载](https://developer.microsoft.com/microsoft-edge/webview2/#download-section)。缺少时可先选择基本 WinForms 界面。
- 不需要 Node.js、Python 或 .NET SDK 来运行安装包。

## 可读取哪些传感器

NVIDIA 优先通过 NVML 读取。启动时无法连接 NVML 会尝试硬件库，AMD 和 Intel 使用可用的硬件库传感器。驱动临时断连后自动重连，其他设备继续采集。超过 1,000 W 的功率显示“—”，对应区间跳过耗电计算。切换显卡或数据源时开始新的积分区间。

CPU 温度与封装功率需要兼容的 PawnIO 驱动。新电脑可打开“设置 → 传感器采集”查看状态。如果提示缺少驱动，从官网安装签名版，再点击“开启读取”。手动授权由 Windows 显示管理员确认。已有登录自动采集授权时，状态会显示连接进度。 [PawnIO 官网](https://pawnio.eu/)

0.5.4 安装版可通过托盘“CPU 登录自动采集”进行一次管理员配置，之后由普通权限界面调用已授权采集任务。此自动方式要求当前登录账户本身具有管理员资格，使用已有兼容驱动；未配置时保留逐次管理员确认方式。更新受保护采集组件或关闭配置需要管理员确认。

0.5.1 在可识别的单插槽 Intel CPU 上分开采集封装功率、温度和核心详情：前两项约每秒读取，核心详情独立刷新并显示更新时间。其他 CPU 沿用硬件库的读取方式。此次连续采样实测环境为 Windows 11 x64、Intel 处理器与 NVIDIA 独立显卡；其他设备的传感器能力以实际返回为准。

NVIDIA 优先用已有驱动提供的 NVML；其他显卡使用硬件库的可用传感器。电池、内存等读取系统接口。风扇、显卡频率、功耗分项、电压等指标并非所有设备都会提供。

不提供的项目显示“—”，不当作零值计入。CPU 数据延迟时，其他有效指标继续更新；部件合计仅在范围不重叠且两项同时有效时显示。
