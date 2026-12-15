<p align="center">
  <img src="docs/images/v2.0.1/cover.png" width="100%" alt="站起来 StandUp 2.0.1 · 一二、奶蛙和布布陪你专注，也提醒你起身">
</p>

<p align="center">
  <strong>站起来 · StandUp</strong>　｜　久坐提醒与桌宠陪伴
</p>

<p align="center">
  <a href="https://github.com/Vinevil/StandUp/releases/download/v2.0.1/StandUp-2.0.1-naiwa-original-win-x64.zip"><img src="docs/images/v2.0.1/download.png" width="312" alt="下载 StandUp 2.0.1 Windows x64 免安装版 ZIP"></a>
</p>

<p align="center">
  Windows 10 / 11 x64　·　12.1 MiB　·　离线运行<br>
  <a href="https://github.com/Vinevil/StandUp/releases/latest">最新发布</a>　·　<a href="https://github.com/Vinevil/StandUp/blob/v2.0.1/使用说明.txt">使用说明</a>　·　<a href="https://github.com/Vinevil/StandUp/releases/download/v2.0.1/StandUp-2.0.1-naiwa-original-win-x64.sha256">SHA-256 校验</a>
</p>

解压整个 [**Windows 便携包**](https://github.com/Vinevil/StandUp/releases/download/v2.0.1/StandUp-2.0.1-naiwa-original-win-x64.zip)，双击 **站起来.exe**，第一轮计时就开始了。默认每工作 **30 分钟**，提醒你起身活动 **2 分钟**。点托盘里的时钟，随时可以打开控制中心。

## 到点了，先站一会儿

<p align="center">
  <img src="docs/images/v2.0.1/wave.png" width="260" alt="闹钟归零后震铃，奶蛙挥手提醒">
  <img src="docs/images/v2.0.1/card.png" width="406" alt="提醒卡显示“做得专心，不一定要做得很久”，可开始活动、稍后 1 分钟或换一句">
</p>

单击桌宠身旁的双铃闹钟，平时可以**暂停或继续**，到点可以**停震并打开提醒卡**。如果还差一行没写完，点「稍后 1 分钟」，一分钟后闹钟会再次震动。点「换一句」只换语录，计时照常。

想把桌面留给手头的事？在控制中心点「显示浮窗」，再把它拖到没有任务栏的屏幕边缘。浮窗会收成一条窄边（宽 4 个逻辑像素），鼠标移上去就能展开。

<p align="center">
  <img src="docs/images/v2.0.1/countdown.png" width="166" alt="工作倒计时">
  <img src="docs/images/v2.0.1/alert.png" width="166" alt="到点，等待确认">
  <img src="docs/images/v2.0.1/rest.png" width="166" alt="确认后开始两分钟活动">
  <img src="docs/images/v2.0.1/done.png" width="166" alt="活动结束，等待下一轮">
</p>

收起提醒卡不会消耗休息时间。点「开始活动」后才开始倒计时，休息完成后，由你决定什么时候开启下一轮。

## 上班计时，下班护眼

<p align="center">
  <img src="docs/images/v2.0.1/focus.png" width="360" alt="海蓝主题的工作模式，默认工作 30 分钟、休息 2 分钟">
  <img src="docs/images/v2.0.1/play.png" width="360" alt="娱乐模式显示 45 分钟护眼倒计时，娱乐时间不计入工时">
</p>

- **工作模式**　只累计工作倒计时运行的时间。暂停、等待确认、休息、锁屏和休眠期间都不计入工时。
- **娱乐模式**　切换后立即停止记录工时。可以选择每 45 或 60 分钟提醒你休息一下眼睛，也可以打开免打扰，只留桌宠陪伴。

## 换个伙伴，看看今天的专注记录

<p align="center">
  <img src="docs/images/v2.0.1/themes.png" width="360" alt="伙伴与外观，可选一二、布布、奶蛙和七种主题">
  <img src="docs/images/v2.0.1/stats.png" width="360" alt="深色主题的工时统计，包含今日时间轴、近七天柱状图和月度热力图">
</p>

**一二和布布**会跟着你敲键盘、动鼠标，换班时还会击掌。**奶蛙**会转头看向指针，打字时端出小木键盘。试着在两秒内连戳它三次，就能看到它从憋笑到躺下打滚的完整演出。换伙伴、换主题都不会重置倒计时。

- **工时统计**　查看今天的时间轴、近 7 天的专注时长和历史记录，按需导出 CSV。
- **声音**　在「偏好与语录」打开「提醒与互动音效」。默认静音，工作时只有主动逗奶蛙才会听到笑声。
- **外观**　七套主题各有一枚小景圆章。可以单独调整桌宠大小、透明度，也能用自己的图片装饰提醒卡。
- **语录**　打开 `data/quotes.txt`，每行写一句，保存为 UTF-8 后点「重载」。同一轮抽完再洗牌。

<sub>画面取自 Windows 版 v2.0.1。封面将三位伙伴的运行画面并排展示，实际使用时每次选择一位。工时统计为演示数据。</sub>

## 更新与数据

程序需要 Microsoft Edge WebView2 运行时。设置、语录和工时默认保存在程序旁的 `data` 文件夹，目录不可写时会回退到 `%LOCALAPPDATA%\app.vinevil.standup2\data`。键鼠同步可关闭，不记录键入的文字。

从 1.x 升级时，请解压到新文件夹。更新 2.x 前，先从托盘退出程序并备份原有的 `data`，避免用示例语录覆盖自己的内容。

本页介绍的是 [v2.0.1 正式版](https://github.com/Vinevil/StandUp/releases/tag/v2.0.1)。`main` 分支中的程序源码仍为 1.x，运行新版请下载上方的 Windows 便携包。

---

桌宠场景基于 [RedIce007/YIERBUBU](https://github.com/RedIce007/YIERBUBU)。角色、动画和原声归相应权利人所有，仅供个人非商业使用。详见[素材来源与许可说明](https://github.com/Vinevil/StandUp/blob/v2.0.1/NOTICE.md)。
