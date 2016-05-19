Installation Procedures

1. Download and install Eclipse latest version.
2. Download and install Apache Tomcat latest version.
3. Clone this project into your local workspace.
4. Package this web application into a web archive(.war) file.
5. Download and install MySql latest free version or any other open source Database of your choice. Please make sure you change the properties in Hibernate.properties file accordingly and put in the right Driver for the same Database you are using.
6. Create a schema using the following script.

7. Create a table using the following script.

8. Insert few records in the table according to your choice. For inserting records from a Text(.txt) or CSV(.csv) file, you can use Insertlist.java by adding a main method and changing the location of you file in ReadFile.java.
9. You can Run the application as : 

10. You can also put the application in following path of your Tomcat installed directory.
11. Make sure you configure your Tomcat heap size according to the size and amount of data. Set setenv.bat for Windows or setenv.sh for Linux. 
12. Execute Catalina.bat/.sh 
13. Hit the URL :   . This is just for demo purpose. You can modify the jquery according to your needs.
ENJOY!!!




Compatibility

1. This web application was built on Java 8.x and Apache Tomcat 8.x as web server.
2. MySql Database was used for item list. 