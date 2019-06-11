Welcome to the weather-app wiki!

This Weather application pulls data from three different APIs mentioned below:
1. Apiux Weather Service (https://www.apixu.com/)
2. Dark Sky API (https://darksky.net/dev)
3. Open Weather Map API (https://openweathermap.org/)

***
## General Concepts:

1. First, a user will type the location he needs to filter in the field provided when the app loads. As he types, a typeahead is then displayed for the matching locations to the user's entry which is pulled from an API that has a list of locations of the world.
2. Once the user selects a location from the typeahead list, an AJAX call is made to the server to fetch the weather API data. The logic on the server works as follows:
	* Firstly, we check if the location was already requested by someone and is added in the database
	* if the location exists we check if there is a weather log entry for today's date in the database - This helps us reduce the API calls. Note: For now it only checks if the log is for today or not, but it is totally possible to set the logic in a way that it checks if the weather log was added in the last hour to help us present the most accurate weather data.
	* if the location does not exist, we then add the location to our database and then request the weather data from three of our API sources. Then this data is added as a separate row in the database
	* Finally, we create a JSON representation of these data to return to the client. This data looks like:
	`{`
		`"apiux-data": {`
						`"temperature": "",`
						`"wind-speed": "",`
						`"condition": "",`
						`"last-updated: "",`
						`"icon": ""`
					`},`
		`"dark-sky-data": {`
						`"temperature": "",`
						`"wind-speed": "",`
						`"condition": "",`
						`"last-updated: "",`
						`"icon": ""`
					`},`
		`"open-weather-data": {`
						`"temperature": "",`
						`"wind-speed": "",`
						`"condition": "",`
						`"last-updated: "",`
						`"icon": ""`
					`}`
					
	`}`
	* This response is then dynamically populated by JavaScript and displayed to the user


***
## Technologies used:
1. Java (Servlet, Hibernate, JPA, JSON)
2. Tomcat Server
3. JavaScript
4. Bootstrap 4
5. CSS
6. AWS - EC2 instance and RDS instance
7. PostgreSQL
8. Maven

***
## Database:
1. The database contains two tables. One to store the location coordinates and other to store the weatherLog. You can view the table representation as Java Class entity on GitHub (src/main/java/com/weather/model/)

***

## Java Package and class description:
1. src/main/java/com/weather/model/ - contains the table representation as Java class
2. src/main/java/com/weather/modelController/ - contains java classes than control database transactions on the model class mentioned above
3. src/main/java/com/weather/constants/ - stores any constant classes as required
4. src/main/java/com/weather/Services/ - contains classes for google geo code service and the three weather api service
5. src/main/java/com/weather/servlet/ - contains servlet that acts an entry point for any request
6. src/main/java/com/weather/utilities/ - contains utilities classes that helps the application (such as database and weather service initialization)

***
## Building and Deploying application:
**The application is already deployed on AWS to save time for the below deployment process:  http://ec2-35-182-240-239.ca-central-1.compute.amazonaws.com:8080/weather-app/**


### Pre-requisite:
1. Maven installed and added to environment variables
2. Tomcat 9 installed 
3. Java 8
4. PostgreSQL and pgAdmin (Read Step 1 if you don't want to install this)
5. Git installed

### Steps:
1. clone the repository. change to the directory just cloned. change the git branch using "git checkout rewind-local-demo". Now if you don't want to create the database, you can connect to the AWS database - checkout to a different branch using "git checkout rewind-demo-aws" and then skip step 2.
2. Create Database
	* open pgAdmin and create a database with the following information
		* server: localhost
		* port: 5432
		* username: postgres
		* password: password
		* database name: weatherappdb
	* if anything is different from the above credentials then you will need to configure that in an xml file at src\main\resources\META-INF\persistence.xml
		* change the server name on the property named "javax.persistence.jdbc.url" - change the value of the text "localhost" to "your server name"
		* change the database name on the property named "javax.persistence.jdbc.url" - change the value of the text "weatherappdb" to "your database name"
		* change the user name on the property named "javax.persistence.jdbc.user" - change the value to "your database name"
		* change the password on the property named "javax.persistence.jdbc.password" - change the value to "your postgres server password"
3. Build the application WAR
	* change the directory to the cloned folder
	* Run "mvn clean package"
	* WAR file is produced in "target/" folder
4. Deploy the war
	* Copy the war file to <tomcat_installation_directory>/webapps/
	* restart tomcat
	* view the application at localhost:8080/weather-app
