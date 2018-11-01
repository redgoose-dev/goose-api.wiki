`docker`를 이용하여 goose-api 환경을 만드는 법에 대하여 소개합니다.

## database container

database를 사용하기 위하여 `docker`를 통하여 `mariadb`를 띄어서 사용할 수 있습니다.

먼저 다음 명령어로 이미지를 가져옵니다.

```bash
docker pull mariadb:latest
```

다음으로 `mariadb`를 데몬으로 띄우기 위하여 컨테이너를 만듭니다. 환경값으로 mysql root password, database, user, password 같은 정보를 수정해서 실행합니다.

```bash
docker run --name goose-api-db \
  -e MYSQL_ROOT_PASSWORD=1234 \
  -e MYSQL_DATABASE=goose \
  -e MYSQL_USER=goose \
  -e MYSQL_PASSWORD=1234 \
  -p 3306:3306 \
  -v `pwd`/data/db:/var/lib/mysql/ \
  -d mariadb
```

이것으로 `localhost:3306`으로 mysql을 사용할 수 있습니다.  
만약 컨테이너 속으로 들어가서 직접 확인해보고 싶으면 다음 명령어를 실행하면 됩니다.

```bash
docker exec -it goose-api-db /bin/bash
mysql -ugoose goose -p
Enter password: 1234
```

## goose-api container

먼저 이 저장소에 있는 내용과 nginx, php, composer가 들어있는 환경을 만들기 위하여 다음 명령어로 이미지를 제작합니다.

```bash
docker build -t goose-api .
```

이미지 빌드 명령어대로 이미지가 만들어졌으면 이미지의 이름은 `goose-api` 일것입니다.

컨테이너 만들기전에 `.env`파일이 꼭 필요하므로 다음 명령어를 한번 실행해줍니다.

```bash
./script.sh ready
```

다음으로 `nginx`와 `php-fpm`을 띄우기 위하여 다음 명령어로 컨테이너를 만듭니다.

```bash
docker run --name goose-api \
  -v `pwd`/resource/nginx.conf:/etc/nginx/nginx.conf \
  -v `pwd`/.env:/goose/.env \
  -v `pwd`/data/:/goose/data/ \
  -v `pwd`/data/log-nginx:/var/log/nginx \
  -p 8000:80 \
  --link goose-api-db:mysql \
  -d goose-api
```

마지막으로 다음 명령을 실행하여 `goose-api`를 인스톨합니다.

```bash
docker exec goose-api ./script.sh install
```

`Success install!` 이라는 메시지를 볼 수 있다면 성공적으로 인스톨 되었다고 볼 수 있습니다.

이제 브라우저에서 `http://localhost:8000` 주소로 접속하면 다음과 같은 메시지가 출력된다면 정상적으로 작동되는것을 볼 수 있습니다.

```
{
  "code": 200,
  "message": "hello goose api",
  "success": true,
  "url": "http:\/\/localhost:8000\/",
  "time": "5.933ms"
}
```

그리고 `http://localhost:8000/apps`로 접속할때 다음과 같은 메시지로 출력된다면 db도 잘 작동된다고 볼 수 있습니다.

```
{
    "code": 401,
    "message": "Authorization error : Not found `Authorization` in header",
    "success": false,
    "url": "http:\/\/localhost:8000\/apps",
    "time": "5.623ms"
}
```

## 배포하기

`redgoose/goose-api`와 같은 경로는 자유롭게 변경하세요.

```bash
docker build -t redgoose/goose-api .
docker push redgoose/goose-api
```