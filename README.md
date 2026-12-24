# 站起来 2.3.2 · 锁屏计站立，休眠自动下班

**[下载 Windows x64 免安装版 · 12.2 MiB](https://github.com/Vinevil/StandUp/releases/download/v2.3.2/StandUp-2.3.2-naiwa-original-win-x64.zip)**　·　[SHA-256 校验](https://github.com/Vinevil/StandUp/releases/download/v2.3.2/StandUp-2.3.2-naiwa-original-win-x64.sha256)　·　[使用说明](使用说明.txt)　·　[素材与许可](NOTICE.md)

- 锁屏就视为离开工位。工作、娱乐或已暂停的倒计时都会转为站立。已经站立时接着计时，次数不变。
- 解锁后仍显示累计站立时间。点「回到工位」开始下一轮。若锁屏前提醒已弹出，锁屏会收起提醒并保留这段站立时间。
- 电脑睡眠或休眠时自动下班。即使已经锁屏，也只统计到休眠时刻。唤醒后保持未上班，需要继续记录时再点「上班」。
- 日报和 CSV 新增「休眠下班」标记。比如中午 12 点锁屏，12 点 10 分休眠，下午 1 点唤醒，报告只增加 10 分钟站立。

<p align="center">
  <img src="work.png" width="332" alt="工作倒计时">
  <img src="back.png" width="332" alt="站立正计时">
</p>

[查看带有休眠下班记录的每日报告示例](report.png)

### 安装与更新

解压整个 **`StandUp-2.3.2-naiwa-original-win-x64.zip`** 到可写文件夹，双击 **站起来.exe**。适用于 Windows 10 / 11 x64，需要 Microsoft Edge WebView2 运行时，程序未签名。GitHub 自动生成的 Source code 归档只包含本版发布资料。

更新 2.x 前请从托盘退出旧版，备份并保留原来的 `data` 文件夹。1.x 用户请解压到新目录。

<details>
<summary>ZIP 的 SHA-256</summary>

```text
4f181d306981dcd2671a9309a0aca81a362c54dd508562ece553e35184b34955
```

</details>

桌宠场景基于 [RedIce007/YIERBUBU](https://github.com/RedIce007/YIERBUBU)。角色、动画和原声归相应权利人所有，仅供个人学习和非商业自用。
