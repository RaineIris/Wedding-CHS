# 不知第几回的婚礼 · 何度目かの式

**[点击下载简体中文补丁 v1.2.1 Beta（16.6 MiB）](https://github.com/RaineIris/Wedding-CHS/raw/refs/heads/main/WeddingCN-1.2.1-beta.zip)**　·　[Steam 原作](https://store.steampowered.com/app/4485940/)　·　[校验文件](./WeddingCN-1.2.1-beta.sha256.txt)

RaineIris 的免费非官方汉化，使用 AI 辅助翻译与校对。覆盖五章正文、选项、记忆提示和主要界面，保留原作敬称及日式语气。仅提供差分补丁，需要 Steam 正版 Windows 版（制作基准 Build 22780117）。

## 安装前

点击上方下载链接，**完整解压**。请预留 3 GB，备份存档，退出游戏。装过其他版本请先用旧版还原。

Steam 库 → 游戏齿轮 → 管理 → 浏览本地文件。将解压后的整个 `WeddingCN` 文件夹复制进去，与原来的 `Wedding` 文件夹并排。

```text
Steam 打开的目录
├── Wedding
│   └── Wedding.exe
└── WeddingCN
    ├── Install.cmd
    ├── Restore.cmd
    ├── install.py
    ├── 先读我.txt
    └── files 等其他文件
```

如果直接看到了 Wedding.exe，请返回上一级。

### Windows 10 / 11

打开 WeddingCN，双击 **Install.cmd**。看到 Installed 后，从 Steam 启动。设置里点击语言或按 L，保存后正常退出并重启即可切换。还原时退出游戏，双击 **Restore.cmd**。

### Steam Deck · 实验支持

先用 Proton 启动一次游戏，再完全退出。在桌面模式进入 WeddingCN，空白处按 L2，选择「在此处打开终端」。Steam + X 可呼出键盘。

安装并添加字体用 `python3 install.py`，还原用 `python3 install.py restore`。无需 sudo。建议保持中文，切换工具在 Proton 下尚未验证。

## 测试与反馈

两个安装入口均在本机游戏文件副本上测试了安装和还原，尚未完成 Deck 真机和全路线验证。个别图片和制作人员姓名可能保留日文。请保留原版备份。遇到版本不符请勿强行覆盖，更多说明见包内《先读我.txt》。安装程序未签名，包内附 Setup.cs。

[反馈问题](https://github.com/RaineIris/Wedding-CHS/issues) 时请注明系统、游戏版本和补丁版本。请勿在标题剧透，含剧情的内容请用折叠区，并遮住个人信息。

原作权利归各权利人所有。Deck 使用霞鹜文楷的修改子集 RainDeckKai，许可见包内 files/OFL.txt。

**ZIP SHA-256**  
`13b28f0ccea7756f479098deb89d5731e031259f985a0c7a0ff5960e0f0590dc`
