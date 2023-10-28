Welcome to the qrmanager2 wiki!

# QRManager: How to install and use RxTx in Windows

1. Go to http://fizzed.com/oss/rxtx-for-java and download latest stable binary zip file.
2. Extract zip file. In this example named as mfz-rxtx-2.2-20081207-win-x64.zip.
3. cd to Windows directory.
4. Copy RXTXcomm.jar to  C:\Program Files\Zulu\zulu-8.\jre\lib\ext (In my PC)
5. Copy rxtxSerial.dll to  C:\Program Files\Zulu\zulu-8.\\jre\bin  (In my PC)
6. Following steps to setup RxTx in Eclipse:
  6.1. Project -> Properties -> Java Build Path -> Add External JARs -> Added RXTXComm.jar
  6.2. This should be enough just to run it under Eclipse, when deploying a runnable jar, just make sure the dlls are on the same folder as the jar (JVM assumes it for classpath)

# How To Install Git

1. Download https://git-scm.com/download/win
1. Execute the downloaded executable.

# How to setup a new Git repo and create project in Eclipse

1. Go to GitHub and create a new fresh repo<new_repo> using .gitignore for Java.
1. Using Git Bash clone that repo under C:/git
1. Open Eclipse and select workspace as C:/git/<new_repo>
1. Create a new Java project.
1. Under the project create a new package qrmanager.dev
1. Under src/qrmanager/dev create new classes.
1. In Git Bash do:
Git add .
Git commit -am “New project from scratch”
Git push

# How to install Maven

[Install Maven in Windows](https://phoenixnap.com/kb/install-maven-windows)

# How to convert a Eclipse Java project to Maven
1. Click on the project QRManager in Package Explorer.
1. Right click
1. Maven -> Convert to Maven Project

# How to run project in Eclipse as application

1. Run -> Run Configurations
1. Java Application -> QRManager
1. Run

# How To Run Maven project in Eclipse

1. Run -> Run Configurations
1. Under Maven Build add configuration “QRManager_Run”
1. Goals: exec:java
1. Click in Add and set env variable exec.mainClass as qrmanager.dev.QRManager
1. Apply
1. Run

# How to run JAR using java

1. cd c:/git/qrmanager2/QRManager
1. java -cp target/QRManager-0.0.1-SNAPSHOT-jar-with-dependencies.jar qrmanager.dev.QRManager

# How to run app using Maven from CLI

NOTE: If you do not pass config file path in command line, the program will assume path ../qrmanager_conf.json by default.

1. cd c:/git/qrmanager2/QRManager
1. mvn clean install
1. In Git Bash: 
mvn exec:java -Dexec.mainClass="qrmanager.dev.QRManager" -Dexec.args="<config_file_path>"
1. In Windows PowerShell:
mvn exec:java -'Dexec.mainClass="qrmanager.dev.QRManager"'  -'Dexec.args="<config_file_path>"'
	
### pom.xml

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>QRManager</groupId>
  <artifactId>QRManager</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <name>QR Manager</name>
  <description>QR Manager</description>

<repositories>
	<repository>
    	<id>maven</id>
    	<name>Maven Central</name>
    	<url>https://repo.maven.apache.org/maven2/</url>
    	<snapshots>
        	<enabled>false</enabled>
    	</snapshots>
	</repository>
</repositories>

<dependencies>
    <!-- https://mvnrepository.com/artifact/com.googlecode.json-simple/json-simple -->
	<dependency>
    	<groupId>com.googlecode.json-simple</groupId>
    	<artifactId>json-simple</artifactId>
    	<version>1.1.1</version>
	</dependency>
</dependencies>
     
  <build>  
    <sourceDirectory>src</sourceDirectory>
    <plugins>
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.1</version>
        <configuration>
          <source>1.8</source>
          <target>1.8</target>
        </configuration>
      </plugin>
      <plugin>
        <artifactId>maven-assembly-plugin</artifactId>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>single</goal>
            </goals>
          </execution>
        </executions>
        <configuration>
          <descriptorRefs>
            <descriptorRef>jar-with-dependencies</descriptorRef>
          </descriptorRefs>
        </configuration>
      </plugin>
    </plugins>
  </build>  
</project>


