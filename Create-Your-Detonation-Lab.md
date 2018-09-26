## Create Your Detonation Lab

1. Create a new CloudFormation stack 
  * Upload our **awsDetonationLab.template** file during the Stack Setup on the [CloudFormation console](https://console.aws.amazon.com/cloudformation)
  
  * **NOTE:** If the upload fails for some reason, copy/paste the contents into a text editor like SublimeText, Save As **awsDetonationLab.template** and try again.

  * When you run **awsDetonationLab.template** you need to populate the values for the following parameters: 
      * Stack Name to identify your new stack.
      * Availability Zone where you want to run the stack.
      * Key Pair that you can use to launch the EC2 instances. Then you can use the corresponding private key to SSH into the EC2 instances.
  
  * This step takes around **10 minutes** to complete.
  
  * It creates your environment and copies **guardduty_tester.sh** onto your redTeam EC2 instance.
  
  * For detailed directions about creating a stack, see the [Create Stack guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-create-stack.html).

![DetonationLab Created](https://github.com/sonofagl1tch/AWSDetonationLab/blob/master/images/detonationLab-created.png "detonationLab-created")

5. After the build has completed, click the checkbox next to your running CloudFormation stack created in the step above. In the displayed set of tabs,
  * Select the **Output** tab.
  * Note the IP addresses assigned to the **bastion host** and the **redTeam EC2 instance**. 
  * You need both of these IP addresses in order to ssh into the redTeam EC2 instance.

6. Create an ssh config file to accessing servers. **The config file isn't created automatically, you may not have one, so make one.** Create the following entry in your ~/.ssh/config file to login to your instance through the bastion host:</br>

```
Host bastion
    HostName <EXTERNAL IP FOR BASTION HOST>
    User ec2-user
    IdentityFile ~/.ssh/<SSH KEY>
Host redTeam
    ForwardAgent yes
    HostName 172.16.0.20
    User ec2-user
    IdentityFile ~/.ssh/<SSH KEY>
    ProxyCommand ssh bastion nc %h %p
    ServerAliveInterval 240
Host wazuh
    ForwardAgent yes
    HostName 172.16.0.21
    User ec2-user
    IdentityFile ~/.ssh/<SSH KEY>
    ProxyCommand ssh bastion nc %h %p
    ServerAliveInterval 240
Host linuxClient
    ForwardAgent yes
    HostName 172.16.0.22
    User ec2-user
    IdentityFile ~/.ssh/<SSH KEY>
    ProxyCommand ssh bastion nc %h %p
    ServerAliveInterval 240
Host windows
    ForwardAgent yes
    HostName 172.16.0.23
    User Administrator
    IdentityFile ~/.ssh/<SSH KEY>
    ProxyCommand ssh bastion nc %h %p
    ServerAliveInterval 240
```

For more details on configuring and connecting through bastion hosts you can check out [this article](https://aws.amazon.com/blogs/security/securely-connect-to-linux-instances-running-in-a-private-amazon-vpc/).
