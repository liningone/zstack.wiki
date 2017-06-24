Welcome to the zstack wiki!
### 2. Full-manual Install 

For curious users who want to install ZStack without help from any script/tool, as ZStack is a standard Java WAR file, you can follow below instructions.

<div class="bs-callout bs-callout-info">
  <h4>All below instructions use a single machine</h4>
  For the sake of demonstration, the instructions will install all software on a single machine.
</div>

#### Download ZStack ISO

ZStack user should download the ZStack customized ISO {{site.zstack_iso_name}}.<br>
 
<ul>
  <li><b>ZStack ISO:</b>{{site.zstack_iso}}</li>
  <li><b>The md5sum of ZStack ISO</b>:{{site.zstack_iso_md5}}</li>
</ul>

<div class="bs-callout bs-callout-info">
<h4>Burn ISO to USB:</h4>

In the hard drive list select the USB to burn.
</div>

##### 2.1. Install MySQL:

    sudo yum install mariadb mariadb-server
   
##### 2.2 Install RabbitMQ:

    sudo yum install rabbitmq-server

##### 2.3. Install Ansible:

    sudo easy_install pip
    pip install --upgrade pip
    yum install openssl-devel.x86_64
    sudo pip install ansible==1.9.6
    
> ***Note:** We specify Ansible version to 1.9.6 because it's the version we have tested. Later versions should work too.*

#### 2.4 Install Java:

ZStack requires JRE7 or later version.

    sudo yum install java-1.8.0-openjdk
    
#### 2.5. Install Tomcat:

As a standard Java WAR file, ZStack can be deployed in any Java web container; however, we recommend Tomcat because of its well-established
reputation. We recommend not to use the default Tomcat version shipped by Linux distributions, because they are usually old and contain modifications
that may cause troubles. You can download and install Tomcat from the official site by:

    wget http://archive.apache.org/dist/tomcat/tomcat-7/v7.0.35/bin/apache-tomcat-7.0.35.tar.gz
    tar xzf apache-tomcat-7.0.35.tar.gz
    
<div class="bs-callout bs-callout-info">
  <h4>We have tested Tomcat 7.0.35</h4>
  We specify Tomcat version to 7.0.35 only because it's the version we have tested. Any later Tomcat version should work fine as
  wel