# 《不知第几回的婚礼》简体中文补丁

**[下载 v1.2.14 Beta（ZIP · 9.7 MiB）](https://github.com/RaineIris/Wedding-CHS/raw/refs/heads/main/WeddingCN-1.2.14-beta.zip)**　·　[Steam 原作《何度目かの式》](https://store.steampowered.com/app/4485940/)　·　[SHA-256 校验](./WeddingCN-1.2.14-beta.sha256.txt)

Windows 和 Steam Deck 共用一个安装包。首次安装和更新都点上方链接，完整解压后再操作。

这是 RaineIris 制作的免费非官方汉化，使用 AI 辅助翻译与校对，涵盖五章正文、选项、记忆提示和主要界面。仅提供差分补丁，不含游戏本体。

**安装前**　请先安装 Steam 正版 Windows 版（制作基准为 Build 22780117），备份存档，退出游戏并预留 3 GB 空间。

## Windows

1. 在 Steam 库中右键游戏，选择 **管理 → 浏览本地文件**。
2. 把解压出的整个 `WeddingCN` 文件夹复制到打开的目录，与 `Wedding` 文件夹并排。若已看到 `Wedding.exe`，请返回上一级。
3. 打开 `WeddingCN`，双击 **`Install.cmd`**。看到 `Installed` 后，从 Steam 启动游戏。

## Steam Deck（实验性支持）

1. 首次安装前，用 Proton 启动一次游戏并退出。切到桌面模式，解压补丁。
2. 打开解压出的 `WeddingCN` 文件夹，在空白处按 **L2 → 在此处打开终端**。按 **Steam + X** 呼出键盘。
3. 输入下方命令并回车。脚本会自动查找游戏并安装中文字体，看到 `Installed` 后即可从 Steam 启动。

```bash
python3 install.py
```

<details>
<summary>更新、切换语言与卸载</summary>

- **更新**　已安装 1.2.1 或更高版本的补丁，可直接更新，无需卸载。退出游戏，把旧的 `WeddingCN` 文件夹改名留存，再按上方步骤安装最新版。
- **切换语言**　Windows 在游戏设置中点击「语言」或按 L，保存进度后退出并重启。Deck 上的切换功能尚未验证，建议用还原命令切回日文。
- **卸载**　退出游戏，在 `WeddingCN` 中双击 `Restore.cmd`（Windows），或在该目录的终端运行 `python3 install.py restore`（Deck）。请保留原版备份。

</details>

<details>
<summary>安装失败与问题反馈</summary>

Deck 找不到游戏时，请按 Windows 第 1、2 步放置文件夹，再运行安装命令。若提示 `Mismatch`，请核对游戏版本和目录，勿强制覆盖。安装程序未签名，包内附 `Setup.cs` 和《先读我.txt》。

尚未完成全路线测试，个别图片可能保留日文。[反馈问题](https://github.com/RaineIris/Wedding-CHS/issues)时请附系统、游戏 Build 和补丁版本。标题请勿剧透，涉及剧情的内容请折叠，截图请遮住个人信息。

</details>

---

原作及素材归各自权利人所有。汉化永久免费，禁止盗卖、分流及商业使用。分享请仅转发[本项目链接](https://github.com/RaineIris/Wedding-CHS)。Deck 字体 RainDeckKai 基于霞鹜文楷修改，遵循 SIL OFL 1.1，许可见包内 `files/OFL.txt`。
