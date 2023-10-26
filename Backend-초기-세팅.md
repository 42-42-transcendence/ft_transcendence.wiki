1. npm 설치 - (저는 brew로 설치 했는데 brew를 쓰지 않으시는 분들은 환경에 맞게 설치하시면 됩니다.)
```shell
brew install npm
``` 

2.  nestjs/cli 설치
```shell
npm install -g @nestjs/cli
```

3. git clone
```shell
git clone https://github.com/weejihye/transcendence.git
```

4. docker-compose.yml이 있는 디렉토리에서 도커 컴포즈
```shell
cd transcendence
docker-compose up -d
```

5. 프로젝트 디렉토리에서 서버 실행
```shell
cd backend
npm start
```

6. 웹브라우저에서 localhost:3000으로 접속시 helloworld 문구 출력시 성공