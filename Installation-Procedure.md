### Installation Procedures

1. Download and install Eclipse latest version.
2. Download and install Apache Tomcat latest version.
3. Clone this project into your local workspace.
4. Package this web application into a web archive(.war) file.
5. Download and install MySql latest free version or any other open source Database of your choice. Please make sure you change the properties in Hibernate.properties file accordingly and put in the right Driver for the same Database you are using.
6. Create a schema using the following script.  
	`CREATE SCHEMA ecommenhancer ;`
7. Create a table using the following script.  
	`CREATE TABLE ecommenhancer.wordlist `  
        `(sequence INT NOT NULL AUTO_INCREMENT COMMENT '',  `  
	`words VARCHAR(255) NOT NULL COMMENT '',  `  
	`PRIMARY KEY (sequence)  COMMENT '', `  
	`UNIQUE INDEX sequence_UNIQUE (sequence ASC)  COMMENT '');  `
8. Insert few records in the table according to your choice. For inserting records from a Text(.txt) or CSV(.csv) file, you can use Insertlist.java by adding a main method and changing the location of you file in ReadFile.java.
9. You can Run the application as : Right Click on the project --> Run As --> Run on server. Then continue with the Tomcat server installed.
10. You can also put the SearchEnhancer.war application in following path of your Tomcat installed directory.  
	Path :<Tomcat Installed Directory>\webapps\
11. Make sure you configure your Tomcat heap size according to the size and amount of data. Set setenv.bat for Windows or setenv.sh for Linux. 
12. Execute Catalina.bat/.sh 
13. Hit the URL : **http://localhost:8080/SearchEnhancer/** . This is just for demo purpose. You can modify the jquery according to your needs.  
ENJOY!!!


### Compatibility

1. This web application was developed on Java 8.x and Apache Tomcat 8.x as web server.
2. MySql Database was used for product/item list. 
3. The Tomcat heap memory has to be configured according to the size of data. A simple Google search will give you the guidelines.
4. This application has been stress tested to a maximum of 4 million strings with 16 to 40 characters each. This was done with proper Tomcat configurations.
5. Since this application is developed on Linguistic and Natural Language Processing model, there were a few assumptions made.
6. The better the training set, the better will be the Suggestion List.
