### Vagrant

Actualizar paquetes

    sudo apt-get update

Instalar VirualBox

    sudo apt-get -y install virtualbox
    vboxmanage --version
    virtualbox --help | head -n 1
    
Instalar Vagrant

    sudo apt-get -y install vagrant
    vagrant -v
    
Descargar Box

    vagrant box add precise32 http://files.vagrantup.com/precise32.box 
    vagrant box add ubuntu/trusty64 https://vagrantcloud.com/ubuntu/boxes/trusty64
   
Validar descarga de Boxes

    updatedb
    locate vagrant.d
    ls -ltrha /root/.vagrant.d/boxes
 
Iniciar Box

    mkdir vagrant-ubuntu
    cd vagrant-ubuntu
    vagrant init
    cat Vagrantfile  | grep -v "#"

Editamos la línea config.vm.box = "base" por config.vm.box = "ubuntu/trusty64" de ese archivo

Ver estado
   
    vagrant status

Subir VM

    vagrant up
    vagrant ssh

