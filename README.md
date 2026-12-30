# Jelly UI

**[在线体验 · Try the live demo](https://libohan-ha.github.io/jelly-ui/)** · [中文说明](#中文说明) · [English](#english) · [MIT](LICENSE)

把摇杆往右拉到底，松开。看它越过中心，再轻轻弹回来。

Pull the joystick all the way to the right, then let go. Watch it travel past the center before it settles.

[![Jelly UI 动效预览：切换信号灯、滑动日期、摇动摇杆、按下计数键。Animated preview of the eight spring-driven controls.](assets/preview.gif)](https://libohan-ha.github.io/jelly-ui/)

灵感来自 **[ゆいどっと（@yu1dot）的动效演示](https://x.com/yu1dot/status/2120825584947487170)**。这是独立编写的非官方实现，并非原作者发布的源码。

Inspired by **[ゆいどっと (@yu1dot)'s motion study](https://x.com/yu1dot/status/2120825584947487170)**. This is an independent, unofficial implementation, not the creator's source code.

## 中文说明

八个可以按、拖、拨的控件，都在一个 [index.html](index.html) 里。下载这一个文件，用浏览器打开即可离线体验。无需安装依赖，也不需要启动服务器。

点击右下角的 **播放演示**，就能看一遍全部动作。想自己试时，按下任意控件即可接手。按 `Esc` 可以停止演示。

| 控件 | 试试看 |
| --- | --- |
| 信号灯 | 从红灯拖到绿灯，观察圆形怎样变成圆角方块。 |
| 标签页 | 横拖切换，或用 `+` 和 `×` 新建、关闭标签。 |
| 日期选择 | 左右拨动日期，让数字穿过黑色圆窗。日期在 1 到 31 之间循环。 |
| 单选按钮 | 在两个选项之间来回切换，看外圈收缩、圆点弹出。 |
| 下载与上传 | 按住箭头上下拉，托盘会跟着弯曲。仅演示动效，不传输文件。 |
| 模拟摇杆 | 拉着摇杆绕一圈再松手，或试试键盘方向键。 |
| 字母指示器 | 左右拖动，让 A 到 E 轮流滚进中央的大圆。 |
| 加减计数 | 轻点一次加减 1，长按连续计数。 |

## English

Eight tactile controls live in a single [index.html](index.html). Download that file and open it in a modern browser. It runs offline, with no build step, package manager or server.

Select **播放演示** (Play) at the bottom right for a guided pass. Press a control to take over, or hit `Esc` to stop.

- **Switch and scrub.** Drag across the signal lights or the radio group. Slide between tabs, add one with `+`, or close one with `×`.
- **Spin the reels.** Swipe the dates (1–31) or letters (A–E). The characters move through a fixed opening while its edge stretches.
- **Pull and release.** Drag an arrow to bend its tray, or circle the joystick and let it spring back. The transfer buttons animate only; no files are sent or received.
- **Hold a key.** Tap `−` or `+` to change the count by one. Hold to repeat.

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
