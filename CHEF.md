### Infrastructure Automation

#####Install CHEF SDK on my laptop

For RedHat linux

    rpm -Uvh https://packages.chef.io/files/stable/chefdk/2.4.17/el/7/chefdk-2.4.17-1.el7.x86_64.rpm
    
This package install GIT in the /opt/chefdk/gitbin


#####Deploy an EC2 Instances

-Lauch an EC2 Instance with Redhat

-Connect via SSH and run the following command to install Chef

    ssh -i Chef.pem ec2-user@54.200.86.70
    curl https://omnitruck.chef.io/install.sh | sudo bash -s -- -P chefdk -c stable -v 2.0.28

-Install VIM editor

    sudo yum install vim -y

#####Test recipe in the EC2 Instance

-Create chef directory

    mkdir chef

-Create recipe

    file '/tmp/motd' do
        content 'hello world'
    end

-Run the recipe in a local form

    mchef-client --local-mode hello.rb
    .
    .
    Running handlers:
    Running handlers complete
    Chef Client finished, 1/1 resources updated in 01 seconds

-Verify that file was created

    cat /tmp/motd
    
-Recipe to delete a file

    file '/tmp/motd' do
        action :delete
    end

-Install, Start and Enable a package

    vim webserver.rb
    package 'httpd'
    service 'httpd' do
        action [:enable, :start]
    end
    
-Add a homepage

    package 'httpd'

    service 'httpd' do
        action [:enable, :start]
    end

    file '/var/www/html/index.html' do
        content '<html>
        <body>
          <h1>hello world</h1>
        </body>
        </html>'
    end
    
-Manage Cookbooks

    mkdir cookbooks
    chef generate cookbook cookbooks/learn_chef_httpd
    chef generate template cookbooks/learn_chef_httpd index.html
    tree cookbooks
    vim index.html.erb
    vim default.rb
    sudo chef-client --local-mode --runlist 'recipe[learn_chef_httpd]'