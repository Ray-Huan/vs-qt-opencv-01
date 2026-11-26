# vs-qt-opencv-01

基于 Qt Widgets 与 OpenCV 的桌面图像工具：打开图片、播放视频、采集摄像头画面，支持抓帧保存与人脸/行人检测。

## 功能

| 操作 | 说明 |
|---|---|
| 打开图片 | 通过文件对话框选择图片，解码后显示在窗口中 |
| 打开视频 | 读取视频文件，按文件帧率定时取帧显示 |
| 打开摄像头 | 调用系统摄像头，周期性抓取画面 |
| 拍照 | 将当前帧保存为图片文件 |
| 识别 | 对当前帧执行人脸检测（Haar 级联），可选 HOG 行人检测 |

实现要点：`init()` 完成控件与定时器初始化；`readFarme()` 负责取帧与刷新；`faceRecongize()` 执行检测并在画面上绘制结果框。

## 环境要求

- Qt 5.15 或 Qt 6（Widgets 模块）
- OpenCV 4.x（core、imgproc、objdetect、highgui、videoio）
- Windows 10 及以上

## 构建

### Visual Studio

1. 安装 Qt VS Tools 并配置 Qt 版本
2. 在工程属性中设置 Qt 与 OpenCV 的包含目录、库目录
3. 打开 `vs-qt-opencv-01.sln` 编译

### qmake

```bash
qmake vs-qt-opencv-01.pro
mingw32-make      # 或 nmake / make
```

## 目录结构

```
vs-qt-opencv-01.pro / .pri    qmake 工程
vs-qt-opencv-01.sln / .vcxproj  Visual Studio 工程
vsqtopencv01.h / .cpp         主窗口与图像处理逻辑
vsqtopencv01.ui               Qt Designer 界面
1.xml                         Haar 级联分类器
```

## 已知限制

- 级联文件路径在代码中固定，移动工程目录后需要同步修改。
- 取帧使用固定间隔定时器，不跟随视频实际帧率；低性能机器上会丢帧。
- 图像处理逻辑与界面代码未分层，后续维护需要拆分。

## 许可

仓库未附带许可证文件。复用前请先提交 issue 说明用途。
