# EchoScoreUpdater

鸣潮声骸本地 OCR 评分与屏幕监控工具，Windows 便携版，解压即用，无需安装 Python。

## 下载

[点击下载最新版](https://github.com/biker12581/EchoScoreUpdater/releases/latest)

当前最新版本：`v1.0.4`

## exe 文件在哪里？

> **下载 zip 解压后，`EchoScoreUpdater.exe` 就在解压目录的最外层（根目录）。**

例如解压到 `D:\EchoScoreUpdater` 后：

```text
D:\EchoScoreUpdater\
├── EchoScoreUpdater.exe      ← 双击这个运行
├── data\
├── README.md
└── 快速开始.txt
```

- 不要进 `data` 文件夹里找 exe。
- 如果你是本地构建源码的，构建输出在：
  ```text
  EchoScoreApp\dist\EchoScoreUpdater.exe
  ```
- GitHub 网页上的 **Code** 文件列表里看不到 `dist` 文件夹是正常的：`exe` 和便携 zip 只放在 **Releases** 附件里，不放在源码树里。
- 便携版压缩包名称：`EchoScoreUpdater-v1.0.4-portable.zip`

## 使用

1. 解压到任意可写目录，例如 `D:\EchoScoreUpdater`（不要放 `C:\Program Files`）。
2. 双击 `EchoScoreUpdater.exe`。
3. 首次打开：
   - 点 **自动检测游戏窗口（鸣潮）**，或点 **选择监控窗口** 选择游戏窗口；
   - 勾选 **屏幕监控评分（仅外部截屏）**；
   - 以后启动会自动记住。
4. 停在声骸详情/强化页，右上角会自动显示评级、分数和角色模板。

## v1.0.4 新增/修复

- **OCR 数值校验**：副词条值向游戏 8 档数值表吸附；不在标准档位的异常值会被标记，监控模式丢弃该帧等待下一帧，不再把错误数值计进评分。
- **权重更新回滚**：每次在线更新前自动备份上一版；主界面可点“回滚上一版权重”。
- 只有“鸣潮 / Wuthering Waves”游戏窗口在前台时才做监控 OCR；切换到本软件、聊天窗口或其他程序时自动暂停。
- 即使游戏在前台，只要 EchoScoreUpdater 主窗口仍显示在游戏上面、遮挡监控区域，OCR 也会暂停；最小化/隐藏到托盘后继续。**彻底避免把软件自己的输入框、手动词条表当成声骸词条（修复多出一条 8 档大攻击）。**
- 单声骸理论最高分封顶 **50**。
- 点击窗口右上角 **X** 或最小化按钮都会隐藏到系统托盘，监控和悬浮分数继续运行；真正退出请右键托盘图标 → **退出 EchoScoreUpdater**。

## 功能

- 启动自动检查小维官方声骸评分权重更新（发现新角色/权重会弹出“是/否”）
- 本地 RapidOCR 外部截屏 OCR
- 自动监控“鸣潮”窗口、自动切换角色模板、右上角悬浮分数
- 最小化/关闭到系统托盘，后台继续运行
- 支持手动输入词条、选择窗口/框选屏幕区域/选择本地图片评分

## 安全声明

本工具仅做 **外部截屏 + 本地 OCR + 本地评分**：

- 不注入
- 不读写游戏内存
- 不 Hook
- 不修改游戏文件
- 不模拟键盘鼠标
- 不自动操作游戏
- 不访问游戏服务器
- 不上传截图或隐私画面

所有网络请求只访问公开的官方评分权重资源/镜像。

## 数据来源与许可证

- 官方声骸评分数据来自 [XutheringWavesUID](https://github.com/Loping151/XutheringWavesUID)（Loping151，GPL-3.0）
- 评分参考 [ScoreEcho](https://github.com/Loping151/ScoreEcho)（GPL-3.0）

## 文件校验

```text
EchoScoreUpdater-v1.0.4-portable.zip
SHA-256: 07FC7F1034BAB803E1F9C2DC324D241C460965DABE6A1AF841E600505AE74FF7
```
