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

After doing the above steps you must be able to conect to the remote host without entering the password.

#####First commands
Before you can beging the are some prior steps

-Add the line remote_user = ansible to the configuration file

    vi /etc/ansible/ansible.cfg

-Add the ip remote host (172.31.30.243) to the inventory file

    vi /etc/ansible/hosts
    .
    .
    [nodes]
    172.31.30.243
    .
    .

Now you can run the first commands and try connection to the remote hosts

    # ansible all -m ping
    172.31.30.243 | SUCCESS => {
    "changed": false,
    "ping": "pong"
    }

    # ansible all -a "/bin/echo hello"


#####EC2 Inventory

Install python-pip

    sudo yum -y install python-pip
    pip --version
    pip 8.1.2 from /usr/lib/python2.7/site-packages (python 2.7)
    sudo pip install --upgrade pip
    pip --version
    pip 9.0.1 from /usr/lib/python2.7/site-packages (python 2.7)
    sudo pip install boto3
    sudo pip install boto
    sudo pip install awscli
    
Configure AWSCLI with a valid AccessKeys

    aws configure
    
Copy the script [ec2.py](https://raw.githubusercontent.com/ansible/ansible/devel/contrib/inventory/ec2.py) into the Ansible Master and make it executable

    cd /etc/ansible
    sudo vi ec2.py
    sudo chmod u+x ec2.py
    
Download and create [ec2.ini](https://raw.githubusercontent.com/ansible/ansible/devel/contrib/inventory/ec2.ini)
    cd /etc/ansible
    sudo vi ec2.ini
    
Test script
    sudo ./ec2.py --list
    
#####Ansible for Windows

Install in the Master machine

    sudo pip install pywinrm
    sudo vi hosts
        [windows]
        172.31.17.3
    cd /etc/ansible
    mkdir group_vars
    touch ./group_vars/windows.yml
    
Add to this file

    ansible_user: administrator
    ansible_password: abcdeferff
    ansible_port: 5985
    ansible_connection: winrm
    ansible_winrm_scheme: http
    ansible_winrm_server_cert_validation: ignore

Remember to add the winrm default in the inbound security group and Turn off firewall Windows for only for testing.

    PS C:\> .\RemoteAnsible.ps1
    Self-signed SSL certificate generated; thumbprint: DF5B8FA2F12463C0384DA321B8661E46A7DD7E2E
    wxf                 : http://schemas.xmlsoap.org/ws/2004/09/transfer
    a                   : http://schemas.xmlsoap.org/ws/2004/08/addressing
    w                   : http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd
    lang                : en-US
    Address             : http://schemas.xmlsoap.org/ws/2004/08/addressing/role/anonymous
    ReferenceParameters : ReferenceParameters
    Ok.
    PS C:\>
    
    winrm get winrm/config

