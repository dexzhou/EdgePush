# EdgePush 汉化版

一个小巧的 Windows 工具：当鼠标在**同一台电脑**的多台显示器之间移动时，在共享边界处加入“阻力”和视觉特效。尤其适合上下2个屏幕，下面的显示器想拖动某个窗口到屏幕顶部进行自动最大化的时候，有了这个工具就不会再一下子拖到上面的显示器了。

**[下载最新 Windows 版本](https://github.com/dexzhou/EdgePush/releases/latest)** · [English](#english) · [MIT 许可证](LICENSE)

> 本项目 Fork 自 [Fatihx64/EdgePush](https://github.com/Fatihx64/EdgePush) v1.0.1，在原版基础上增加了简体中文界面并设为默认语言，功能逻辑与上游保持一致。

![边界特效示例](source/assets/readme/effects.png)

## 快速上手

1. 从 Releases 下载 `EdgePush-Windows-x64.zip`，解压到一个可写入的文件夹。
2. 运行 `EdgePush.exe`，程序会启动并停留在系统托盘。
3. 双击托盘图标打开设置界面。
4. 把鼠标顶向两块显示器的共享边界，压力会不断累积，超过设定的阻力后即可穿越。

勾选相应选项后，按住 **Ctrl** 可临时绕过阻力。点击设置窗口的 **×** 会隐藏到托盘；要彻底退出请使用托盘菜单中的 **退出**。

运行要求：Windows 10/11 x64 + .NET Framework 4.8。日常使用不需要 Python、浏览器内核、网络连接或管理员权限。程序未做数字签名，Windows 可能提示“未知发布者”。

## 设置说明

![中文设置界面](source/assets/readme/settings-zh.png)

| 设置项 | 作用 |
| --- | --- |
| 启用边界阻力 | 总开关，关闭后鼠标可自由穿越显示器边界 |
| 视觉效果 | 穿越边界时显示的特效样式；选择“关闭”则只保留阻力 |
| 颜色 | 特效主色，仅对支持自定义配色的特效生效 |
| 覆盖整条屏幕边缘 | 绘制源显示器的整条边缘，而不是光标附近的局部特效 |
| 阻滞强度（鼠标位移距离） | 穿越边界需要累积的鼠标位移，40–2400 px |
| 阻滞时长 | 停止推动后压力开始衰减前的等待时间，80–1200 ms |
| 亮度 | 特效叠层的不透明度，15–100% |
| 线条宽度 | 特效描边宽度，1–10 px |
| 动画效果显示时长 | 穿越成功后的动画时长，150–1200 ms |
| 帧率 | 15 / 30 / 60 / 120 FPS 目标值 |
| Ctrl 键免阻 | 按住 Ctrl 时不施加阻力 |
| 音量 | 穿越音效音量，0–100%，调到 0 即为静音；拖动滑条或修改数值时会立即按新音量试听 |
| 开机自启 | 为当前 Windows 用户注册登录启动项 |

五个数值项**既支持拖动滑块，也支持直接输入数字**，两者实时同步。所有改动立即生效，连续的磁盘写入会自动合并。语言可选简体中文、English、Türkçe，选择结果会被记住。

音量通过缩放内存中的 `click.wav` 采样实现，只影响本程序音效，不会改动系统音量；调到 0 时完全不播放。

特效包括：传送门、波浪、水晶、线条、电流、火花、极光、彩虹膜、渐变辉光、火花迸发。彩虹膜会朝光标方向弯曲，并在突破时张开，且不会在目标屏幕上多画一圈轮廓。

托盘菜单还提供“暂停阻力”和“检测显示器”。改变显示器摆放后请执行一次检测。支持上下堆叠的显示器和负坐标的桌面布局；真正的穿越区域仅限共享边界，而“整条边缘”的视觉效果可以超出该重叠范围。共享边缘端部的斜向移动会同时校验两块相邻显示器。

## 启动、文件与卸载

`settings.json` 保存在 exe 同级目录，请确保该目录可写。可选的 `click.wav` 为穿越音效，用“音量”滑条调节强度，调到 0 即静音。

“开机自启”默认关闭。开启后只会在 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 下写入 `EdgePush` 一项；关闭时仅删除本程序的同名项。该项指向当前 exe 路径，如果移动了文件夹，请先关闭再重新开启。若被 Windows 策略拦截，程序会提示失败。自启动注册不会请求管理员权限。

卸载方式：关闭“开机自启”→ 托盘菜单选择“退出”→ 删除程序文件夹。仅关闭设置窗口不会结束进程。

## 性能与限制

特效使用一个窄幅的透明 GDI+ 叠层窗口，空闲时会停止动画计时器。新版 Windows 使用高精度可等待计时器，旧版自动回退到普通计时器。帧率只是目标值，实际表现受渲染开销、系统调度和显示器刷新率限制。

本工具是本地多显示器辅助工具，不是网络 KVM。安全桌面/UAC 界面、以管理员身份运行的程序、独占全屏游戏、睡眠唤醒以及各种混合 DPI 布局尚未做穷尽验证。绝对定位或注入式的鼠标事件会被直接放行，因此可以绕过阻力。程序不包含任何遥测或后台网络服务。

已验证场景与限制见 [验证说明](source/docs/VALIDATION.md)。[高精度可等待计时器](https://learn.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-createwaitabletimerexw)需要 Windows 10 1803 及以上，更早的系统使用回退方案。

## 目录结构

日常文件放在顶层：`EdgePush.exe`、`click.wav`、`settings.json`、README 和许可证。开发代码、素材、脚本与验证文档放在 `source/` 下，编译产物位于被忽略的 `source/dist/`。

## 编译与测试

```powershell
powershell -ExecutionPolicy Bypass -File source/build.ps1
powershell -ExecutionPolicy Bypass -File source/test.ps1
```

编译使用 .NET Framework 自带的 C# 编译器，无需还原包或联网。产物为 `source/dist/EdgePush.exe`，同时会把提示音复制到该目录。加上 `--settings` 参数启动可立即打开设置。

开发者自检：`--self-test` 校验几何逻辑，`--diagnostics` 校验设置与渲染，`--clock-test` 采样动画计时器回调，`--gradient-test` 校验渐变边缘。这些模式会在被测 exe 同级目录写入报告，请在可写目录中运行，且不会写入开机启动项。

源码：`source/EdgePush.cs`。图标：`source/assets/EdgePush.ico`，可用 `source/make-icon.ps1` 重新生成。欢迎提交问题与改进；反馈边界问题时请附显示器分辨率、相对摆放、缩放比例、移动方向和阻力值，请勿附上包含隐私的桌面截图。

## 汉化说明

- 界面文本采用英文 / 土耳其语 / 简体中文三语表，中文字符串与原版 `Words.Get` 机制一致，默认语言为简体中文。
- 中文界面使用 `Microsoft YaHei UI` 字体，英文与土耳其语仍使用 `Segoe UI`。
- 由于浮动特效与画笔动画依赖原有绘制管线，本次汉化仅涉及文案、字体与语言选项，未改动阻力算法、特效绘制与多显示器几何判定。
- 1.1.1 起原“音效”勾选框改为音量滑条（0 为静音），旧配置里的 `sound: false` 会自动换算为音量 0；调节音量时会立即试听。
- 1.1.3 起设置页顶部的示意预览图会根据系统实际显示器排列自动切换：左右并排显示为左右结构，上下堆叠显示为上下结构，中间指示条方向也随之变化。
- 上游英文文档保持可查：见下方 English 部分或原始仓库。

## English

Fork of [Fatihx64/EdgePush](https://github.com/Fatihx64/EdgePush) with an added Simplified Chinese interface, which is now the default language. English and Turkish remain selectable in Settings.

A small Windows utility that adds resistance and visual effects when the mouse crosses between displays on the same computer. Download `EdgePush-Windows-x64.zip` from Releases, extract it into a writable folder and run `EdgePush.exe`. It starts in the system tray; double-click the tray icon to open Settings. Hold **Ctrl** to bypass resistance when enabled. Closing Settings hides it to the tray; use **Exit** in the tray menu to stop the program.

Settings: Resistance (40–2400 px), Pressure hold (80–1200 ms), Brightness (15–100%), Line width (1–10 px), Arrival duration (150–1200 ms), Volume (0–100%, 0 mutes), Frame rate (15/30/60/120 FPS), Full display edge, Ctrl bypass and Start with Windows. All six numeric settings support both a slider and typed input and stay synchronized.

Requirements: Windows 10/11 x64 and .NET Framework 4.8. Build with `source/build.ps1`, validate with `source/test.ps1`. Licensed under MIT.
