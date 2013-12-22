这篇文章介绍了如何使用 vpn-deploy-playbook 在服务器上安装 PPTP 服务器。

# 系统要求
1. ubuntu 12.04 或者更高版本
2. 拥有root权限

# 步骤
1. 登录到服务器
2. 安装 ansible 
   ```bash
   sudo apt-get install python-pip
   sudo pip install ansible
   ```
3. 下载最新的 vpn-deploy-playbook. 
   ```
   git clone https://github.com/ftao/vpn-deploy-playbook.git
   cd vpn-deploy-playbook
   ```

4. （可选) 配置服务器使用的IP地址段
    
5.  安装
    ```sudo ansible-playbook -i ansible_hosts.local pptp.yml```
