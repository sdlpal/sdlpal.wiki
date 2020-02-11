# 快速开始

## 使用桌面版和Android版SDLPal
**本项目无法提供游戏资源本身，请自行准备原版PAL游戏资源！**

1. **Windows桌面版** 
下载sdlpal-win32-mingw.zip或sdlpal-win32-msvc.zip（后者依赖MSVC运行库，且不再支持Windows XP等旧版系统。如果对此您不了解，请用前者），解压缩sdlpal.exe到PAL游戏目录后运行sdlpal.exe。在打开的“SDL PAL启动器”窗口中点击下方的“启动游戏(L)”按钮进入游戏。
2. **Android版**
下载sdlpal-release.apk安装至Android设备。将PAL游戏目录拷贝到Android设备内置存储。运行SDLPal，在“Pal设置模式”的第一个项目“游戏资源所在文件夹”中按“浏览”，定位到PAL游戏目录后按确定。在“Pal设置模式”将页面滑动到最底部，点击最后一个按钮“完成设置”，点击“确定”按钮进入游戏。
3. **macOS版**
下载sdlpal-macos.dmg并挂载，将其中的Pal.app拷贝至PAL游戏目录后运行。
4. **Linux版**
下载sdlpal-linux，拷贝至PAL游戏目录，赋予可执行权限后运行。

## 使用iOS版和UWP版SDLPal（操作步骤较复杂）
1. **iOS版**
用安装非AppStore应用程序的办法安装sdlpal-impactor.ipa（请自行查找详细步骤）。将iOS设备连接至iTunes，将**PAL游戏的所有文件通过iTunes的文件共享直接复制到SDLPAL APP的共享目录**（请参考[https://support.apple.com/zh-cn/HT201301](https://support.apple.com/zh-cn/HT201301)）。
2. **UWP版**
打开“设置”>“更新和安全”>“开发者选项”，切换至“开发人员模式”并确定。下载sdlpal-uwp.zip并解压缩至UWP设备存储。在Add-AppDevPackage.ps1上点击鼠标右键后选择“使用 PowerShell 运行”>点击“打开”。在弹出的PowerShell窗口中根据提示确认安装（如安装证书的步骤触发UAC提示，请确认通过）。完成后您可以在Windows APP中找到SDLPal并启动。之后的设置请参考Android版设置，设置完成后需要再次在Windows APP中找到SDLPal并启动。

## 使用其它平台版本的SDLPal
请参考“设置入门”一节和README.md，按照对应平台的自制软件使用方式使用。