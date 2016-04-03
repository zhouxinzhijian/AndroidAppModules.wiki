Welcome to the AndroidAppModules wiki!

集流行开源库搭建的快速开发模型

![架构图](https://raw.githubusercontent.com/zhouxinzhijian/Markdown/master/%E6%9E%B6%E6%9E%84%E5%9B%BE.png)
> 参考指导项目：[Android-CleanArchitecture](https://github.com/android10/Android-CleanArchitecture)

## 基于Rx驱动的MVVM架构模式
* Rxjava，RxAndroid，Lambda
* MVVM（DataBinding）（ButterKnife可能用不到） [示例项目](https://github.com/LyndonChin/MasteringAndroidDataBinding)
* EventBus
* ...

## 公共基础库的选择使用（以支持Rx调用为优先原则）
* 网络库及JSON to POJO：retrofit，okhttp，gson
* 依赖注入库：Dagger2
* 数据库：DBFlow
* 本地文件，hawk
* 图片库：Glide
* 声音库
* 视频库
* 自动更新
* 视频图片处理（GPUFilter)及各种贴纸编辑等（该功能可以用loadAPK形式加载）（VideoEdit，ImageEdit）
* IM（融云）
* 动态加载（loadAPK）
* Logger
* Push（爱心推）
* ShareSDK（分享）
* ADSDK（广告SDK）
* analytics ( Twitter( fabric)， Umeng，Google_Analytics）
* ...

## UI库
* PullTORefresh(下拉刷新)
* RecycleView(列表)
* ViewPagerIndicator（指示器）
* ProgressBar(进度条)
* Dialog(弹框)
* Notifaction（通知栏）
* Barrage(弹幕库)
* Toast
* FlowLebel（流式布局标签）
* SpannableString（emoji）
* 本地图片选择
* 换肤
* ...

## 工具 ：
* 启用StrictMode（启用严苛模式）
* Android Lint（识别代码问题等）
* 内存检测 leakcanary，Heap, MAT
* 卡顿检测 TraceView, 开启GPU线性分析
* 崩溃拦截 （CustomActivityOnCrash）
* 热修复（HotFix）
*  开发视图检查（打开显示布局边界, ViewInspector）
* ...

## 流程
* Git（gitflow）
* Gradle打包
* ...

## 代码格式
* square/java-code-styles
* ...

## 美学设计（sketch)
* [sketch](http://www.sketchcn.com/)

## 题外话（设计模式）


## 参考方案(以流行度排行）
* 网络库：retrofit，volley, android-async-http，afinal/xUtils， netty
* 数据库：greenDAO, ActiveAndroid, DBFlow, realm-java（暂不使用）
* 本地数据存储：hawk, rx-preferences，Paper, SharedPreferences，StringFile
* 图片库：Glide, Fresco, Picasso, ImageLoder（支持gif优先）
##### 媒体库：
* 视频
1. [哔哩哔哩ijkplayer](https://github.com/Bilibili/ijkplayer),
2. [多界面及列表展示的VideoPlayerManager](https://github.com/danylovolokh/VideoPlayerManager),
3. [ExoPlayer](https://github.com/google/ExoPlayer)，Demo **[OkPlayer](https://github.com/succlz123/OkPlayer)**
4. [VideoView定制样式UniversalVideoView](https://github.com/linsea/UniversalVideoView)
5. 防网易**[jiecaovideoplayer](https://github.com/lipangit/jiecaovideoplayer)**
**[AndroidVideoPlayer](https://github.com/xiongwei-git/AndroidVideoPlayer)**
6. [TextureView定制fenster](https://github.com/malmstein/fenster)
7. [VitamioBundle](https://github.com/yixia/VitamioBundle)
* 音频 
1. [MediaPlayer](https://github.com/geniusgithub/MediaPlayer)
2. [android-UniversalMusicPlayer](https://github.com/googlesamples/android-UniversalMusicPlayer)
3. [android-visualizer动画](https://github.com/felixpalmer/android-visualizer)
4. [防QQ转盘动画MusicPlayerView](https://github.com/iammert/MusicPlayerView)