配置文件各项说明  

各选项说明（注意，你应该修改使用initcfg.sh脚本初始化后的user-config.json）：

Name | Explanation | 中文说明
---- | ----------- | -------
server | the address your server listens | 监听地址
server_ipv6 | the ipv6 address your server listens | ipv6地址
server_port | server port | 监听端口
local_address | the address your local listens | 本地地址
local_port	|local port	|本地端口
password	|password used for encryption	|密码
timeout	|in seconds	|超时时间
udp_timeout	|in seconds	|UDP链超时时间
udp_cache	|cache size	|UDP链缓冲区大小
method	|default: "aes-256-cfb", see Encryption	|加密方式
protocol	|default："origin"	|协议插件，默认"origin"
protocol_param	|default：""	|协议插件参数，默认""
obfs	|default："tls1.2_ticket_auth_compatible"	|混淆插件，默认"tls1.2_ticket_auth_compatible"
obfs_param	|default：""	|混淆插件参数，默认""
redirect	|default：""	|重定向参数，默认""
dns_ipv6	|default:false	|是否优先使用IPv6地址，有IPv6时可开启
fast_open	|use TCP_FASTOPEN, true / false	|快速打开(仅限linux客户端)
workers	|number of workers, available on Unix/Linux	|线程（仅限linux客户端）
verbose	|display verbose debug info	|显示调试信息
connect_verbose_info	|display connection verbose info	|显示连接信息
forbidden_ip	|forbidden IP set for outbound	|阻止连接到此IP列表
forbidden_port	|forbidden port set for outbound	|阻止连接到此端口列表
ignore_bind	|not bind the IP set	|不绑定的IP列表
out_bind	|force bind this IPv4 IP	|强制绑定此IPv4地址
out_bindv6	|force bind this IPv6 IP	|强制绑定此IPv6地址
additional_ports	|additional ports for multiuser mode	|多用户模式下配置额外端口
speed_limit_per_con	|rate limit for each connection	|单连接限速，单位KB
speed_limit_per_user	|rate limit for each user	|单用户限速，单位KB