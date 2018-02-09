### Jenkins
* Jenkins is a continuous integration and build server
* It is used to manually, periodically, or automatically build software development projects
* It is an open source Continuous Integration tool written in Java (Required Java 8, 9 not supported)
* Jenkins is used by teams of all different sizes, for projects with various languages
* Original name: Hudson

### Ubuntu Installation

Seguir los siguientes pasos

    wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
    vi /etc/apt/sources.list
    sudo deb http://pkg.jenkins-ci.org/debian-stable binary/
    sudo apt-get update
    sudo apt-get install -y jenkins
    sudo service jenkins start

Luego de la instalación se puede ingresar al portal web de Jenkins usando el puerto 8080
http://server-name:8080

Al solicitar la clava debe ingresar la que aparece en este archivo

    sudo cat /var/lib/jenkins/secrets/initialAdminPassword

Se deben instalar los paquetes recomendados
