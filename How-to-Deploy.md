### To deploy the application: 
1. [SSH](https://github.com/alexlk42/WikiNetwork/wiki/How-to-SSH-into-AWS) into the instance 
2. then ```cd WikiNetwork``` into the applications's directory.
3. Next, make sure it's on the master branch then```git pull```. 
4. Lastly, restart the server: ```pm2 restart index```