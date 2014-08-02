这篇文章介绍了如何安装 APNP Server . 

# 系统要求
1. 国内一台服务器 
2. 国外一台服务器 
3. ubuntu 14.04 或者更高版本
4. 拥有root权限

# 步骤

1. 在 ansible_hosts 中加入你的服务器信息.
  ```
  testvm1 ansible_ssh_host=192.168.1.14 ansible_ssh_user=vagrant  ansible_sudo=true
  testvm2 ansible_ssh_host=192.168.1.15 ansible_ssh_user=vagrant  ansible_sudo=true

  [apnp-frontend]
  testvm1 
  [apnp-backend]
  testvm2 
  ```

2. 在 `hosts_vars/testvm1.yml` 配置连接到国外服务器的 shadowsocks 连接
   ```
   ss_server_host: "192.168.1.15"  #修改为国外服务器 的ip 地址                                                        
   ss_server_port: 8838                                                             
   ss_server_password: "some-password" 
   ```
3. 在 `hosts_vars/testvm2.yml` 配置 shadowsocks 服务器
   ```
   shadowsocks_provider: 'libev'   # 一定要用这个版本，应为用到转发模式                                                                                                                     
   shadowsocks_servers:                                                                                                                                    
     default:                                                                       
       port: 8838                                                                 
       password: "some-password"                                 
   ```

4. 执行 
  ```
  ansible-playbook  apnp-backend.yml  -l testvm2
  ansible-playbook  apnp-frontend.yml  -l testvm1
  ```

5. 用浏览器打开 国内服务器的30080 端口, 比如  http://192.168.1.14:30080/ , 页面里面会提供PAC文件地址. 