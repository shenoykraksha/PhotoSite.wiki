**Section 1:**

Description: In this project, I have deployed my rails application called PhotoSite, into a docker and the docker is deployed into AWS EC2. The project is then accessible from the EC2 instance. 

Youtube URL: https://youtu.be/7kkegMqaPLU

Group Work with Docker: Installing docker container in our group was extremely challenging since they have completely different versions for Windows and Mac. Docker desktop is only compatible with Mac and Windows Pro or Enterprise. My groupmates all had Macs, and I had to install Dokcer Toolbox due to having Windows Home. It was very complex, and hence I used docker container within ec2. 

**Section 2:**
Screenshots of all users from ec2. 
![Screenshot (51)](https://user-images.githubusercontent.com/60946075/75934555-adc50480-5e31-11ea-961a-b02436e270b2.png)
![Screenshot (52)](https://user-images.githubusercontent.com/60946075/75934557-b0bff500-5e31-11ea-9e5e-ed6e31cb7e98.png)
![Screenshot (53)](https://user-images.githubusercontent.com/60946075/75934562-b3bae580-5e31-11ea-868b-3741e04fbe1a.png)
![Screenshot (54)](https://user-images.githubusercontent.com/60946075/75934566-b61d3f80-5e31-11ea-9e35-878309514c74.png)
![Screenshot (55)](https://user-images.githubusercontent.com/60946075/75934572-b7e70300-5e31-11ea-906b-108c473f2fb8.png)
![Screenshot (56)](https://user-images.githubusercontent.com/60946075/75934573-b9183000-5e31-11ea-9a11-fcd5b839b873.png)
![Screenshot (57)](https://user-images.githubusercontent.com/60946075/75934574-b9b0c680-5e31-11ea-9828-2453296a9a83.png)


**Section 3:**

I have implemented all the necessary parts of the projects. 

**Section 4:**

https://youtu.be/7kkegMqaPLU

**Section 5:**

1)What happens when an instance stops running? 
When an instance is stopped we can treat it like a root volume, and it can be modified, like updating software. When an instance is stopped, AWS shuts it down. They will not charge for a stopped instance, but when an instance that is stopped is started again, they charge you for a whole minute. For instance, if you only start a stopped instance for thirty seconds, you will still be charged for a minute. But, if you use it for three minutes, you will only be charged for three minutes. To freeze the instance, create an image of the instance you want to freeze. AWS will create a snapshot of it and also an AMI. We can then stop this instance and detach the existing volume with the instance. Create a new instance from the actions tab. Then delete the old volume which was attached to the old instance and attach the new volume to the instance. THen start the instance again as normal. This will be running on the stored data. The cost will vary depending on the type of storage used and the amount of time it is used for. 

2)What happens when you reboot an instance and what can you do?
If we stop and start an instance on EC2, the IP address will change, to prevent this we need to use Elastic IPs. The elastic IP has to be associated with the instance. The cost can vary depending on the time used, generally $0.005 per additional IP associated with a running instance per hour on a pro rata basis. 
