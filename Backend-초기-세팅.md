0. docker(docker desktop)가 설치가 되어있어야 합니다.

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

4. 루트 디렉토리에서 make로 postgres, pgadmin 컨테이너를 실행합니다.
```shell
$ make
```

5. backend 디렉토리로 변경하여 npm start를 실행한다.
```shell
$ cd backend
$ npm start
```

6. 웹브라우저에서 localhost:3001/api으로 접속시 swagger 문서가 출력되면 정상적으로 실행된 것 입니다.


---------------------------------------------------------------------

### db 연결이 잘 안되거나 sql 쿼리가 잘 실행되지 않을 때
- make down을 하여 db 컨테이너를 멈춘 후 루트 디렉터리의 data를 삭제하고 make로 다시 db 컨테이너를 띄웁니다.
```shell
$ make down
$ rm -rf data
$ make
```