本项目是一些安装配置 VPN 服务或者代理服务的 [Ansible Playbook](http://docs.ansible.com/playbooks.html)。 

目前包含的模块如下，大部分模块都处于基本可用，但是没有经过详细测试的状态。也有一些模块已经实现，但没有列在这里，希望网友一起补充说明。

* PPTP
* L2TP (over ipsec , with pre-shared key)
* OpenVPN
* IKEV1
* IKEV2
* Shadowsocks
* ChinaDNS
* COW
* spdy-proxy
* apnp (squid + shadowsocks tunnel)