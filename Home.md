本项目是一些安装配置VPN服务或者代理服务的 Ansible Playbook . 

目前包含的模块如下, 大部分模块都处于基本可用，但是没有经过详细测试的状态。

* PPTP
* L2TP  (over ipsec , with pre-shared key)
* OpenVPN
* IKEV1
* IKEV2
* Shadowsocks
* spdy-proxy
* apnp (squid + shadowsocks tunnel) 