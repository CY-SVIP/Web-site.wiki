例：`ipconfig`

`ipconfig /all`

显示本机TCP/IP配置的详细信息；

`ipconfig /release`

DHCP客户端手工释放IP地址；

`ipconfig /renew`

DHCP客户端手工向服务器刷新请求；

`ipconfig /flushdns`

清除本地DNS缓存内容；

`ipconfig /displaydns`

显示本地DNS内容；

`ipconfig /registerdns`

DNS客户端手工向服务器进行注册；

`ipconfig /showclassid`

显示网络适配器的DHCP类别信息；

`ipconfig /setclassid`

设置网络适配器的DHCP类别。

`ipconfig /renew “Local Area Connection”`

更新“本地连接”适配器的由 DHCP 分配 IP 地址的配置

`ipconfig /showclassid Local*`

显示名称以 Local 开头的所有适配器的 DHCP 类别 ID

`ipconfig /setclassid “Local Area Connection” TEST`

将“本地连接”适配器的 DHCP 类别 ID 设置为 TEST

`Ipconfig /?`

参数查询