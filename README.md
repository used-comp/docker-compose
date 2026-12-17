# Docker Compose 예제 모음

자주 사용하는 오픈소스 도구를 Docker Compose로 실행해 볼 수 있도록 모아둔 예제 저장소입니다.
각 폴더는 서로 독립적이며, 폴더 안의 `docker-compose.yml`(또는 `.yaml`)로 실행합니다.

- [프로젝트 목록](#프로젝트-목록)
- [운영체제별 준비](#운영체제별-준비)
- [실행 방법](#실행-방법)
- [폐쇄망 반입 방법](#폐쇄망-반입-방법)
- [docker-compose.yml 옵션 설명](#docker-composeyml-옵션-설명)

> 예제 파일의 비밀번호와 시크릿 키는 테스트용입니다. 실제로 운영할 때는 반드시 변경하세요.

## 프로젝트 목록

| 폴더 | 설명 | 함께 실행되는 서비스 | 접속 주소 |
|---|---|---|---|
| [`gitea`](gitea) | 가벼운 Git 저장소 서버 | PostgreSQL | http://localhost:3000 (SSH: 2222) |
| [`gitlab`](gitlab) | Git 저장소, CI/CD, 이슈 관리를 포함한 DevOps 플랫폼 (EE) | - | https://gitlab.koboolean.com (`external_url` 값) |
| [`jenkins`](jenkins) | 빌드/배포 자동화(CI/CD) 서버 | - | http://localhost:8080 (에이전트: 50000) |
| [`redmine`](redmine) | 이슈/프로젝트 관리 도구. 플러그인과 테마를 넣어 이미지를 직접 빌드 | PostgreSQL | http://localhost:8086 |
| [`redmine/my-redmine`](redmine/my-redmine) | 공식 Redmine 이미지를 빌드 없이 사용하고 플러그인은 볼륨으로 연결 | PostgreSQL | http://localhost:8086 |
| [`openproject`](openproject) | 간트 차트, 일정, 작업 관리를 지원하는 프로젝트 관리 도구 | - (이미지에 포함) | http://localhost:18080 |
| [`plane`](plane) | Jira와 비슷한 이슈/스프린트 관리 도구 | PostgreSQL, Valkey, RabbitMQ, MinIO, Proxy | http://localhost |
| [`taiga`](taiga) | 스크럼/칸반 중심의 애자일 프로젝트 관리 도구 | PostgreSQL, RabbitMQ | http://localhost:9000 (API: 8000, RabbitMQ 관리: 15672) |
| [`elasticsearch`](elasticsearch) | 검색/분석 엔진과 시각화 도구 Kibana. 3노드 클러스터(`docker-compose.yaml`)와 단일 노드(`docker-compose.single.yaml`) 중 선택 | Kibana, 인증서 생성용 setup | https://localhost:9200, Kibana: http://localhost:5601 |
| [`opensearch`](opensearch) | Elasticsearch에서 파생된 검색/분석 엔진. 2노드 클러스터(`docker-compose.yaml`)와 단일 노드(`docker-compose.single.yaml`) 중 선택 | OpenSearch Dashboards | https://localhost:9200, Dashboards: http://localhost:5601 |

그 외 파일

- [`bitnami`](bitnami): Bitnami 컨테이너 소개 링크

### 실행 전 확인할 점

- **포트/이름 충돌**: `elasticsearch`와 `opensearch`(9200, 5601), `redmine`과 `redmine/my-redmine`(8086, 컨테이너 이름), `gitlab`과 `plane`(443)은 그대로 동시에 실행할 수 없습니다. `elasticsearch`와 `opensearch`는 각각의 클러스터와 단일 노드 구성도 같은 포트를 사용하므로 하나만 실행하세요.
- **gitea**: 호스트의 `/etc/timezone`과 `/etc/localtime`을 연결합니다. Windows와 macOS에서는 두 줄을 모두 제거하고, RHEL 계열 Linux처럼 `/etc/timezone`만 없는 경우에는 그 줄만 제거하세요. 시간대는 `environment`에 `- TZ=Asia/Seoul`을 추가해 지정할 수 있습니다.
- **gitlab**: `external_url`을 사용할 도메인으로 바꾸고 DNS나 hosts 파일에 등록하세요. 컨테이너의 SSH 기본 포트는 22이므로 SSH를 2424로 쓰려면 포트를 `2424:22`로 바꾸고 `gitlab_rails['gitlab_shell_ssh_port'] = 2424`를 추가해야 합니다.
- **redmine**: `Dockerfile`이 `plugins` 폴더를 복사하므로, 빌드 전에 `redmine/plugins` 폴더를 만들어야 합니다.
- **taiga**: 관리자 계정은 `docker exec -it taiga-back python manage.py createsuperuser`로 생성합니다.
- **elasticsearch, opensearch**: `vm.max_map_count` 값이 262144 이상이어야 합니다. 설정 방법은 [운영체제별 준비](#운영체제별-준비)를 참고하세요.

## 운영체제별 준비

이 저장소의 이미지는 모두 Linux 컨테이너이며, Windows, macOS, Linux에서 같은 compose 파일을 사용합니다.

| 운영체제 | 설치할 것 | 명령을 입력할 곳 |
|---|---|---|
| Windows | Docker Desktop (WSL 2 사용, Linux 컨테이너 모드) | PowerShell 또는 WSL 터미널 |
| macOS | Docker Desktop | 터미널 |
| Linux | Docker Engine, Docker Compose 플러그인 | 터미널 |

아래 설명에서 명령이 다른 경우에만 운영체제별로 나누어 적었습니다. WSL 터미널에서는 Linux 명령을 그대로 사용하면 됩니다.

**Windows**

- `./postgres`처럼 폴더를 직접 연결하는 프로젝트는 `C:\` 아래에서 실행하면 PostgreSQL 권한 오류가 나거나 느릴 수 있습니다. WSL 안의 폴더(예: `~/docker-compose`)에 두고 실행하는 것을 권장합니다.
- `plane/setup.sh`는 PowerShell에서 실행할 수 없으므로 WSL에서 실행하세요. compose 파일만 실행할 때는 필요하지 않습니다.

**macOS**

- Apple Silicon(M 시리즈)은 arm64입니다. arm64를 지원하지 않는 이미지는 `export DOCKER_DEFAULT_PLATFORM=linux/amd64`를 설정하면 에뮬레이션으로 실행할 수 있지만 느릴 수 있습니다.

**메모리**

- Windows와 macOS에서는 Docker Desktop에 할당된 메모리 안에서만 컨테이너가 실행됩니다. `elasticsearch`, `gitlab`, `plane`처럼 무거운 프로젝트가 강제 종료되면 할당량을 늘리세요. macOS는 Docker Desktop의 Settings > Resources에서, Windows(WSL 2)는 `%UserProfile%\.wslconfig`에서 설정합니다.

**`vm.max_map_count` 설정 (elasticsearch, opensearch)**

```bash
# Linux
sudo sysctl -w vm.max_map_count=262144
```

```powershell
# Windows: 실행 중 max_map_count 오류가 나는 경우
wsl -d docker-desktop -u root sysctl -w vm.max_map_count=262144
```

macOS는 Docker Desktop 내부 Linux에 적용되는 값이라 macOS 터미널에서 `sysctl`로 바꿀 수 없습니다. 오류가 나면 먼저 Docker Desktop을 최신 버전으로 업데이트하세요.

## 실행 방법

```bash
# 1. 프로젝트 폴더로 이동
cd gitea

# 2. 백그라운드로 실행
docker compose up -d

# 3. 상태와 로그 확인
docker compose ps
docker compose logs -f

# 4. 종료 (컨테이너와 네트워크 삭제, 데이터는 유지)
docker compose down
```

> `docker compose down -v`는 named volume까지 삭제하므로 데이터가 사라집니다.

`elasticsearch`와 `opensearch`는 구성에 따라 compose 파일을 선택합니다. 두 구성의 데이터는 서로 다른 볼륨에 저장되어 공유되지 않습니다.

```bash
cd elasticsearch  # 또는 cd opensearch

# 클러스터 (elasticsearch 3노드, opensearch 2노드)
docker compose up -d

# 단일 노드 (종료, 로그 확인 등 다른 명령에도 -f 옵션을 똑같이 붙인다)
docker compose -f docker-compose.single.yaml up -d
docker compose -f docker-compose.single.yaml down
```

> 단일 노드에서는 복제본(replica)을 배치할 다른 노드가 없어, 복제본이 1개 이상인 인덱스가 있으면 클러스터 상태가 `yellow`로 표시됩니다. 인덱스의 `number_of_replicas`를 0으로 설정하면 `green`이 됩니다.

환경변수 파일이 필요한 프로젝트는 먼저 아래 작업을 해야 합니다.

```bash
# elasticsearch, opensearch: .env를 만든 뒤 비밀번호와 버전 등 빈 값을 채운다
cp .env.example .env

# plane: plane/plane-app 폴더에서 실행하며, plane.env를 사용하도록 지정한다
cd plane/plane-app
export COMPOSE_ENV_FILES=plane.env
docker compose up -d
```

Windows PowerShell에서는 `export` 대신 `$env:`를 사용합니다. `cp`는 그대로 쓸 수 있습니다.

```powershell
cd plane/plane-app
$env:COMPOSE_ENV_FILES = "plane.env"
docker compose up -d
```

## 폐쇄망 반입 방법

인터넷이 되는 PC에서 이미지를 tar로 묶고, 폐쇄망 서버에서 tar를 풀어 실행합니다. 폐쇄망 서버에는 Docker와 Docker Compose가 미리 설치되어 있어야 합니다.

묶는 PC와 실행할 서버의 운영체제는 달라도 됩니다. 예를 들어 Windows나 macOS에서 묶은 tar를 Linux 서버에서 사용할 수 있습니다. 대신 **CPU 아키텍처**는 서버에 맞춰야 합니다.

### 1. 이미지를 tar로 묶기 (인터넷 환경)

아래 명령은 실행할 프로젝트 폴더 안에서 입력합니다. `plane`은 위의 `COMPOSE_ENV_FILES` 설정을, `elasticsearch`와 `opensearch`는 `.env` 작성을 먼저 하세요. `elasticsearch`나 `opensearch`를 단일 노드로 반입할 때는 `docker compose` 명령마다 `-f docker-compose.single.yaml`을 붙이세요.

먼저 폐쇄망 서버에서 CPU 아키텍처를 확인합니다. 모든 운영체제에서 같은 명령을 사용합니다.

```bash
# x86_64 → linux/amd64, aarch64 → linux/arm64
docker info --format "{{.Architecture}}"
```

**macOS / Linux / WSL**

```bash
cd gitea

# 폐쇄망 서버의 아키텍처 지정
export DOCKER_DEFAULT_PLATFORM=linux/amd64

# 필요한 이미지 목록 확인
docker compose config --images | sort -u

# 이미지 다운로드
docker compose pull

# 모든 이미지를 하나의 tar로 저장
docker save -o images.tar $(docker compose config --images | sort -u)
```

**Windows PowerShell**

```powershell
cd gitea

# 폐쇄망 서버의 아키텍처 지정
$env:DOCKER_DEFAULT_PLATFORM = "linux/amd64"

# 필요한 이미지 목록 확인
$images = docker compose config --images | Sort-Object -Unique
$images

# 이미지 다운로드
docker compose pull

# 모든 이미지를 하나의 tar로 저장
docker save -o images.tar $images
```

`redmine`처럼 `build`를 사용하는 프로젝트는 `docker compose pull` 대신 아래 명령을 사용합니다.

```bash
docker compose pull --ignore-buildable
docker compose build --pull
```

이미지를 하나씩 저장하거나 압축할 수도 있습니다.

```bash
# 이미지 하나만 저장
docker save -o gitea.tar docker.gitea.com/gitea:1.27.3

# gzip으로 압축해 용량 줄이기 (images.tar.gz 생성, macOS / Linux / WSL)
gzip images.tar
```

> `docker export`는 컨테이너의 파일 시스템만 저장하고 이미지의 태그와 실행 설정은 보존하지 않습니다. 이미지를 옮길 때는 `docker save`를 사용하세요.

### 2. 반입할 파일 준비

- `images.tar` (또는 `images.tar.gz`)
- `docker-compose.yml` (또는 `docker-compose.yaml`, `docker-compose.single.yaml`)
- 환경변수 파일: `.env`, `plane.env` (`.env`는 Git에 올라가지 않고 숨김 파일이라 빠뜨리기 쉬움)
- 볼륨으로 연결하는 폴더: 예) `redmine/my-redmine/plugins`

전송 중 파일이 손상되지 않았는지 확인할 수 있도록 체크섬도 만들어 둡니다.

```bash
# Linux
sha256sum images.tar > images.tar.sha256

# macOS
shasum -a 256 images.tar > images.tar.sha256
```

```powershell
# Windows PowerShell: 출력된 Hash 값을 기록해 둔다
Get-FileHash images.tar -Algorithm SHA256
```

매체 용량 제한이 있다면 파일을 나눈 뒤 폐쇄망에서 합칩니다. Windows에서 나눌 때는 WSL이나 Git Bash에서 아래 `split` 명령을 사용하세요.

```bash
# macOS / Linux / WSL / Git Bash
# 나누기
split -b 2000m images.tar images.tar.part-

# 합치기
cat images.tar.part-* > images.tar
```

```powershell
# Windows PowerShell에서 합치기
cmd /c "copy /b images.tar.part-* images.tar"
```

### 3. tar를 풀고 실행하기 (폐쇄망)

반입한 파일을 원래 프로젝트와 같은 이름의 폴더에 넣고 실행합니다. `build`로 만든 이미지는 이름이 폴더명을 따라 정해지므로(`redmine-redmine`) 폴더명이 다르면 이미지를 찾지 못합니다.

먼저 파일이 손상되지 않았는지 확인합니다.

```bash
# Linux
sha256sum -c images.tar.sha256

# macOS
shasum -a 256 -c images.tar.sha256
```

```powershell
# Windows PowerShell: 묶을 때 기록한 Hash 값과 같은지 비교
Get-FileHash images.tar -Algorithm SHA256
```

이후 명령은 모든 운영체제에서 같습니다.

```bash
cd gitea

# tar에서 이미지 불러오기 (.tar.gz도 압축을 풀지 않고 그대로 사용 가능)
docker load -i images.tar

# 이미지 확인
docker images

# 외부에서 이미지를 받거나 빌드하지 않고 실행
docker compose up -d --pull never --no-build
```

> `tar -xf`로 압축을 푸는 것이 아니라 `docker load`로 불러와야 합니다.

### 자주 발생하는 문제

| 증상 | 원인과 해결 방법 |
|---|---|
| `exec format error` | 이미지와 서버의 CPU 아키텍처가 다름. `DOCKER_DEFAULT_PLATFORM`을 맞춰 다시 받아 저장 |
| `No such image` 또는 pull 시도 | 이미지 이름/태그가 compose 파일과 다르거나 누락됨. `docker images`와 `docker compose config --images`를 비교 |
| GitLab 인증서 발급 실패 | `external_url`이 `https`이면 Let's Encrypt 발급을 시도함. 폐쇄망에서는 `http`를 쓰거나, `letsencrypt['enable'] = false` 설정 후 사설 인증서를 등록 |
| Jenkins 플러그인 설치 실패 | 플러그인은 이미지에 포함되지 않음. 필요한 플러그인 파일을 의존성까지 함께 별도로 반입 |

`gitlab/gitlab-ee`, `taigaio/taiga-back`처럼 태그가 없거나 `latest`인 이미지는 받는 시점에 따라 버전이 달라집니다. 반입할 때는 `postgres:15`처럼 버전을 지정하는 것이 좋습니다.

## docker-compose.yml 옵션 설명

이 저장소의 compose 파일에서 사용하는 옵션입니다. 전체 옵션은 [Docker Compose 공식 문서](https://docs.docker.com/reference/compose-file/)를 참고하세요.

### 최상위 옵션

- `version`: compose 파일 형식의 버전. 현재 Docker Compose에서는 사용하지 않으며, 적어두면 경고만 출력되므로 생략해도 된다.
- `name`: 프로젝트 이름. 생략하면 폴더명이 사용되며, 컨테이너, 볼륨, 네트워크를 프로젝트별로 구분하는 데 쓰인다. (`elasticsearch`, `opensearch` 단일 노드) `.env`의 `COMPOSE_PROJECT_NAME`이 있으면 그 값이 우선한다.
- `services`: 실행할 컨테이너 목록. 하위에 적은 이름(`db`, `redmine` 등)은 같은 네트워크 안에서 호스트명으로 쓸 수 있다.
- `volumes`: Docker가 관리하는 저장 공간(named volume)을 선언한다.
	- `driver: local`: 호스트의 로컬 디스크에 저장한다. (default)
- `networks`: 컨테이너끼리 통신할 네트워크를 선언한다. 선언하지 않으면 프로젝트별 기본 네트워크가 만들어진다.
	- `external: false`: Compose가 네트워크를 직접 생성하고 관리한다. (default) `true`이면 미리 만들어둔 네트워크를 사용한다.
- `x-*`: Compose가 무시하는 사용자 정의 영역. 공통 설정을 모아둘 때 사용한다. (`plane`)

### 이미지와 실행

- `image`: 사용할 이미지. `이름:태그` 형식이며 태그를 생략하면 `latest`가 사용된다.
- `build`: 이미지를 직접 빌드할 때 `Dockerfile`이 있는 경로. `build: .`은 현재 폴더를 의미한다.
- `container_name`: 컨테이너 이름을 지정한다. 호스트 안에서 중복될 수 없으며, 지정하면 컨테이너를 여러 개로 늘릴 수 없다.
- `command`: 이미지의 기본 실행 명령(CMD)을 덮어쓴다.
- `user`: 컨테이너 안에서 프로세스를 실행할 사용자. `root` 또는 `"0"`은 root 사용자를 의미한다.
- `privileged`: `true`이면 컨테이너에 호스트의 거의 모든 권한을 준다. 보안상 위험하므로 꼭 필요한 경우에만 사용한다. (`jenkins`)

### 재시작과 실행 순서

- `restart`: 컨테이너가 종료되었을 때의 재시작 정책. 4가지가 있다.
	- `no`: container를 재시작 시키지 않는다. (default)
	- `on-failure[:max-retries]`: container가 정상적으로 종료되지 않은 경우(exit code가 0이 아님)에만 재시작 시킨다. max-retries도 함께 주면 재시작 최대 시도횟수를 지정할 수 있고, 테스트 서버 등과 같은 리모트에 설정하면 좋을 것 같다.
	- `always`: container를 항상 재시작시킨다. exit code 상관 없이 항상 재시작 된다. 직접 stop한 container도 Docker가 재시작되면 다시 실행된다.
	- `unless-stopped`: container를 stop시키기 전 까지 항상 재시작 시킨다. 직접 stop한 container는 Docker가 재시작되어도 실행되지 않는다.
- `depends_on`: 서비스의 시작 순서를 지정한다. 이름만 적으면 컨테이너가 시작되는 순서만 보장하고, 내부 서비스가 준비될 때까지 기다리지는 않는다.
	- `condition: service_healthy`: 대상의 `healthcheck`가 성공할 때까지 기다린 뒤 시작한다.
- `healthcheck`: 컨테이너가 정상 동작하는지 주기적으로 검사한다.
	- `test`: 검사 명령. `CMD-SHELL`은 뒤의 문자열을 쉘로 실행하며, 종료 코드가 0이면 정상이다.
	- `interval`: 검사 주기
	- `timeout`: 검사 한 번의 최대 대기 시간
	- `retries`: 연속으로 몇 번 실패하면 비정상(unhealthy)으로 볼지 지정
- `deploy`: 배포 관련 설정. (`plane`)
	- `replicas`: 실행할 컨테이너 개수
	- `restart_policy.condition`: 재시작 조건. `any`는 항상, `on-failure`는 비정상 종료 시, `none`은 재시작하지 않음

### 네트워크

- `ports`: 컨테이너 포트를 호스트에 공개한다. `"호스트:컨테이너"` 형식으로, `"8086:3000"`은 호스트의 8086으로 들어온 요청을 컨테이너의 3000으로 전달한다. 아래처럼 풀어서 적을 수도 있다.
	- `target`: 컨테이너 포트
	- `published`: 호스트 포트
	- `protocol`: `tcp` 또는 `udp`
	- `mode`: `host`는 각 노드의 포트를 직접 공개하고, `ingress`는 Swarm에서 로드밸런싱한다.
- `expose`: 컨테이너가 사용하는 포트를 표시한다. 호스트에는 공개되지 않는다.
- `networks`: 서비스가 연결될 네트워크. 같은 네트워크에 있는 서비스끼리 서비스 이름으로 통신할 수 있다.

### 데이터 저장

- `volumes`: 컨테이너를 삭제해도 데이터가 유지되도록 저장 공간을 연결한다. `원본:컨테이너 경로[:옵션]` 형식이다.
	- `./postgres:/var/lib/postgresql/data`: 호스트의 폴더를 직접 연결한다. (bind mount)
	- `gitlab_data:/var/opt/gitlab`: Docker가 관리하는 볼륨을 연결한다. (named volume) 최상위 `volumes`에도 선언해야 한다.
	- `:ro`: 컨테이너에서 읽기만 가능하게 한다.
	- `/var/run/docker.sock:/var/run/docker.sock`: 컨테이너에서 호스트의 Docker를 제어할 수 있게 한다. 사실상 호스트의 root 권한을 주는 것이므로 주의한다. (`jenkins`)

### 환경변수

- `environment`: 컨테이너에 전달할 환경변수. `KEY: value` 또는 `- KEY=value` 형식으로 적는다.
- `${변수}`: `.env` 파일이나 쉘의 환경변수 값으로 치환된다.
- `${변수:-기본값}`: 변수가 없거나 비어 있으면 기본값을 사용한다.

### 리소스 제한

- `shm_size`: 컨테이너의 공유 메모리(`/dev/shm`) 크기. 기본값은 64MB이며, 공유 메모리를 많이 쓰는 GitLab 같은 서비스에서 늘려준다.
- `mem_limit`: 컨테이너가 사용할 수 있는 최대 메모리
- `ulimits`: 컨테이너 프로세스의 리소스 제한. `soft`는 실제로 적용되는 값, `hard`는 올릴 수 있는 최댓값이다.
	- `memlock`: 메모리에 고정할 수 있는 크기. `-1`은 무제한이며, 검색 엔진의 메모리가 스왑되지 않도록 할 때 사용한다.
	- `nofile`: 동시에 열 수 있는 파일 개수

### YAML 문법

- `|`: 여러 줄 문자열을 줄바꿈을 유지한 채 전달한다. (`gitlab`)
- `>`: 여러 줄 문자열의 줄바꿈을 공백으로 바꿔 전달한다. 들여쓰기가 더 깊은 줄의 줄바꿈은 유지된다. (`elasticsearch`)
- `&이름`, `*이름`: `&`로 설정에 이름을 붙이고 `*`로 다시 사용한다. (`plane`)
- `<<`: 다른 설정의 내용을 현재 위치에 합친다. (`plane`)
