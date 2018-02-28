### Infrastructure Automation

* Install CHEF SDK on my laptop

For RedHat linux 

    rpm -Uvh https://packages.chef.io/files/stable/chefdk/2.4.17/el/7/chefdk-2.4.17-1.el7.x86_64.rpm

* Run an EC2 Instance with Redhat
* Connect via SSH and run the following command

`ssh -i Chef.pem ec2-user@54.200.86.70`
`curl https://omnitruck.chef.io/install.sh | sudo bash -s -- -P chefdk -c stable -v 2.0.28`

* Install VIM in EC2

`sudo yum install vim -y`

* Test recipe in the local machine
Create chef directory

`mkdir chef`

Create recipe

`file '/tmp/motd' do
  content 'hello world'
end`

Run the recipe

`mchef-client --local-mode hello.rb`