### ANSIBLE

#####Installation for RedHat7
Download the EPEL repository

    sudo rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

Update packe list
    
    sudo yum -y update
    
Install Ansible

    sudo yum -y install ansible
    Installed:
        ansible.noarch 0:2.4.2.0-1.el7
    Dependency Installed:
    libtomcrypt.x86_64 0:1.17-25.el7
    python-paramiko.noarch 0:2.1.1-0.2.el7
    .
    .
    .
    Complete!

Test installation

    ansible localhost -m ping
    
    ansible --version
        ansible 2.4.2.0
        config file = /etc/ansible/ansible.cfg

#####Configure SSH Kyes

In the Remote machines

    sudo su -
    groupadd ansible
    useradd -d /home/ansible -g ansible -s /bin/bash -c "Ansible User" ansible
    passwd ansible: remotepass
    vi /etc/ssh/sshd_config (PasswordAuthentication yes)
    vi /etc/sudoers (ansible)
    systemctl restart sshd

In the Master Ansible server

    ssh-keygen -t rsa
    ssh ansible@remotehost 'mkdir -p .ssh'
    ssh ansible@remotehost 'chmod 700 .ssh'
    ssh-copy-id ansible@remotehost
    ssh ansible@remotehost 'chmod 640 .ssh/authorized_keys'
  
After doing this you must be able to conect to the remote host without entering the password.


