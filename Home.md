# Welcome to the Heroku Release Tools for Visual Studio Team Services wiki!

This Visual Studio Team Services extension provides additional tasks which help to interact with Heroku apps. 
For a general introduction to Team Foundation Build see this [documentation](https://msdn.microsoft.com/Library/vs/alm/Build/overview).

This extension depends on some information that could be retrieved following the steps bellow:
1. Create an Heroku App or use an existent one;

2. Retrieve the API Key from an valid App Contributor User;

3. Configure a build definition that generates the final files that should be pushed to Heroku (we recommend you to put all your file structure under a "drop" named folder;

4. Configure a release definition with the Push to Heroku task in it.


## Creating a new Heroku App
If you don't know hot to create a new Heroku App follow the steps related at this [tutorial](https://github.com/BoostingMy/vsts-heroku-tasks/wiki/Creating-a-new-Heroku-App).