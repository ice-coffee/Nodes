# Ubuntu 24.04 LTS 安装（刷机）教程

## 目录

1. [准备阶段](#一准备阶段)
2. [BIOS/UEFI 设置](#二biosuefi-设置刷机失败的高发区)
3. [安装过程（桌面版）](#三安装过程桌面版-2404-新安装器)
4. [装完后的必做配置](#四装完后的必做配置国内环境)
5. [开发环境：Android Studio](#五开发环境下载任意版本的-android-studio)
6. [开发环境与工具链](#六开发环境与工具链javapythonadb终端)
7. [附录：官方资源](#附录官方资源)

## 一、准备阶段

### 1.1 下载 ISO 与校验

官方地址：<https://releases.ubuntu.com/24.04/>

需要下载三个文件：

```
ubuntu-24.04.x-desktop-amd64.iso
SHA256SUMS
SHA256SUMS.gpg
```

**校验哈希**（强烈建议，避免半包下载或镜像被篡改）：

```bash
# Linux
sha256sum -c SHA256SUMS --ignore-missing

# macOS
shasum -a 256 -c SHA256SUMS --ignore-missing
```

```powershell
# Windows PowerShell
Get-FileHash .\ubuntu-24.04.x-desktop-amd64.iso -Algorithm SHA256
```

将输出与 `SHA256SUMS` 中对应行逐位比对。

**校验签名**（可选，更严谨）：

```bash
gpg --keyid-format long --verify SHA256SUMS.gpg SHA256SUMS
```

### 1.2 在 macOS 上制作启动盘

1. 下载 macOS 版：<https://etcher.balena.io/>
2. `Flash from file` → 选择下载好的 ISO
3. `Select target` → 勾选 U 盘
4. 点 `Flash`
5. 写入完成后 Etcher 会自动校验，显示 `Flash Complete!` 即可拔盘

## 二、BIOS/UEFI 设置（刷机失败的高发区）

### 2.1 进入启动菜单 / BIOS 的按键

| 品牌 | 启动菜单 | BIOS 设置 |
|---|---|---|
| 联想 | F12 | F2 / Fn+F2 |
| 联想 ThinkPad | F12 | F1 |
| 戴尔 | F12 | F2 |
| 惠普 | F9 | F10 |
| 华硕 | Esc / F8 | F2 / Del |
| 宏碁 | F12 | F2 |
| 微星 / 技嘉 | F11 / F12 | Del |

### 2.2 必须检查的项

- **Secure Boot（安全启动）**
  - Ubuntu 官方镜像支持 Secure Boot，可保持开启
  - 但安装 NVIDIA 闭源驱动、VirtualBox 等 DKMS 模块时，需要完成 **MOK 注册**：安装过程中会弹出蓝色界面，选择 `Enroll MOK` → `Continue` → 输入密码；重启后再进一次 MOK 界面确认
  - 不想折腾可先关闭 Secure Boot，装完再开
- **Fast Boot / 快速启动**：**关闭**（否则可能直接跳过 U 盘）
- **Intel RST / RAID / Optane 模式**：必须改成 **AHCI**，否则安装器看不到硬盘

  ```cmd
  :: Windows 下先执行，避免改 AHCI 后蓝屏
  bcdedit /set {current} safeboot minimal
  ```

  重启进 BIOS 改成 AHCI → 进 Windows 执行 `bcdedit /deletevalue {current} safeboot` → 正常重启
- **CSM / Legacy Boot**：**关闭**，使用纯 UEFI 模式
- **TPM**：仅在需要 24.04 的 TPM 全盘加密时开启

## 三、安装过程（桌面版 24.04 新安装器）

### 3.1 启动安装器

1. 插入 U 盘，开机按启动菜单键
2. 选择 `UEFI: <U盘名称>`
3. 在 GRUB 菜单选 **Try or Install Ubuntu**

**卡在黑屏 / 花屏 / LOGO 时的处理**：

- GRUB 菜单按 `e` 编辑启动项，在 `linux` 行末追加 `nomodeset`，按 `Ctrl+X` 启动
- 或直接在启动菜单选 **Safe graphics** 模式
- 装好后想永久生效：编辑 `/etc/default/grub` 中的 `GRUB_CMDLINE_LINUX_DEFAULT`，然后 `sudo update-grub`

### 3.2 安装向导逐项说明

1. **语言 / 键盘**：中文环境选「中文（简体）」，键盘选 `Chinese` / `English (US)`
2. **网络**：建议联网，安装器会顺带下载更新与第三方驱动
3. **安装类型**（24.04 新安装器分两类）：
   - **Interactive installation**：常规交互式安装
   - **Automated installation**：读取 autoinstall.yaml 无人值守安装
   - 交互式内还可选 **Default selection**（最小安装）或 **Extended selection**（含办公套件、工具等完整包）
4. **第三方软件**：勾选 "Install third-party software for graphics and Wi-Fi hardware"——NVIDIA 显卡、部分无线网卡必需
5. **磁盘方案**：
   - **Erase disk and install Ubuntu**：整盘清空，最简单
   - **Manual installation**：自定义分区
   - **Install alongside**：保留 Windows 双系统
   - 可选 **LUKS 全盘加密**：会要求设置密码，**务必牢记**，丢失即数据不可恢复
6. **账户**：用户名全小写、无空格；密码用于 sudo
7. **时区**：`Asia/Shanghai`
8. 等待完成 → **Restart Now** → **拔掉 U 盘**

## 四、装完后的必做配置（国内环境）

### 4.1 更新系统与切换国内源

```bash
# 1. 更新系统
sudo apt update && sudo apt full-upgrade -y

# 2. 换国内源（24.04 使用 deb822 格式）
sudo cp /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak
sudo sed -i \
  -e 's|http://archive.ubuntu.com/ubuntu/|https://mirrors.tuna.tsinghua.edu.cn/ubuntu/|g' \
  -e 's|http://security.ubuntu.com/ubuntu/|https://mirrors.tuna.tsinghua.edu.cn/ubuntu/|g' \
  /etc/apt/sources.list.d/ubuntu.sources
sudo apt update
```

### 4.2 fcitx5 中文输入法详细配置（X11 / Wayland 通用）

> 以下内容来自一台 Ubuntu 24.04.4 + GNOME 实机的完整安装记录，覆盖安装、切换、拼音、快捷键与简繁转换。

#### 安装

```bash
sudo apt update            # universe 源必须先索引，否则搜不到 fcitx5
sudo apt install -y \
  fcitx5 fcitx5-chinese-addons \
  fcitx5-frontend-gtk3 fcitx5-frontend-gtk4 \
  fcitx5-frontend-qt5 fcitx5-frontend-qt6 \
  fcitx5-config-qt
```

- 若提示 `fcitx5-config-qt` 不存在，换成 `fcitx5-configtool`

#### 把系统输入法切换为 fcitx5

```bash
im-config -n fcitx5        # 写入 ~/.xinputrc（不需 sudo）
cat ~/.xinputrc            # 应显示 run_im fcitx5
# 注销并重新登录（X11 下重新登录才会加载输入法环境变量）

pgrep -a fcitx5            # 期望看到 fcitx5 -d
pgrep -a ibus              # 期望无输出（@im=fcitx 后 IBus 不应再启动）
fcitx5 -d                  # 若未自动启动，手动拉起
```

验证环境变量（新开的终端里执行，应全部为 `fcitx`）：

```bash
env | grep -Ei 'GTK_IM_MODULE|QT_IM_MODULE|XMODIFIERS'
```

#### 添加拼音输入法

```bash
fcitx5-configtool
```

1. **Input Method（输入法）** 标签页取消勾选「仅显示当前语言」，搜索 **Pinyin（拼音）** 并加入当前输入法列表
2. 建议把 **Keyboard - English (US)** 排在拼音上面，打英文不受影响

#### 快捷键与修改方式

| 功能 | 配置文件 / 位置 | 默认键位 |
|---|---|---|
| 切换输入法（中英切换） | `~/.config/fcitx5/config` → `[Hotkey/TriggerKeys]` | `Control+space`，另有 `Zenkaku_Hankaku`、`Hangul` |
| 单按左 Shift 临时切英文 | 同上 → `[Hotkey/AltTriggerKeys]` | `Shift_L` |
| 轮换输入法 | 同上 → `[Hotkey/EnumerateForwardKeys]` | 空 |
| 简繁切换 | `~/.config/fcitx5/conf/chttrans.conf` → `[Hotkey]` | `Control+Shift+F` |
| 全角/半角 `Shift+Space`、中英标点 `Ctrl+.` | `fcitx5-configtool` 的拼音设置页 | — |

改法一（推荐）：`fcitx5-configtool` → **全局配置 → 快捷键 → 切换输入法**，点当前键位后直接按新组合键，立即生效并写回 `config`。

改法二：直接编辑文件，然后重载：

```ini
# ~/.config/fcitx5/config
[Hotkey/TriggerKeys]
0=Control+space
1=Control+Shift+space

[Hotkey/EnumerateForwardKeys]
0=Control+Shift
```

```bash
fcitx5-remote -r     # 重载配置
fcitx5-remote -t     # 验证：打印 1=中文 / 2=英文
```

## 五、开发环境：下载任意版本的 Android Studio

> Android Studio 从 2024.2 起改用「年份编号」命名（如 `2025.1.4.8`）。官方下载页默认只提供最新稳定版，需要历史 / 指定版本时用下面的方法。

### 5.1 官方历史版本归档页（最推荐）

<https://developer.android.com/studio/archive>

该页面按版本列出所有 Stable 与 Preview 版本，每个版本提供 Windows / macOS / Linux 安装包，直接点击下载即可。列表较长时用 Ctrl+F 定位版本号（如 `2025.1.4.8`）。

### 5.2 Linux 安装与创建桌面启动图标

```bash
# 1. 解压到指定目录（示例：~/Application）
tar -xzf android-studio-2025.1.4.8-linux.tar.gz -C ~/Application

# 2. 命令行启动
~/Application/android-studio/bin/studio.sh

# 3. 创建桌面启动图标
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/android-studio.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Android Studio
Comment=Android Studio
Exec=/home/你的用户名/Application/android-studio/bin/studio.sh %f
Icon=/home/你的用户名/Application/android-studio/bin/studio.svg
Terminal=false
Categories=Development;IDE;
StartupNotify=true
StartupWMClass=android-studio
EOF

# 4. 刷新桌面数据库并标记为可信（GNOME 下避免「不受信任」提示）
update-desktop-database ~/.local/share/applications
gio set ~/.local/share/applications/android-studio.desktop metadata::trusted true
```

> 将 `你的用户名` 替换为实际用户名；首次启动进入欢迎向导时，选择已有的 Android SDK 目录可避免重复下载。

## 六、开发环境与工具链（Java、Python、ADB、终端）

### 6.1 JDK 11

```bash
mkdir -p ~/.jdks && cd ~/.jdks
wget -O jdk11.tar.gz "https://api.adoptium.net/v3/binary/latest/11/ga/linux/x64/jdk/hotspot/normal/eclipse"
tar -tzf jdk11.tar.gz | head -3        # 能列目录说明包完整
sha256sum jdk11.tar.gz                 # 与官网 .sha256 比对
tar -xzf jdk11.tar.gz -C ~/.jdks
export JAVA_HOME=$(echo ~/.jdks/jdk-11*)
export PATH=$JAVA_HOME/bin:$PATH
java -version
```

国内下载慢时的镜像：清华 `mirrors.tuna.tsinghua.edu.cn/Adoptium/11/jdk/x64/linux/`、华为云 OpenJDK 11、阿里 Dragonwell 11。Oracle JDK 11 需登录账号且有许可限制，非项目要求不建议。

### 6.2 Python：系统自带与 `python` 命令

24.04 自带 **Python 3.12.x**（`/usr/bin/python3`），日常开发不需要重装：

```bash
python3 --version
python3 -m venv myenv && source myenv/bin/activate
```

- 系统里默认**没有 `python` 命令**，需要时用官方包（升级时链接自动跟随，最干净）：

  ```bash
  sudo apt install python-is-python3
  python --version && python3 --version   # 两者应一致
  ```

### 6.3 adb

```bash
sudo apt install -y adb                        # 只装 adb
adb version        # 例：Android Debug Bridge version 1.0.41 / 33.0.3
```

### 6.4 终端模拟器（terminator）

```bash
sudo apt install terminator
```

## 附录：官方资源

- Ubuntu 24.04 下载：<https://releases.ubuntu.com/24.04/>
- 官方桌面安装文档：<https://ubuntu.com/tutorials/install-ubuntu-desktop>
- 服务器 autoinstall 文档：<https://ubuntu.com/server/docs/install/autoinstall>
- Ubuntu 论坛：<https://discuss.ubuntu.com/>
- Ask Ubuntu：<https://askubuntu.com/>

*本文档基于 Ubuntu 24.04 LTS 编写，24.04.x 点版本界面可能略有差异，核心流程一致。*
