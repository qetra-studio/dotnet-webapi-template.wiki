# Renaming solution
For solution renaming you might use our script to keep it simple and fast.

You need to open your **Terminal** in solution path. Next you need to execute command `npm install`.

After successful installing packages you should change directory by command `cd ./scripts` and finally execute `node rename-solution SolutionName` or `node rename-solution.js SolutionName` for macOs/linux. Done!

# Install our templates for Visual Studio 2022
You need to find path of your **User templates** stored. By default it is `%USERPROFILE%\Documents\Visual Studio 2022\Templates\ItemTemplates` but probably it stored in OneDrive folder so will be `%USERPROFILE%\OneDrive\Documents\Visual Studio 2022\Templates\ItemTemplates`. 

After you found your path you need to do `cd ./vs2022` and execute `node inject-templates "full path to your visual studio templates"`(NOTE: path should be in quotes. Then you should reload your Visual Studio and you will find our item templates.

# Snippets for Visual Studio Code 2022
By default you can use our snippets to create new files. List on snippets: 
* RCron
* RMappingProfile
* RMediatrRequest
* RMediatrRequestOfT
* RStartupAction

# Layers for Rider
To enable [Rider Layers](https://www.jetbrains.com/help/rider/Sharing_Configuration_Options.html) you need to find `Manage Layers` setting. In list of option you can choose whatever you want and click `Add layer` button. Then choose file with extension `DotSettings` that is in `rider/layers` folder.