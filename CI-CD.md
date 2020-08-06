CI-CD Templates

### Azure CI-CD fir Java Jar application Deploying App to Web Apps from local Machine

Refere this for better understanding: https://github.com/in28minutes/deploy-spring-boot-to-azure/tree/master/01-hello-world-rest-api

     Step 1 : create a package in target location

     step 2: Make Sure the following plugins are in the Pom in order to deploy to Azure

      Step 3: Plugin Initial Configuration
        <plugin>
	     <groupId>com.microsoft.azure</groupId>
	     <artifactId>azure-webapp-maven-plugin</artifactId>
	     <version>1.7.0</version>
        </plugin>

      Step 4: Navigate to project location
      Step 5: cmd>mvn azure-webapp:config


      Step 6: plugin Final Configuration for Jar
			<plugin>
				<groupId>com.microsoft.azure</groupId>
				<artifactId>azure-webapp-maven-plugin</artifactId>
				<version>1.7.0</version>
				<configuration>
					<schemaVersion>V2</schemaVersion>
					<resourceGroup>todo-web-application-h2-rg</resourceGroup>
					<appName>todo-web-application-h2-in28minutes</appName>
					<pricingTier>B1</pricingTier>
					<region>westeurope</region>
					<runtime>
						<os>windows</os>
						<javaVersion>11</javaVersion>
						<webContainer>tomcat 9.0</webContainer>
					</runtime>
					<deployment>
						<resources>
							<resource>
								<directory>${project.basedir}/target</directory>
								<includes>
									<include>*.war</include>
								</includes>
							</resource>
						</resources>
					</deployment>
				</configuration>
			</plugin>

###            Step 7: plugin Final Configuration for WAR ( Run time got changed and port also not included)
                Refer tor better understanding https://github.com/in28minutes/deploy-spring-boot-to-azure/tree/master/02-todo-web-application-h2   

                        Plugin Final Configuration
			<plugin>
				<groupId>com.microsoft.azure</groupId>
				<artifactId>azure-webapp-maven-plugin</artifactId>
				<version>1.7.0</version>
				<configuration>
					<schemaVersion>V2</schemaVersion>
					<resourceGroup>todo-web-application-h2-rg</resourceGroup>
					<appName>todo-web-application-h2-in28minutes</appName>
					<pricingTier>B1</pricingTier>
					<region>westeurope</region>
					<runtime>
						<os>windows</os>
						<javaVersion>11</javaVersion>
						<webContainer>tomcat 9.0</webContainer>
					</runtime>
					<deployment>
						<resources>
							<resource>
								<directory>${project.basedir}/target</directory>
								<includes>
									<include>*.war</include>
								</includes>
							</resource>
						</resources>
					</deployment>
				</configuration>
			</plugin>


          Step 7: cmd> az --version
          step 8: cmd > az login
          step 9: cmd> mvn azure-webapp:deploy


### CI-CD For Java Web Apps Build and Deploy in the Same time:

      Step1: Create Maven build and deploy Task and Make no changes to the  task 

      https://user-images.githubusercontent.com/48413770/89537647-3ec45100-d7bf-11ea-8b64-e619519fc7b7.png




### CI-CD For React Application

        How to run React application on Local machine

        Step 1: Go to project location
        Step 2: npm install
        step 3: npm start
        it provides a port 4200
        Run application on Port on localhost 

        How to Deploy React to Azure application From Local Machine 
        Step 1: Go to project location for front end
        Step 2: npm run build  ( This is going to create package for Production)
        In a packaged format for example its usually under Build Folder
        https://user-images.githubusercontent.com/48413770/89540922-50a7f300-d7c3-11ea-83db-3fb115bd9606.png


         Local machine we can run the following command to add react application to Back end Application 
         https://user-images.githubusercontent.com/48413770/89541369-e6438280-d7c3-11ea-913a-ae73ce4f5965.png




Azure CI-CD for Docker container



Azure CI-CD for python Azure Function App