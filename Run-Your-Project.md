1. While your instance is running, create docket-compose file

       touch docker-compose.yml

2. Go your docker-compose file

       vi docker-compose.yml

3. Enter your code in it:



4. Exit the docker-compose edition

        :wq

(Note: delete content of docker-compose.yml => :das )

(Note: "a" allows to edit file)

(Note: "qa" don't save and exit)

5. Go to link > Linux > Install the binary manually Instructions: [Docker-Compose Install](https://docs.docker.com/compose/install/)

6. Check your docker images

        docker images

![image](https://user-images.githubusercontent.com/24697147/170556842-0802fbc1-5167-42db-9198-40564c61320c.png)

7. Run your docker

       docker-compose up --detach
