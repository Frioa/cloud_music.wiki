## 播放器程序设计

Player：在主线程执行，负责管理 AudioChannel 与 VideoChannel。

AudioChannel：负责解码、播放音频

VideoChannel：负责解码、播放视频

SafeQueue: 线程安全的阻塞队列，通过**互斥锁、信号量**保证线程安全。

<img src="https://github.com/Frioa/cloud_music/blob/master/doc/wiki/player_chart.svg" />

