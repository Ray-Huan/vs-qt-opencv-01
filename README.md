# vs-qt-opencv-01

Qt Widgets + OpenCV 的桌面小工具：**打开图片 / 播放视频 / 开摄像头**，定时抓帧显示，随手拍照保存，并演示人脸检测（Haar 级联）与 HOG 行人检测。

写于 2024 年，属于「把 Qt 界面和 OpenCV 接起来」的练手项目——界面用 Designer 画，逻辑全在一个 Widget 里，结构简单直白。

## 功能

| 按钮 | 作用 |
|---|---|
| `open_image` | 打开本地图片，`cv::imread` 读入后转 `QImage` 显示 |
| `open_video` | 打开视频文件，按 `CAP_PROP_FPS` 定时取帧 |
| `open_camera` | 打开摄像头，按固定间隔抓帧 |
| `takepic` | 保存当前帧 |
| `identify` | 对当前帧做人脸检测，画出矩形框 |

核心函数：`init()` 初始化定时器与控件、`readFarme()` 取帧并刷新显示、`faceRecongize()` 做检测、`takepic()` 落盘。

## 构建

两条路，仓库里都留着：

**Visual Studio**（`.sln` + `.vcxproj`）

1. 装 Qt VS Tools，配置 Qt 版本
2. 修改工程里的 Qt / OpenCV 包含路径与库目录
3. 直接编译 `vs-qt-opencv-01.sln`

**qmake**（`.pro` + `.pri`）

```bash
qmake vs-qt-opencv-01.pro
nmake      # 或 make / mingw32-make
```

依赖：Qt 5/6 Widgets、OpenCV 4.x（`core`、`imgproc`、`objdetect`、`highgui`、`videoio`）。

## 已知问题

- 级联文件路径在代码里写死，换机器要改 `1.xml` 的位置。
- 帧率靠固定定时器，不跟随实际帧率，慢机器上会丢帧。
- 界面与逻辑没有分层，`vsqtopencv01.cpp` 一个文件 25 KB——这是当时的写法，现在会拆成 `CameraWorker` + `MainWindow`。

## 这个仓库的定位

练手留档。真正在维护的是 [MeetMind](https://github.com/Ray-Huan/MeetMind)（C++17 / Qt6 / CUDA）。

## License

仓库内未附许可证；如需复用请先开 issue 说明用途。
