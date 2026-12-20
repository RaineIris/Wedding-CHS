# 不知第几回的婚礼 · 何度目かの式

**[点击下载简体中文补丁 v1.2.13 Beta（9.7 MiB）](https://github.com/RaineIris/Wedding-CHS/raw/refs/heads/main/WeddingCN-1.2.13-beta.zip)**　·　[Steam 原作](https://store.steampowered.com/app/4485940/)　·　[校验文件](./WeddingCN-1.2.13-beta.sha256.txt)

RaineIris 的免费非官方汉化，使用 AI 辅助翻译与校对。覆盖五章正文、选项、记忆提示和主要界面，保留原作敬称及日式语气。仅提供差分补丁，需要 Steam 正版 Windows 版（制作基准 Build 22780117）。

**1.2.13 Beta** 按上下文校订问候、应答和称呼，修正几处断行。

**1.2.12 Beta** 补译章节过场的「待续」，润色一处对白。Windows 与 Steam Deck 安装器会在写入前校验 13 个配套文件。请保留完整的补丁文件夹，方便日后还原。

[下载旧版 1.2.10 Beta](./WeddingCN-1.2.10-beta.zip) · [旧版校验文件](./WeddingCN-1.2.10-beta.sha256.txt)

**1.2.10 Beta** 修复 1.2.4 起部分界面图片的数据偏移。「记忆」按钮普通和选中状态恢复到 1.2.2 的图像，保留新版地图与文字排版。Windows 与模拟 Steam Deck 安装后均已核对 182 张图片，掌机实机效果待确认。

**1.2.8 Beta** 改进选项页「记忆」按钮首次显示及读档后的对齐。已做模拟测试，实机效果待确认。

**1.2.7 Beta** 调整选项页左上角「记忆」按钮的对齐，修正剧情图右侧中文简介行距。

**1.2.6 Beta** 主对话框正文与姓名恢复原版 44 号字，保留中文回看的分行，回看仍为 36 号字。喜欢大字的玩家可以继续使用 [1.2.5 Beta](./WeddingCN-1.2.5-beta.zip)。从新版退回旧版前，请先用新版还原。

**1.2.5 Beta** 调整地图高亮和普通标签的覆盖范围，定位图标与文字改为并排显示。回看姓名和正文恢复到原版 36 号字，保留主对话框大字。

**1.2.4 Beta** 补齐地图未选中时的中文地名，把「当前位置」移到花形标记上方，修正界面图片对齐。

**1.2.3 Beta** 放大中文主对话框的正文，按可用宽度重新断行，较长的对白自动缩小。保留原有回看记录。已在本机副本测试升级和还原，尚未在掌机上实测画面。

## 安装前

点击上方下载链接，**完整解压**。请预留 3 GB，备份存档，退出游戏。从 1.2.1 至 1.2.12 升级时可直接运行新版安装程序，旧的 WeddingCN 文件夹可先改名留存。其他版本如校验不通过，请先用对应旧版还原。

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

先用 Proton 启动一次游戏，再完全退出。在桌面模式完整解压后，直接进入下载目录里的 WeddingCN（脚本自动查找 Steam 库，如找不到再按上图放置），空白处按 L2，选择「在此处打开终端」。Steam + X 可呼出键盘。

安装并添加字体用 `python3 install.py`，还原用 `python3 install.py restore`。无需 sudo。建议保持中文，切换工具在 Proton 下尚未验证。

## 测试与反馈

两个安装入口均在本机游戏文件副本上测试了安装和还原，尚未完成 Deck 真机和全路线验证。个别图片和制作人员姓名可能保留日文。请保留原版备份。遇到版本不符请勿强行覆盖，更多说明见包内《先读我.txt》。安装程序未签名，包内附 Setup.cs。

[反馈问题](https://github.com/RaineIris/Wedding-CHS/issues) 时请注明系统、游戏版本和补丁版本。请勿在标题剧透，含剧情的内容请用折叠区，并遮住个人信息。

原作权利归各权利人所有。Deck 使用霞鹜文楷的修改子集 RainDeckKai，许可见包内 files/OFL.txt。

**ZIP SHA-256**  
`5fcaac5d26b8794bbc9f000362e48ea125e2cbc00ffbe99e200e620583680c23`
