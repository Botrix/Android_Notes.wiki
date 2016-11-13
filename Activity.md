# 1.2 Activity的生命周期

当Activity开始时，`onStart()`和`onResume()`总是会被调用

* `onCreate()`: 创建和实例化将在应用程序中使用的对象    初始化：加载布局、绑定事件
* `onResume()`: 启动当Activity位于前台时需要运行的Service或代码
* `onPause()`:  停止当Activity不在前台时不需要运行的Service或代码  停止动画 释放资源(Broadcast)   避免耗时操作
* `onStop()`:   使用`onStop()`执行更大、占用更多CPU的关闭操作，比如向数据库写入信息。
* `onDestroy()`:在Activity销毁前释放资源

应经常使用`onStart()`回调方法作为`onStop()`方法的对应部分