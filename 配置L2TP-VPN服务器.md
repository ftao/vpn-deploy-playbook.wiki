这篇文章介绍了如何安装 L2TP 服务器。

# 系统要求
1. ubuntu 12.04 或者更高版本
2. 拥有root权限

# 步骤

1. 在 ansible_hosts 中加入你的服务器信息.
  ```
  testvm ansible_ssh_host=192.168.1.14 ansible_ssh_user=vagrant  ansible_sudo=true

  [l2tp]
  testvm 
  ```

2. 在 `hosts_vars/testvm.yml` 配置如下变量
  ```
  ipsec_psk: "some-psk"                                                            
  l2tp_under_ipsec: true                                                                                                            
  l2tp_use_radius: false                                                           
  l2tp_users:                                                                      
    - username: "user1"                                                            
      password: "password1"                                                        
    - username: "user2"                                                            
      password: "password2" 

  openswan_l2tp_bind_ip: 192.168.1.14  #如果服务器有多块网卡，请配置这个地址为你想使用的IP
  ```

3. 执行
  ```
  ansible-playbook  l2tp.yml  -l testvm
  ```