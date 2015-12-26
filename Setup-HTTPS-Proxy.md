Setup HTTPS Proxy with nghttpx + squid , using basic authentication .

## System Requirement
1. ubuntu 14.04 
2. be super user 

## Steps

1. add your server info in ansible_hosts 
  ```
  test.vpndeploy.com  ansible_ssh_user=root 

  [https-proxy]
  test.vpndeploy.com 
  ```

2. edit `host_vars/test.vpndeploy.com.yml` or  `group_vars/https-proxy.yml`

   ```
   nghttp2_enable_nghttpx: true
   nghttpx_listen_port: 9443
   nghttpx_backend_port: 3128
   nghttpx_private_key_file: '/path/to/test.vpndeploy.com.key'
   nghttpx_certificate_file: '/path/to/test.vpndeploy.com.cert'

   squid_require_auth: true                                                         
   squid_auth_method: 'basic'                                                      
   squid_users:                                                                     
     - name: demo                                                                   
       password: demopass                                                                                                                
   
   #squid_auth_method: 'radius'                                                                        
   squid_radius_server:                                                             
     host: some.radius.server                                                        
     secret: 'soem.radius.secret'
  ```

4. run the playbook 
  ```
  ansible-playbook  https-proxy.yml  -l test.vpndeploy.com
  ```

5. the https proxy is up & running on port 9443