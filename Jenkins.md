### Jenkins
* Jenkins is a continuous integration and build server
* It is used to manually, periodically, or automatically build software development projects
* It is an open source Continuous Integration tool written in Java (Required Java 8, 9 not supported)
* Jenkins is used by teams of all different sizes, for projects with various languages
* Original name: Hudson
* Master and Slave Architecture
* Concepts
    * Job / Project: runnable tasks that are controlled / monitored by Jenkins
    * Slave: computers that are set up to build projects for a master (run slave agent)
    * Node: Machines in the Jenkins grid (slaves/master)
    * Executor: separate stream of builds to be run on a node in parallel

### Ubuntu Installation

Seguir los siguientes pasos

    wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
    vi /etc/apt/sources.list
    deb http://pkg.jenkins-ci.org/debian-stable binary/
    sudo apt-get update
    sudo apt-get install -y jenkins
    sudo service jenkins start

Luego de la instalación se puede ingresar al portal web de Jenkins usando el puerto 8080
http://server-name:8080

### Configurar Jenkins
Al solicitar la clava debe ingresar la que aparece en este archivo

    sudo cat /var/lib/jenkins/secrets/initialAdminPassword

* Cambiar la clave de usuario "admin"
* Instalar Plugin LOCALE para activar idioma en ingles
    * Configuracion -> Default Language: en_EN (ignorar browser)
* Instalar Git
* Instakar JAVA
    * apt-get install default-jdk
* Instalar Maven
    * apt-get install maven
    * Configurar JAVA_HOME
    * Averiguar Java location: file /etc/alternatives/java /etc/alternatives/javac
    * edit /etc/environment with JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"
    * export JAVA_HOME
    * mvn -v

* Global Configuration
    * JDK (localSDK, JAVA_HOME)
    * GIT (localGit, git)
    * MAVEN (localMaven, MAVEN_HOME)
