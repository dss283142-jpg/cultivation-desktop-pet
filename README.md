# 修仙桌宠

一款 Windows 像素桌宠养成游戏。你用 Codex 等工具做事时，桌边的修仙者会打坐吐纳，符合统计规则的有效 Token 会换成修为。之后可以巡山挑战妖兽、炼丹、换装，解锁新境界和外观。

## 用量统计与隐私

桌宠沿用 CC Switch 的本地读取方式，从已支持的 AI 客户端会话日志或用量数据库中获取 Token 统计，也支持导入你选中的用量文件。读取、去重、缓存扣除和修为结算都在你的电脑上完成。自动统计无需填写 API Key 或安装 CC Switch。用量统计功能不会上传对话内容、日志、用量数据或 API Key。

本地用量读取器复用了 [CC Switch v4.0.49](https://github.com/farion1231/cc-switch/tree/v4.0.49) 的会话用量解析代码。该上游代码按 [MIT 许可证](https://github.com/farion1231/cc-switch/blob/v4.0.49/LICENSE) 分发，版权声明和完整许可证随内测 ZIP 中的 `CC-SWITCH-LICENSE.txt` 一同提供。

## Windows 内测

[查看 v1.0.6 下载与发布说明](https://github.com/dss283142-jpg/cultivation-desktop-pet/releases/tag/v1.0.6)

下载 `CultivationDesktopPet-v1.0.6-Windows-x64.zip`，解压到一个文件夹，双击 `修仙桌宠-v1.0.6.exe`。点角色打开环形菜单，在「修行」里可以看识别到的来源、有效 Token 和修为。从「历练」进入巡山，想收起来时可最小化到 Windows 系统托盘。

内测尤其欢迎反馈来源未识别、缓存计数和重启后是否重复结算。

## 反馈

请把反馈发到 [dss283142@163.com](mailto:dss283142@163.com)，邮件标题可写「修仙桌宠内测反馈」。附上桌宠版本、Windows 版本、AI 客户端及版本、发生时间和复现步骤。如果是用量问题，附界面显示的数值即可。截图发出前请遮住个人信息、对话内容和 API Key。
