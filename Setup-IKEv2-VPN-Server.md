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

2. 生成证书
   ```
   #generate ca key 
   ipsec pki --gen --outform pem > caKey.pem
   ipsec pki --self --in caKey.pem --dn "C=CH, O=strongSwan, CN=strongSwan CA" --ca --outform pem > caCert.pem
   ```
   
   ```
   #generate server key 
   ipsec pki --gen --outform pem > serverKey.pem
   ipsec pki --pub --in serverKey.pem | ipsec pki --issue --cacert caCert.pem --cakey caKey.pem --dn "C=CH,O=strongSwan, CN=$SERVER_IP_OR_DOMAIN" --san="$SERVER_IP_OR_DOMAIN" --flag serverAuth --flag ikeIntermediate --outform pem > serverCert.pem
   ```

   ```
   #generate client key 
   ipsec pki --gen --outform pem > clientKey.pem
   ipsec pki --pub --in clientKey.pem | ipsec pki --issue --cacert caCert.pem --cakey caKey.pem --dn "C=CH, O=strongSwan, CN=client" --outform pem > clientCert.pem
   ```
3. 在 `hosts_vars/testvm.yml` 配置如下变量

  ```
  ipsec_enable_ikev2: true
  ipsec_domain: "ipsec.example.com"
  ipsec_cert: ipsec.cert
  ipsec_key: ipsec.key

  ipsec_use_radius: false
  ```

3. 执行
  ```
  ansible-playbook  ipsec.yml  -l testvm
  ```


# 参考资料

http://blog.ltns.info/linux/pure_ipsec_multi-platform_vpn_client_debian_vps/