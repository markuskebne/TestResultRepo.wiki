# MongoDB
1. Install MongoDB following the instructions here: [MongoDB](https://docs.mongodb.com/guides/server/install/)
_Take note of the connection endpoint_
2. Install MongoDB Compass following the instructions here: [MongoDB Compass](https://docs.mongodb.com/compass/current/install/)
3. In Compass, create a new database named **TestResults** (or something else, just take note of the name for later)
4. In the **TestResults** database, create 3 collections named **test_runs**, **test_suites** and **test_cases** (or something else, just take note of the name for later)

# API
1. Publish the project (TestResultRepoAPI) with the release-configuration
2. Copy the contents of the **TestResultRepoApi/bin/Realease/Publish** folder to the machine that will host the API
3. In the web.config, enter the correct values in the appSettings (Values are taken from the installation of MongoDB) 
4. Create an IIS website where the physical path is the folder from step 2 (More info here: [How to set up your first IIS web site](https://support.microsoft.com/en-gb/help/323972/how-to-set-up-your-first-iis-web-site)

# Console Application
1. Build the project (TestResultRepoConsole) with the Release-configuration
2. Save the contents of the bin/Release folder in a folder on the machine where you want to run the application
3. In the app.config file, change the connectionString value to the endpoint of the API 

# Website
1. Publish the project (TestResultRepoWebSite) with the release-configuration
2. Copy the contents of the TestResultRepoWebSite/bin/Realease/Publish folderto the machine that will host the API
3. In the web.config, enter the correct for the APIBaseUrl appSetting (The Url of the API)
4. Create an IIS website where the physical path is the folder from step 2 (More info here: [How to set up your first IIS web site](https://support.microsoft.com/en-gb/help/323972/how-to-set-up-your-first-iis-web-site)

