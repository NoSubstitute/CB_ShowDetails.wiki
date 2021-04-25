# Welcome to the CB_ShowDetails wiki!

Web app where any domain user can pull for example OU, Status, LastSync and a list of Recent Users of Chrome devices, without admin access.

Create a new project in https://script.google.com (name it CB_ShowDetails) and add the all files listed here as files in your project. The .html files are of course created with "File/New/HTML file" in the menu. The .gs files are created with "File/New/Script file".

Then you save all your code and go to Publish, Deploy as web app.

Choose to run the app as "Me" (meaning your own user, or the user that owns the script, and has the necessary admin roles). This means that the actual user doesn't have to accept any access to use the web app, as you will do it and act on their behalf. If you want, you can instead choose "User accessing the web app", but then the user needs to have the necessary admin role to read the data from the API. Just make sure to limit the web app to domain users in the setting "Who has access to the app".

When you have selected your options, click _Deploy / New deployment_. You are then given the exec URL of your web app, which you can distribute to users who should have access to the app.

If you ever need to change the code, don't forget to publish a new version under _Deploy / Manage deployments_ (don't use _Deploy/new deployment_), so your new code is made available to your users. While experimenting, you yourself can always use _Deploy / Test deployments_", which is a dev version of your code, which doesn't require publishing to run.