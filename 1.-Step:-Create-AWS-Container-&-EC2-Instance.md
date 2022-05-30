# INITIAL STEPS

**1. Complete Docker step:** [Docker Tutorial](https://github.com/koglak/SWE573/commits/main)

**2. Create AWS account:** [AWS Account](https://portal.aws.amazon.com/billing/signup?nc2=h_ct&src=header_signup&redirect_url=https%3A%2F%2Faws.amazon.com%2Fregistration-confirmation)

**3. Download AWS CLI and test if you downloaded with cmd:** [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

      aws --version

# CREATE ECR CONTAINER

**4. Go AWS Management Console and Select Elastic Container Registry (ECR)**

![image](https://user-images.githubusercontent.com/24697147/168661211-3198784a-924b-4872-bb76-66a2e9f10033.png)

**5. Create Repository**

![image](https://user-images.githubusercontent.com/24697147/168661729-1ab7544a-07dc-4147-b3bd-318f45781558.png)

**6. Container is ready.**

![image](https://user-images.githubusercontent.com/24697147/168662004-b7aff48b-3fd1-46ad-80a6-6103b8ddc4a9.png)

**7. Select New Repository and click the "View push Commands"**

![image](https://user-images.githubusercontent.com/24697147/168662170-fc80b125-ee53-419d-a207-e072e37125b2.png)

**8. Push your local image to AWS Container**

You don't need to push your postgresql image. AWS has ready-to-use one. Just push your website image. Ignore 2nd step at "View push commands" instruction. You already have an docker container. You should follow:

     aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin <repository_url>

     docker tag <your local docker image> <repository_url/repository_name>

     docker push <repository_url/repository_name>

**9. Click your repository name, you should see the pushed image.**

You can redo 8th step when you revised your local image.

![image](https://user-images.githubusercontent.com/24697147/168663223-82ad85b3-f12a-406d-8de4-9b7d32cd235c.png)


# CREATE YOUR INSTANCE

**10. Go AWS Management Console and Select EC2**

**11. Click "Launch Instance" and name it**

![image](https://user-images.githubusercontent.com/24697147/168663753-344c8073-dc4e-4b18-8d09-fdb9819f6013.png)

**12. "Create New Key Pair"**

![image](https://user-images.githubusercontent.com/24697147/168664042-5bf59621-c9fb-40f3-987c-23e125f5b0a7.png)

**13. Name the keypair and download .pem file"

![image](https://user-images.githubusercontent.com/24697147/168664207-bd16558c-13af-4a20-8203-45484fa177cf.png)

**14. Select all of them.**

![image](https://user-images.githubusercontent.com/24697147/168664272-791b2294-b11c-4562-b722-3eaea1f0b1c3.png)

**15. Click "advanced details" and create new IAM user.

![image](https://user-images.githubusercontent.com/24697147/168664457-9b895939-5a59-408e-b24a-c700554cf396.png)

**16. Go to IAM User new Tab, click users and add user.**

![image](https://user-images.githubusercontent.com/24697147/168664826-10d0b67d-b0a8-4ef1-b8d6-0d463daefe91.png)

**17. Name new user such as SSMRole**

![image](https://user-images.githubusercontent.com/24697147/168665079-7f0a294d-8263-42ec-8de6-ee8e3e05c995.png)

**18. Set the user permission as below and create it.**

![image](https://user-images.githubusercontent.com/24697147/168665215-33d4c5ad-a510-4d4e-a8f8-3b299a9689f5.png)

**19. Turn back to previous instance creation page and select new created IAM user**

**20. Finally "Launch Instance."**

