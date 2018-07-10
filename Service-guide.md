## apps

`nest`를 그룹짓는 용도로 사용합니다. 주로 한 프로젝트의 그루핑을 위한 목록이라고 볼 수 있습니다.  
하나의 프로젝트를 nest와 article의 그룹이 되는 최상위 부모 역할을 할 수 있습니다.

### get items list

__[GET]__ `/apps`

##### headers

- Authorization: {PUBLIC_TOKEN}

##### parameter

| name | type | example | description |
|:---:|:---:|---|---|
| id | string | `goose_app` | app id |
| name | string | `Goose's app` | app name |

Common parameter : [Shortcuts](#global-parameter--index)

##### response

| key | type | note |
|:---:|:---:|---|
| code | number | response code |
| total | number | 총 갯수 |
| data | array | result data |
| success | boolean | 처리 성공여부 |

### get item

__[GET]__ `/apps/[i:srl]`

##### headers

| name | example | description |
|---|---|---|
| Authorization | `PUBLIC_TOKEN` | 공개용 토큰을 사용합니다. |

##### parameter

| name | type | example | description |
|:---:|:---:|---|---|
| field | string | `srl,id,name` | 가져오려는 필드 |

Common parameter : [Shortcuts](#global-parameter--item)

##### response

| key | type | note |
|:---:|:---:|---|
| code | number | response code |
| data | array | result data |
| success | boolean | 처리 성공여부 |



## articles

기초적인 요소이며 컨텐츠가 되는 서비스입니다.


-------

## global parameter / index

데이터 리스트에서 공통적으로 사용하는 파라메터입니다.

| name | type | example | description |
|:---:|:---:|---|---|
| limit | string | `0,20` | 출력 갯수를 잘라냅니다. `20`형태로 넣으면 20개를 가져오고, `2,10`으로 넣으면 2번째부터 10번째까지 가져옵니다. |
| page | number | `1` | page number |
| size | number | `20` | 한페이지에 가져오는 글 갯수 |
| sort | string | `desc|asc` | 역순으로 정렬 |
| order | string | `srl` | 정렬하는 기준이 되는 필드 |
| field | string | `srl,title` | 가져오려는 필드 |
| min | number | `0|1` | 결과값을 압축 |

## global parameter / item

하나를 선택한 데이터에서 공통적으로 사용하는 파라메터입니다.

| name | type | example | description |
|:---:|:---:|---|---|
| field | string | `srl,title` | 가져오려는 필드 |
| min | number | `0|1` | 결과값을 압축 |