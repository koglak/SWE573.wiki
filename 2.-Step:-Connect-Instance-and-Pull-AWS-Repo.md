
# PuTTY Key Generator for Windows

**1. Download Putty:** [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/)

**2. Open PuTTY Gen - find it from start, it is installed app.**

![image](https://user-images.githubusercontent.com/24697147/168672090-ac69ac6c-9475-45f2-86ca-863cb37d5a1a.png)

**3. Click Load and upload your .pem file.**

**4. Save private key with .ppk extension**

**5. Open PuTTY from start, it is installed app.**

**6. Go to SSH>Auth and upload .pkk file**

![image](https://user-images.githubusercontent.com/24697147/168672562-9e9c7fc3-5665-43c8-a904-a58dfb79d824.png)

**7. Go your instance on AWS ECR and copy the line**

![image](https://user-images.githubusercontent.com/24697147/168672783-f9a55127-8f8f-43aa-a03e-f0e42f9ec543.png)

**8. Go Putty and fill below with your copied line:**

![image](https://user-images.githubusercontent.com/24697147/168673116-9f3e6026-709b-4e61-a36e-09261620175c.png)

**9. You are connected your instance 🥳 **

![image](https://user-images.githubusercontent.com/24697147/168673797-6f9b766a-702d-4fda-b3c5-b6ddc29e11c2.png)


# Instance

**10. Follow below instructions:**

You should see docker info as below:

     sudo yum update -y
     sudo amazon-linux-extras install docker
     sudo service docker start
     sudo usermod -a -G docker ec2-user
     docker info

![image](https://user-images.githubusercontent.com/24697147/168674095-19f44fdf-1cf9-4596-9806-de7119c2d0ac.png)

**11. Pull your repository:**

    docker pull <repo_path>

![image](https://user-images.githubusercontent.com/24697147/168674685-e4091ae4-236c-4c0d-9e41-656855500f39.png)

Control if you pulled it:

    docker images

![image](https://user-images.githubusercontent.com/24697147/168674783-cdd286b3-785b-472e-a4e7-8c3faff57a00.png)

