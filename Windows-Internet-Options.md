如果你在 Windows 7 / 8 / 10 下，新安装的系统，运行 Shadowsocks 后，发现 IE 无法通过 ss 连接，同时在 ssr 的统计窗口内没有产生任何统计信息的话，很可能是没有关闭系统的安全选项，这种情况下系统将拒绝连接到 localhost (127.0.0.1)

打开你的 Internet 选项，找到如下页面

![](https://raw.githubusercontent.com/wiki/appso/shadowsocks-rss/ssie.png)

在红框处取消打钩，然后重启 IE 或 MS edge 即可