# Prepare Control Machine 

## For Ubuntu  

### install ansible 
```
sudo apt-get install python-pip
sudo pip install -U ansible
```
### prepare inventory file   
```
cp ansible_hosts.example ansible_hosts
``` 
Then open `ansible_hosts` with your favorite editor , add your server to the file . 
Please read the document at  [http://docs.ansible.com/intro_inventory.html](http://docs.ansible.com/intro_inventory.html)  for syntax for the inventory file. 


