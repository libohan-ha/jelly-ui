# Jelly UI · 50

[**在线体验 · Live demo**](https://libohan-ha.github.io/jelly-ui/)　·　[**下载单文件 · Download HTML**](https://github.com/libohan-ha/jelly-ui/raw/refs/heads/main/index.html)　·　[English](#english)　·　[MIT](LICENSE)

50 个可以按、拨、拉的控件，装在一份 HTML 里。试试把摇杆拉到底再松开，或把一封信甩出屏幕，再按撤销接回来。

[![Seven groups of spring-driven controls. 从开关到滑动解锁，七组控件的实际演示。](assets/preview.gif)](https://libohan-ha.github.io/jelly-ui/)

最初 8 个控件的灵感来自 [ゆいどっと（@yu1dot）的动效演示](https://x.com/yu1dot/status/2120825584947487170)。这是独立编写的非官方实现，另有 42 个扩展示例，并非原作者发布的源码。

## 试一试

点击下面任一组名，直接打开对应页面。右下角 **播放演示** 会依次演示当前组，按 `Esc` 停止，也可以直接接手操作。切换分组时，地址栏会更新，复制链接就能分享当前组。

| 分组 | 控件 | 推荐动作 |
| --- | --- | --- |
| [经典 · 8](https://libohan-ha.github.io/jelly-ui/#original) | 信号灯、标签页、日期选择、单选按钮、下载与上传、模拟摇杆、字母指示器、加减计数 | 拉摇杆绕一圈，或左右拨动字母 |
| [选择 · 7](https://libohan-ha.github.io/jelly-ui/#choose) | 星级评分、弹性开关、任务勾选、分段选择、颜色选择、点赞、收藏书签 | 按住第一颗星滑到第五颗 |
| [调节 · 7](https://libohan-ha.github.io/jelly-ui/#tune) | 弹力滑杆、双端范围、音量调节、旋转调节、混音推子、刻度尺、二维触控板 | 把滑杆拖出边界，再松开 |
| [导航 · 7](https://libohan-ha.github.io/jelly-ui/#nav) | 应用程序坞、菜单切换、分页器、步骤导航、面包屑、下拉选择、悬浮操作 | 在程序坞的图标之间来回扫过 |
| [输入 · 7](https://libohan-ha.github.io/jelly-ui/#input) | 搜索框、密码显隐、验证码、标签输入、输入校验、消息发送、时间滚轮 | 搜索“柠”，或上下拨动时间 |
| [手势 · 7](https://libohan-ha.github.io/jelly-ui/#gesture) | 左滑删除、下拉刷新、滑动解锁、拖拽排序、卡片堆叠、双击放大、底部抽屉 | 长距离左滑删除示例邮件，再撤销 |
| [反馈 · 7](https://libohan-ha.github.io/jelly-ui/#feedback) | 播放进度、播放暂停、通知铃铛、消息提示、加载按钮、录音按键、卡片翻转 | 拖动波形定位，或把卡片翻过来 |

**离线运行：** 下载 [index.html](index.html)，用现代浏览器打开。不用安装依赖、启动服务器或构建。输入内容只在当前页面处理；密码显隐使用固定样例。上传、收发消息、播放和录音只是界面模拟，不传输文件、不访问麦克风，也不播放音频。请勿输入真实密码或验证码。

## English

**50 tactile UI studies in one HTML file.** Download `index.html` and open it locally. No framework, build step or server. Use the seven category buttons or the arrows to explore. Select **播放演示** (Play demo) to run the current set, then press a control to take over. `Esc` stops the tour.

- [Classics](https://libohan-ha.github.io/jelly-ui/#original) — pull the joystick to its limit and let it overshoot center.
- [Selection](https://libohan-ha.github.io/jelly-ui/#choose) — sweep across the stars, slide the switch or pop a heart.
- [Adjustment](https://libohan-ha.github.io/jelly-ui/#tune) — stretch a slider past its end stop, turn the dial or drag the XY pad.
- [Navigation](https://libohan-ha.github.io/jelly-ui/#nav) — glide across the dock and open the floating action menu.
- [Input](https://libohan-ha.github.io/jelly-ui/#input) — type into local search, validate a sum or spin the time wheels.
- [Gestures](https://libohan-ha.github.io/jelly-ui/#gesture) — swipe to delete and undo, reorder tiles or double-tap to zoom.
- [Feedback](https://libohan-ha.github.io/jelly-ui/#feedback) — scrub a waveform, ring a bell or turn a card by hand.

Everything runs locally. File transfers, messages, recording and playback are UI simulations. No microphone access or audio. Use sample data only. The first eight studies were inspired by [ゆいどっと (@yu1dot)'s motion study](https://x.com/yu1dot/status/2120825584947487170). This unofficial project was implemented independently and adds 42 further studies.

### 弹簧是怎么动的？ · How it works

`motion()` 给每个运动方向保存当前位置、目标位置和速度。`tick()` 在每帧里分小步更新速度和位置。试着调低摇杆回中时的阻尼 `d`，你会看到它多晃几下。调高 `d`，它就更快停稳。

Each axis tracks a position, target and velocity. In `tick()`, stiffness `k` pulls the value toward its target, and damping `d` slows it down. Small integration steps keep the motion stable across frame rates. The spring loop stops when every axis settles. The page also respects `prefers-reduced-motion`.

```js
velocity += ((target - position) * k - velocity * d) * dt;
position += velocity * dt;
```

## 许可 · License

本仓库的实现代码采用 [MIT 许可](LICENSE)。预览动图由本项目页面录制。原帖、原视频及第三方作品不在此许可范围内。

The implementation is available under the [MIT License](LICENSE). The preview was captured from this project. The license does not cover the original post, video or other third-party work.
