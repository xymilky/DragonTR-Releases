# 龙龙TR　｜　赛车遥测与车队电台

看全场计时，听主动战报，开车时直接用中文提问。支持 F1 25、极限竞速 地平线 5 和 6，以及 Forza Motorsport。

**[下载龙龙TR 3.1.0.2 · Windows x64 · 2.1 MiB ZIP](https://github.com/xymilky/DragonTR-Releases/raw/refs/heads/main/downloads/DragonTR-3.1.0.2-win-x64.zip)**　 · 　[SHA-256 校验文件](downloads/SHA256SUMS.txt)

### 第一次打开

1. 下载上方 ZIP，完整解压到可写文件夹。双击 `DragonTR.exe`，点击 **F1 演示** 就能试跑。GitHub 的绿色 Code 按钮下载的是整个发布目录。
2. 想要免唤醒中文对讲、口语理解、声线工坊和日本地图，点首页 **安装语音和日本地图组件**。也可以退出电台后直接打开同目录的 `可选组件.exe`。
3. 阅读来源和许可，按需勾选或 **全选 → 下载并安装 → 打开龙龙TR**。全选另需下载约 471 MiB，建议预留 2 GB 空间。进度中断时重开安装器，已校验的组件会跳过下载。
4. 点 **开麦试问 60s**，先说「无线电检查」，再问「前车用什么胎」「那后车呢」。真实驾驶时保持游戏在前台，默认可直接提问，不需要按键。

![F1 演示赛中的全场排名、三段计时、轮胎磨损和赛道图](screens/f1.png)

### 接入游戏

目标地址填 `127.0.0.1`，默认端口 `20777`。同时只开一款游戏的遥测输出。驾驶时自动切换面板，悬浮窗建议配合无边框窗口模式。

| 游戏 | 游戏内设置 | 电台与仪表 |
| --- | --- | --- |
| F1 25 | 开启 UDP，关闭广播，按赛季选择 2025 或 2026 格式 | 全场计时、车手对比、车况、轮胎、天气、进站和能量 |
| 地平线 6 | 在 HUD 与玩法中开启 Data Out | 驾驶动态、抓地、计时、自由驾驶识别及可选的日本导航 |
| 地平线 5 | 开启 Data Out | 驾驶轨迹、轮胎温度、滑移、踏板输入和动力 |
| Forza Motorsport | 开启 Data Out，选择 Dash | 圈速、车辆动态、踏板与轨迹 |

**F1 电台**会在发车准备时试麦、主动汇报车距和策略、偶尔提供攻防建议。可以说「切到双车对比」「前翼检查」「什么时候放电」「我没电了」或「第十二圈进站换硬胎」。进站指令仅调整本机提醒。对手未共享的数据会留空。电流声与模拟漏收可在设置中关闭。

**地平线 6** 安装地图后可说「带我去东京市区」「路线总览」「下个路口怎么走」。可以点击地图选点、浏览 716 个地点、切换路线偏好和偏航重算。软件结合名次与计时等信号估计比赛状态，误判时可说「我没在比赛」「我在比赛」或「切回自动模式」。导航根据游戏坐标在本机规划，可能存在缺路或路口误差。适用于游戏，不能用于现实驾驶。

![Forza 演示中的驾驶总览、车身动态和轮胎抓地](screens/forza.png)

### 下载内容与隐私

- 运行环境为 Windows 10 / 11 x64 和 .NET Framework 4.8。下载模型需 Windows 10 1803 及以上版本自带的 `tar.exe`。基础包可看字幕，语音依赖可用的 Windows 中文语音组件或上面的本机组件。
- 可选组件由用户选择后从 NuGet、GitHub、Hugging Face 和 Forza Labs 获取。安装器校验文件大小与 SHA-256。组件有各自的许可与用途限制，使用前请看包内《第三方说明》，声线工坊与中文基础合成限个人非商业使用。
- 公开版未附个人声线、人物头像、游戏电台录音、迁移码或地图原图。可以在「声线工坊」导入有权使用的普通话录音，选择头像并在本机试听。
- 正常对讲、语音合成、赛况判断与导航均在本地处理，无需登录或配置大模型 API，不消耗 API token。可关闭自动收音。
- 当前版本尚未做代码签名。可在 PowerShell 运行 `Get-FileHash .\DragonTR-3.1.0.2-win-x64.zip -Algorithm SHA256` 对照上方校验文件。

<details>
<summary>查看可选组件窗口</summary>

![可选组件及全选后的预计下载大小](screens/components.png)

</details>

### 资料与反馈

参阅 [EA 遥测说明](https://forums.ea.com/blog/f1-games-game-info-hub-en/ea-sports%E2%84%A2-f1%C2%AE25-2026-season-pack-udp-specification/12187347)、[Forza Horizon 6 Data Out](https://support.forza.net/hc/en-us/articles/51744149102611-Forza-Horizon-6-Data-Out-Documentation)、[Forza Labs](https://forza.labsgg.com/interactive-map) 和 [Forza Drive](https://github.com/Elgeryy1/forza-drive)。软件中的演示图使用模拟数据。

遇到问题可在 [Issues](https://github.com/xymilky/DragonTR-Releases/issues) 提交游戏版本、数据格式与复现步骤。请遮住个人路径与玩家姓名，不要上传自己的录音、设置或声线资料。

这是独立制作的模拟赛车辅助工具，与游戏发行商及车队没有隶属或代言关系。
