# MongoDB

# API
1. Publish the project (TestResultRepoAPI) with the release-configuration
2. Copy the contents of the TestResultRepoApi/bin/Realease/Publish folderto the machine that will host the API
3. In the web.config enter the correct values in the appSettings appSettings (Values are taken from the installation of MongoDB)
4. Create an IIS website where the physical path is the folder from step 2 (detailed information below)

# Console Application
1. Build the project (TestResultRepoConsole) with the Release-configuration
2. Save the contents of the bin/Release folder in a folder on the machine where you want to run the application
3. In the app.config file, change the connectionString value to the endpoint of the API 

# Website
1. Publish the project (TestResultRepoWebSite) with the release-configuration
2. Copy the contents of the TestResultRepoWebSite/bin/Realease/Publish folderto the machine that will host the API
3. In the web.config, enter the correct for the APIBaseUrl appSetting (The Url of the API)
4. Create an IIS website where the physical path is the folder from step 2 (detailed information below)



# Setting up a website in IIS