This [guide](https://d0.awsstatic.com/Projects/P5505030/aws-project_Jenkins-build-server.pdf) from Amazon's documentation provides a good step by step explanation of how to do this, this wiki can serve to help those dealing with errors that I might have run into along the way (and also to remind myself).

To set up the EC2 instance properly, you must first have an AWS account, as well as an Identity and Access Management (IAM) username and password, plus a Virtual Private Cloud (VPC).  This [guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html) from Amazon's documentation has a detailed step-by-step on how to get this all set up.

Once you have your IAM creds and your VPC set up, you can begin to configure the EC2 instance to launch. Ensure that you follow the [guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html) closely when defining the rules in the Security Group used to access the resource. You want to have:

- Http -- source: Anywhere
- Https -- source: Anywhere  (EC2 can handle all of these securely)
- SSH -- **your IP**  <--- make sure you do not allow SSH access for all IPs, this would allow anyone to easily SSH into your EC2 instance and mess around
- Custom TCP -- source: your Public IP, port:8080. This will allow us to access Jenkins.

Follow the [guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html) to launch the EC2 instance on an Amazon Machine Image (AMI) with HVM visualization and the t2.micro option.  These are Free-Tier options.

Up to this point things ran very smoothly for me, but it's once you actually connect to the EC2 instance that the documentation starts to fail.  Connect via SSH or Windows Putty to access the EC2 server.  You can easily find the command required to connect via SSH if you just select your Instance in the EC2 console, then hit "Connect" above the list.  This will show a window where you can copy the command, and it will work **so long as you are in the directory of your keypair**.  
NOTE: ensure your keypair.pem file is protected with the `chmod 400 <key.pem>` command.  

Okay, so we're connected to the EC2 server instance.  That's great.  But when trying to run:

`sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkinsci.org/redhat/jenkins.repo`

yum cannot find the repo where the latest stable version of jenkins is held.  After some searching, I found that this new location works:

`sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat/jenkins.repo`

Then you can continue to run that next command:
`sudo rpm --import https://pkg.jenkins.io/redhat/jenkins.io.key`

The documentation also does not clue you into the fact that Jenkins requires Java 8 and some build system (Maven) in order to work, and that these are not ready to go out-of-the-box for the EC2 server.  This [article](http://bhargavamin.com/how-to-do/install-jenkins-on-amazon-linux-aws/) from Bhargav Amin fills in some of these gaps, and will show you the commands to run in order to get the latest version of Java and Maven so that Jenkins can do its thing. 

NOTE: ensure that when you run the command `sudo alternatives --config java` to update the Java configuration, you want to select the **most recent version**.  

Follow through with the remainder of the original [guide](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html) once you have Java and Maven good to go. The final trick comes with setting up the EC2 plugin inside of Jenkins.  Make sure you go to your IAM console and grab AWS credentials to enter using the Jenkins credential wizard.  Also, until the connection to this account is established, the plugin acts pretty wonky.  Stick with it, fill out all fields, and test the connection.  