> 用户在 App Store 上看到的包大小，是：
> * .app 文件
> * 的二进制部分被加壳后
> * 再经过 app slicing  的大小。
开发者上传APP 前可以在苹果的 itunes connect 后台查看，开发者可以看到当前版本针对不同机型的大小（包括install size 和 download size）Install Size 是这个 app 安装后，会占用的磁盘大小；Download Size是APP经过压缩后的大小，即下载大小。有时候下载 App 的时候，会提示：“此项目大于150MB，(2019/05/31,这个大小被提高到200M) ，除非此项目支持增量下载，否则您必须连接至WiFi才能下载。”。 这里的 150M (200M) 限制，是针对下载大小。
