# webView 概述
Native 使用webView 作为容器来承载web 页面，iOS 中webView 有两种：UIWebView 和 WKWebView, 所谓webView 就是一个WebKit 内核的内置浏览器。WKWebView 是iOS8.0 后代替UIWebView（iOS7.0后）的出现，主要解决的是内存占用量大的问题。
## WKWebView 的使用
1、加载网页、加载本地页面
```
   NSString *path = [[NSBundle mainBundle] pathForResource:@"JStoOC.html" ofType:nil];
   NSString *htmlString = [[NSString alloc]initWithContentsOfFile:path encoding:NSUTF8StringEncoding error:nil];
  //加载本地html文件
  [webView loadHTMLString:htmlString baseURL:[NSURL fileURLWithPath:[[NSBundle mainBundle] bundlePath]]];
  //加载网页
  [webView loadRequest:[NSURLRequest requestWithURL:[NSURL URLWithString:@“http:/”]]];
```
2、前进、后退、刷新、监听加载进度
```
 //页面后退 
 [_webView goBack]; 
 //页面前进
 [_webView goForward]; 
 //刷新当前页面 
 [_webView reload]; 
```
3、配置信息
