
**1. Complete Docker step:** [Docker Tutorial](https://github.com/koglak/SWE573/commits/main)

**2. Create AWS account:** [AWS Account](https://portal.aws.amazon.com/billing/signup?nc2=h_ct&src=header_signup&redirect_url=https%3A%2F%2Faws.amazon.com%2Fregistration-confirmation)

**3. Download AWS CLI:** [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

![image](https://user-images.githubusercontent.com/24697147/166915277-a6d9fe6e-d4d7-454c-9f1e-1b8ee2234562.png)

**4. Check if aws cli is downloaded properly:** (don't forget to save your keys, you will use them at next step)

![image](https://user-images.githubusercontent.com/24697147/166915354-dd2589f4-940c-4f4c-90f1-048b1fcf0678.png)

## 5. Create IAM user: [IAM User](https://us-east-1.console.aws.amazon.com/iamv2/home#/users)

![image](https://user-images.githubusercontent.com/24697147/166915590-5b5b5fce-48d4-4ae1-ad01-b14f5fb989e4.png)

![image](https://user-images.githubusercontent.com/24697147/166915820-67e5da7b-3fbf-4d90-b979-ced296ffa5e8.png)

![image](https://user-images.githubusercontent.com/24697147/166915935-e6a83dce-391b-476c-9a85-5e02b28fbf81.png)

![image](https://user-images.githubusercontent.com/24697147/166916472-ebc123dc-bada-474f-9eb1-ce1c47a5216b.png)


**6. Configure CLI:**

      aws configure

![image](https://user-images.githubusercontent.com/24697147/166916384-c5bc25ca-0144-4fbe-9ca4-b94d06fad308.png)

**7. Open your VS Code project and writw below code to your terminal:**

      aws ecr get-login-password --region us-east-1  | docker login --username AWS --password-stdin **575017793408**.dkr.ecr.us-east-1.amazonaws.com 


Bold numbers come from your IAM user ID:

![image](https://user-images.githubusercontent.com/24697147/166917245-067a8ef5-19c0-48f6-93e1-317bcb83b88a.png)
 
You should see **Login Succeeded**

![image](https://user-images.githubusercontent.com/24697147/166917348-c43e140e-635e-4ca7-b3b3-4db609abf4dc.png)

**8. Create Repository:**

Go to Elastic Container Registery (ECR)

Click **Get Start**

Create your repository:

![image](https://user-images.githubusercontent.com/24697147/166921278-11965b39-deef-4870-8d15-5ad64bcb62f5.png)

**9. Push your Image:**


     docker tag project_web:latest 575017793408.dkr.ecr.us-east-1.amazonaws.com/swe573:latest

     docker push 575017793408.dkr.ecr.us-east-1.amazonaws.com/swe573:latest

![image](https://user-images.githubusercontent.com/24697147/166922857-2ed3ec67-77cd-4d29-adbd-5a567b589625.png)

Get your docker image name:

![image](https://user-images.githubusercontent.com/24697147/166923200-2bf01ac5-baee-46f6-834c-8bb4d5c278c6.png)

**10. Check your AWS repo:** When you refresh repository page and clicked repository, you should be able to see latest image in it.

![image](https://user-images.githubusercontent.com/24697147/166927224-d5d39949-154c-4177-acfb-726ff6b8baf8.png)

**11. Go to elastic container service (ECS) and create cluster:**

![image](https://user-images.githubusercontent.com/24697147/166927727-6a99b8e6-4a80-4302-9489-5eabef9c8187.png)

**12. Create Cluster:**


**13. Check your cluster:** Go to EC2 Service and click instances. 

![image](https://user-images.githubusercontent.com/24697147/166935709-a46e90d8-f6e7-4f71-a275-5fa3e84d1592.png)

