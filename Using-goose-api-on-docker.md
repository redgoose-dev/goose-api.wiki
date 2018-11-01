## Database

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