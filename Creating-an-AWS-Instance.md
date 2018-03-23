**Note:** This is a summarization of the information in https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-1-d67367ac5171. As we iteration on our deployment process, this will become less true.

*We will update this document as we iterate on our deployment process to reflect that chosen process.*

We will use an AWS EC2 instance to host our application. This page details the process of creating such an instance via AWS.

### Instance Creation Steps:
1. Login to AWS account. We are using Alex's account for now.
2. Go to EC2 and click "Launch Instance"
3. Choose the Ubuntu (16.04LTS) image by pressing its "Select" button.
4. Choose "t2.micro" free tier, then press "Next: Configure Instance Details"
5. Choose default instance config options by pressing "Next: Add Storage"
6. Choose default storage amount by pressing "Next: Add Tags"
7. Choose not to add any tags by pressing "Next: Configure Security Group"
8. Choose "wiki-network-group" from the existing security groups.
    * For details on our security group see [Security Group Configuration](https://github.com/alexlk42/WikiNetwork/wiki/Security-Group-Configuration)
9. Press "Review and Launch" to get the system launched.

### Installing Node and Setting Up Environment
1. It's a good idea to use NVM to manage the Node installation on our an instance.
    * To install NVM, [SSH](https://github.com/alexlk42/WikiNetwork/wiki/How-to-SSH-into-AWS) into the instance and use: ```curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.1/install.sh | bash```
2. Install Node by using: ```nvm install 9.8.0```
    * If ```nvm``` command is not found then try doing ```source .bashrc```
3. Populate the instance with out code by simply cloning our repo. Make sure you are in the home directory when you clone! ```git clone https://github.com/alexlk42/WikiNetwork.git```
4. Lastly, you should ```cd WikiNetwork``` then run ```npm install``` to fully setup the environment.

### Starting the Node server (information from https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-2-5fbdea95f8a1)
1. Install PM2: ```npm i -g pm2```
2. Start the server: ```pm2 start ~/WikiNetwork/index.js```