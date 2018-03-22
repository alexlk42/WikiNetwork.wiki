**Note:** this page details the general process of how we got our initial deployment to work. We should not update this page as we iterate on our deployment process. This will serve as a historical record.

Below are the contents of Kristopher's email regarding his steps for getting AWS to work:
> Here are the links that I followed to get my AWS instance(http://ec2-18-219-18-55.us-east-2.compute.amazonaws.com:3000/) created, and then up and running with node.js :

>I followed the instructions in this link to create the AWS free instance and then stopped at the SSH part(because I was using windows and I used an SSH client called Poderosa which I use for work, but you could download PuTTY and use that as well. I tried using the browser version of the SSH tool that they offer(MineHack?) but it wouldn't work with Chrome and then when I used IE it never really worked for me. ):
https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-1-d67367ac5171 

>I followed the next link to use my SSH program to connect to the instance and access it from the command line. I also had to point my SSH client at the .pem file that I had downloaded from the last step. :
https://docs.aws.amazon.com/quickstarts/latest/vmlaunch/step-2-connect-to-instance.html

>In the SSH client, I then followed this link to get the latest version of node.js installed(Looks like we could now create Amazon Machine Images to spin up new instances with this pre-configured if we need to?):
https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html

>I then jumped back to the section about 'Creating a Public HTTP Endpoint' in this link to create the index.js file and get it up and running on Port 3000(and make port 3000 available). I also followed the steps to let the server continue to run while I logged out of the SSH client(I set up an alert to notify me if I surpass the free tier allowance and if AWS will start billing me lol, hopefully the threshold is pretty large until we would get billed):
https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-1-d67367ac5171

>Hopefully this helps to explore AWS as an option and we can take this a little further to try and get a web page interact with the node js server.

I also started to follow the next part (https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-2-5fbdea95f8a1) of the AWS tutorial and linked port 80 to 3000 so our URL is more user friendly. Our prototype now lives at http://ec2-18-218-121-74.us-east-2.compute.amazonaws.com