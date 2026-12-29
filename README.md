# PicoKVM Desktop

Luckfox PicoKVM 的桌面控制端，直接连接局域网里的设备，不经过云服务，也不需要改固件。

| 装在哪里 | 系统 | 下载 |
| --- | --- | --- |
| 手边的电脑 | Mac，Apple 芯片 | [PicoKVM Desktop 0.1.8（arm64）](https://github.com/Bizenits/picokvm-desktop-releases/releases/download/v0.1.8/PicoKVM-Desktop-0.1.8-mac-arm64.dmg) |
| 手边的电脑 | Mac，Intel | [PicoKVM Desktop 0.1.8（x64）](https://github.com/Bizenits/picokvm-desktop-releases/releases/download/v0.1.8/PicoKVM-Desktop-0.1.8-mac-x64.dmg) |
| 手边的电脑 | Windows，64 位 | [PicoKVM Desktop 0.1.8（zip）](https://github.com/Bizenits/picokvm-desktop-releases/releases/download/v0.1.8/PicoKVM-Desktop-0.1.8-win-x64.zip) |
| 被控制的 Mac（可选） | Apple 芯片和 Intel 通用 | [剪贴板助手 0.1.8](https://github.com/Bizenits/picokvm-desktop-releases/releases/download/clipboard-0.1.8/KVM-Clipboard-0.1.8.dmg) |

Mac 需要 macOS 13 或更高版本。不确定是哪种芯片时，点屏幕左上角的苹果图标 →“关于本机”。校验值和旧版本在[发布页](https://github.com/Bizenits/picokvm-desktop-releases/releases)。

这是测试版：Apple 芯片 Mac 已在真实 PicoKVM 上使用，Intel Mac 和 Windows 版还没有在真机上验证过。

## 安装客户端

### Mac

1. 打开 dmg，把 PicoKVM Desktop 拖进“应用程序”，再从“应用程序”里打开。
2. 程序没有苹果开发者签名，macOS 可能会拦一次。在提示里点“完成”，不要点“移到废纸篓”；然后打开“系统设置 → 隐私与安全性”，拉到底部，点“仍要打开”。
3. 询问是否允许访问本地网络时，选“允许”，否则找不到设备。

### Windows

1. 把 zip 完整解压到一个文件夹，运行里面的 `PicoKVM Desktop.exe`。
2. 出现“Windows 已保护你的电脑”时，点“更多信息”→“仍要运行”。

### 连接设备

电脑和 PicoKVM 在同一网段时会自动找到设备，也可以在搜索框里输入设备地址后按回车。固件 0.2.0 的两步验证登录目前还不支持。

---

## 剪贴板助手

用 PicoKVM Desktop 远程操作一台 Mac 时，让两台电脑之间直接 ⌘C / ⌘V。助手装在**被控制的那台 Mac** 上，两台电脑不需要网络互通。

### 安装助手

#### 1. 打开安装盘，双击图标

<img src="images/disk.png" width="480" alt="安装盘窗口示意图">

程序没有苹果开发者签名，macOS 可能会拦一次：

1. 在提示里点**“完成”**，不要点“移到废纸篓”。
2. 打开“系统设置 → 隐私与安全性”，拉到底部。
3. 点**“仍要打开”**，再确认一次。

#### 2. 点“安装”

<img src="images/install.png" width="380" alt="安装页面">

#### 3. 按提示授权

<img src="images/permission.png" width="380" alt="授权引导页面">

点“打开系统设置”，在列表里打开助手右边的开关。开关打开了但页面没有变化时，点“重新启动助手”。较新的 macOS 还会多一步“允许读取剪贴板”。

#### 4. 在客户端检测

<img src="images/connect.png" width="380" alt="连接客户端页面">

助手显示“已找到 KVM”后，回到手边的电脑，在 PicoKVM Desktop 里打开“更多 → 自动同步剪贴板”，点“检测助手”。

完成后，助手的页面会变成这样，窗口可以关掉，它会留在菜单栏里：

<img src="images/ready.png" width="380" alt="同步已开启页面">

### 更新助手

打开新版的安装盘，双击图标，点“更新”。旧版会自动退出。

- **从 0.1.7 或更早的版本更新**：需要重新允许一次“输入监控”，因为 0.1.8 换用了固定的签名。
- **从 0.1.8 往后更新**：授权会保留。

### 常见问题

**右下角闪过的二维码是什么？**
客户端正在从画面里取回你复制的文字，读完就消失。旁边的人或录屏能看到它，复制敏感内容前可以在菜单栏图标里暂停。

**有些内容为什么传不过去？**
目前只同步文字，图片和文件不行。密码管理器标记为保密的内容也不会传出。

**显示“没有找到 KVM”？**
确认 KVM 的 USB 线接在这台 Mac 上。改过 KVM 的 USB 名称或厂商编号时，打开“监听所有 USB 键盘”。

**重启后还能用吗？**
能，登录后会自动启动。停在登录界面时还不能同步。

**怎么卸载？**
点菜单栏图标 →“设置与帮助”→“卸载”。

### 隐私

“输入监控”权限只用来接收 KVM 的 USB 键盘传来的带标记数据，不记录普通按键。助手不联网。

---

剪贴板助手 0.1.8 的安装、授权引导和双向同步已在真实 KVM 和被控 Mac 上确认；“更新后保留授权”要等下一个版本才能在真机上确认。

这里只提供安装包，不含源代码。与 Luckfox 官方无关。
