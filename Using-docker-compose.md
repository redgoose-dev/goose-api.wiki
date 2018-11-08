`docker-compose`를 사용하여 `mariadb`, `goose-api`, `phpmyadmin`을 한번에 컨테이너를 띄어서 사용할 수 있습니다.

## Ports guide

- db: 3306
- goose-api: 8000
- phpmyadmin: 8001


## goose-api 저장소에서 사용하는 경우

```bash
./script.sh ready
docker-compose up -d
```

## 외부 영역에서 사용하는 경우

```bash
curl -O https://raw.githubusercontent.com/redgoose-dev/goose-api/master/script.sh
chmod 755 script.sh
./script.sh init-docker
rm script.sh
```

위 명령들을 실행하고 재료들이 만들어졌으면 다음 명령을 실행하려 컨테이너들을 띄웁니다.

```bash
docker-compose up -d
```

## 컨테이너를 띄운 이후에서 해야할일

컨테이너가 이상없이 띄어졌으면 `docker ps` 명령으로 열려진 컨테이너 3개(`goose-mysql`, `goose-api`, `goose-myadmin`)를 확인할 수 있습니다.

위 명령을 실행하면 `.env` 파일이 만들어진것을 볼 수 있는데 내용을 입맛에 맞게 수정합니다.

__주의할점은 `DB_HOST`값은 `mysql`로 변경해주세요!__

`goose-api`를 인스톨하기전에 완전히 처음 설치하는 것이라면 `data/db/goose` 디렉토리가 만들어졌는지 확인하고 다음 과정으로 넘어가세요.

```bash
docker exec goose-api ./script.sh install
```

위 명령을 실행하고 `Success install!` 메시지를 보게되면 설치 성공했습니다. 그와함께 관리자로 사용할 수 있는 계정정보, Public token 값이 출력되어 있으므로 사용하는데 참고하시면 됩니다.
