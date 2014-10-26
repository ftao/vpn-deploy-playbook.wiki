
# System Requirement
1. ubuntu 14.04 
2. be super user 

# Steps

1. add your server info in ansible_hosts 
  ```
  testvm ansible_ssh_host=192.168.1.14 ansible_ssh_user=root 

  [spdy-proxy]
  testvm 
  ```

2. 在 `hosts_vars/testvm.yml` 配置如下变量

   ```
   spdy_proxy_hostname: "spdy.exmpale.com"
   spdy_proxy_listen_port: 8443
   spdy_proxy_cert: /path/to/spdy.exmpale.com.crt
   spdy_proxy_private_key: /path/to/spdy.exmpale.com.key

   #uncomment these if you want use a raidus server
   #spdy_proxy_auth_method: "radius"
   #spdy_proxy_radius_server: "127.0.0.1"  #change this to your radius server 
   #spdy_proxy_radius_secret: "some-radius-password"  #chang this to your radius secret 

   #uncomment these if you want use a simple user/password 
   #spdy_proxy_auth_method: "basic"
   #spdy_proxy_username: "spdy"
   #spdy_proxy_password: "somepassword"
  ```

3. run the playbook 
  ```
  ansible-playbook  spdy-proxy.yml  -l testvm
  ```

4. the spdy proxy is up & running on port 8443