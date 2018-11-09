This page will help you configure Malaby for the first time.

After installation, type `which malaby` in the terminal to see where it was installed.

Usually it is something like this:

`/usr/local/bin/malaby`
`/Users/username/.nvm/versions/node/v8.11.3/bin/malaby`


## If you're using WebStorm:
Configure Malaby, and add your test file under "JavaScript file".

![Webstorm configuration](http://ofers-storage.surge.sh/malaby/webstorm-config.png)

adding --watch is optional and fun


You can also configure an "external tool" under settings panel, and bind a key shortcut to debug the file in your current tab

![webstorm external tool](http://ofers-storage.surge.sh/malaby/external-tool.png)



## If you're using VSCode:
Add Malaby configuration to your launch.json file (don't forget autoAttachChildProcesses: true)
and now you can just F5 on every test file in the project to run/debug it

![vscode configuration](http://ofers-storage.surge.sh/malaby/vscode-config.png)