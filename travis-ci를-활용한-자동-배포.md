## ✈️ EC2 Micro를 통한 배포
- 램 1GB의 프리티어로 제공해주는 EC2 micro를 사용했을 때 서버를 열거나 빌드를 할 시 과부하가 오는 현상이 있었습니다. 😭
- 이 때문에 계속적으로 원인을 찾다가 AWS CodeDeploy Agent의 log를 보게 되었고 램 부족 현상이라는 것을 알게 되었습니다.
- 따라서 열심히 구글링을 한 결과 리눅스의 SWAP 메모리를 지정하므로 해결했습니다.
- SWAP 메모리란 RAM이 부족할 경우 HDD의 일정공간을 마치 RAM처럼 사용하는 것입니다.
- [관련 링크](https://sundries-in-myidea.tistory.com/102)

## 🔨 Setting Files

### Dockerfile
```
# node 10.14 버전을 사용하겠다는 의미
FROM    node:10.14

# 해당 이미지를 만든 사용자의 정보
MAINTAINER Do-ho <hong7511059@gmail.com>

# 도커 컨테이너 호스트와 공유할 디렉터리 지정
VOLUME /deploy

# 도커 이미지를 실행할시 실행될 스크립트
COPY ./start-server.sh /usr/local/bin
RUN ln -s /usr/local/bin/start-server.sh /start-server.sh
CMD ["start-server.sh"]
```

### start-server.sh
```
#!/bin/bash

cd /deploy/client
yarn install
yarn build

cd /deploy/server
npm install
npm start
```

### docker-compose.blue.yml
```
version: '2'

services:
        node-server:
               image: node-server-image
               volumes:
                       - /home/ubuntu/deploy:/deploy
               ports:
                       - "5001:4000"
```

### docker-compose.green.yml
```
version: '2'

services:
        node-server:
               image: node-server-image
               volumes:
                       - /home/ubuntu/deploy:/deploy
               ports:
                       - "5002:4000"
```

### deploy.sh
```
CKER_APP_NAME=node-server

EXIST_BLUE=$(sudo docker-compose -p ${DOCKER_APP_NAME}-blue -f docker-compose.blue.yml ps | grep Up)

if [ -z "$EXIST_BLUE" ]; then
        echo "blue up"
        sudo docker-compose -p ${DOCKER_APP_NAME}-blue -f docker-compose.blue.yml up -d

        sleep 10

        sudo docker-compose -p ${DOCKER_APP_NAME}-green -f docker-compose.green.yml down
else
        echo "green up"
        sudo docker-compose -p ${DOCKER_APP_NAME}-green -f docker-compose.green.yml up -d

        sleep 10

        sudo docker-compose -p ${DOCKER_APP_NAME}-blue -f docker-compose.blue.yml down
fi
```

### nginx
```
# Load Balancing
upstream node-server {
        least_conn;
        server 127.0.0.1:5001 weight=5 max_fails=3 fail_timeout=10s;
        server 127.0.0.1:5002 weight=10 max_fails=3 fail_timeout=10s;
}

server {
        listen 5000;
        location / {
                proxy_pass http://node-server;
        }
}

server {
        listen 80;
        server_name <serverIP>;
        location / {
                root    /home/ubuntu/deploy/client/build;
                index   index.html;
                try_files $uri $uri/ /index.html;
        }
}
```

## 회고
- 자동 배포를 하면서 CI/CD의 로직에 대해서 알게 되었습니다.
- 세팅 파일이 하나가 잘못되면 다 안된다는 슬픈 현실 ㅠㅠ
- 아직 써보지 못한 Jenkins나 webhook을 이용해 배포도 해보고 싶다는 생각이 들었습니다.

## 참고 링크
- [Travis CI, AWS CodeDeploy, Docker 로 배포 자동화 및 무중단 배포 환경 구축하기 - (1)](https://velog.io/@jeff0720/Travis-CI-AWS-CodeDeploy-Docker-%EB%A1%9C-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94-%EB%B0%8F-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%B0%B0%ED%8F%AC-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0)
- [Travis CI, AWS CodeDeploy, Docker 로 배포 자동화 및 무중단 배포 환경 구축하기 - (2)](https://velog.io/@jeff0720/Travis-CI-AWS-CodeDeploy-Docker-%EB%A1%9C-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94-%EB%B0%8F-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%B0%B0%ED%8F%AC-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0-2)
- [EC2 micro 메모리 부족 현상 해결방법](https://sundries-in-myidea.tistory.com/102)