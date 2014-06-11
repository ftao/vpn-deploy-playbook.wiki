这篇文章介绍了如何安装 IKEv2 VPN Server . 
**警告: 本文尚未完成**

# 系统要求
1. ubuntu 14.04 或者更高版本
2. 拥有root权限

# 步骤

1. 在 ansible_hosts 中加入你的服务器信息.
  ```
  testvm ansible_ssh_host=192.168.1.14 ansible_ssh_user=vagrant  ansible_sudo=true

  [ipsec]
  testvm 
  ```

2. 在本地生成证书
   ```
   TODO: 
   ```

3. 在 `hosts_vars/testvm.yml` 配置如下变量

  ```
  ipsec_enable_ikev2: true
  ipsec_domain: "ipsec.example.com"
  ipsec_cert: ipsec.cert
  ipsec_key: ipsec.key

  ipsec_use_radius: true
  ipsec_radius_servers:
    - host: 127.0.0.1
      secret: some-radius-secret
  ```

3. 执行
  ```
  ansible-playbook  ipsec.yml  -l testvm
  ```
