Application is divided into 2 parts
* Java Application which provides back end and business logic
* Angular application that provides ui to use the application

### Prerequisites
* mysql-8
* jdk-8u251
* Angular 8 and below dependencies
  * [ng2-search-filter](https://www.npmjs.com/package/ng2-search-filter)
  * [ngx-cookie-service](https://www.npmjs.com/package/ngx-cookie-service)

### mysql
ip:port : localhost:3306

database: school

usesername: springboot

password: Password

### Java Application
To build application clone the repository, you should see **spring-boot** folder which contains the application logic, application itself is configured to generate **jar** file if you run the below command once the dependencies are downloaded

**mvnw clean package**

Once you the above command, jar file will be generated with application name configure in pom.xml

application can you run with below command.

**java -jar \<application-name\>.jar**

### Angular Application

**\*\*Seems the Application works with older angular only**

Please use the link to download and install before initializing to avoid issue
https://nodejs.org/download/release/v12.20.0/

Run the below commands to install all the dependencies from **angular** folder  

**npm install**  

Once the dependencies are downloaded, below command will generate production ready html files in **dist** folder    

**ng build --prod** or **npm build**
