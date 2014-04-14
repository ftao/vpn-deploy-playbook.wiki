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

   ```bash
   git clone https://github.com/ftao/vpn-deploy-playbook.git
   ```

5. 安装

   ```bash
   cd vpn-deploy-playbook
   sudo ansible-playbook -i ansible_hosts.local pptp.yml
   ```

6. 添加用户 
   编辑文件 `/etc/ppp/chap-secrets`
   格式如下，修改 `user1`, `password1` 为你的用户名和密码. 

   ```
   # Secrets for authentication using CHAP
   # client        server  secret                  IP addresses
   user1 pptpd password1 *
   ```
