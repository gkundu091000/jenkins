# Jenkins Setup on Ubuntu 24

### 1. Install Java 11:
```
sudo apt update
sudo apt install openjdk-11-jdk -y
java -version
```

### 2. Download and Install Portable Apache Tomcat:
#### 2a. Downloading and Extracting Tomcat 9:
```
wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.106/bin/apache-tomcat-9.0.106.tar.gz
sudo mkdir /opt/tomcat
sudo tar -xzvf apache-tomcat-9.0.106.tar.gz -C /opt/tomcat --strip-components=1
```
#### 2b. Make the Tomcat scripts executable:
```
sudo -i
cd /opt/tomcat/bin
chmod +x *.sh
```
#### 2c. Create a Systemd Service for Tomcat
Press CTRL + "D" --> To return to normal user from root user.
```
sudo vi /etc/systemd/system/tomcat.service
```
```
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking

User=root
Group=root

Environment="JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"
Environment="CATALINA_PID=/opt/tomcat/temp/tomcat.pid"
ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### 3. Setup username and password for tomcat web administration and allow remote access:
#### 3a. Remote Access:
```
vi /opt/tomcat/webapps/manager/META-INF/context.xml
```
Remove localhost entry line and line above that, this removes the limit of accessible from localhost.
Make Entry of IP if needed to be access from single IP.
```
  <Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
```
#### 3b. Admin User Setup:
Open The config file for users and make proper entries inside </tomcat-users> tag.
```
vi /opt/tomcat/conf/tomcat-users.xml
```
```
  <role rolename="manager-gui"/>
  <role rolename="admin-gui"/>
  <user username="admin" password="Tomcat@2024" roles="manager-gui,admin-gui"/>
```

### 4. Start and Enable Tomcat as a Service
```
sudo systemctl daemon-reload
sudo systemctl start tomcat
sudo systemctl enable tomcat
```

### 5. Download Jenkins WAR File
```
sudo wget https://get.jenkins.io/war-stable/2.462.3/jenkins.war -P /opt/tomcat/webapps/
```

### 6. Open Tomcat in Browser and setup jenkins.
#### 6.a Tomcat URL: IP:8080/jenkins
Click On Manager App.
Give Username & Password.
Click on jenkins and take the password that is prompted in the web and then finish installationn of jenkins.







```
#Setup without tomcat

sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc   https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]"   https://pkg.jenkins.io/debian-stable binary/ | sudo tee   /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
sudo systemctl status jenkins
curcat /var/lib/jenkins/secrets/initialAdminPassword
```
