---
title: 'SSH 포트 없이 Next.js를 EC2에 배포하기: GitHub OIDC, S3, SSM으로 만든 CD 기록'
description: '회사 Next.js 웹을 EC2 한 대와 CloudFront로 올리고 GitHub Actions 배포를 붙인 기록이다. 22번 포트를 열지 않고 OIDC, S3 사전 서명 주소, SSM Run Command로 배포했고, 운영은 한 인스턴스 안에서 두 포트를 번갈아 쓰는 무중단 교체로 만들었다. 계정과 주소 같은 값은 가리고 적었다.'
pubDate: 2026-12-14
tags: [AWS, EC2, CloudFront, GitHubActions, OIDC, SSM, Nextjs, nginx, PM2, 배포]
category: '실험'
---

회사에서 만드는 커머스 서비스의 웹(Next.js 16)을 AWS에 올리고 GitHub Actions 배포를 붙였다. 개발 서버와 운영 서버를 각각 EC2 한 대로 만들었고, 브랜치에 병합하면 CI가 통과한 커밋이 서버에 올라간다.

이 글은 그 작업의 기록이다. 계정 번호, 인스턴스 ID, 도메인, 버킷 이름, 저장소 이름, 헤더 값, 서버 경로와 변수 이름은 자리 표시자(`<...>`)나 일반적인 이름으로 바꿔 적었다. 구조와 판단은 실제 그대로다.

## 전제

- 배포 대상은 Next.js 웹 하나다. pnpm 모노레포 안에 있다.
- 두 서버 모두 지금은 목업 데이터로 돈다. 실제 백엔드는 나중에 붙는다.
- 도메인이 아직 없다. CloudFront 기본 도메인을 쓴다.
- 인스턴스는 환경마다 한 대다.
- 이 저장소는 브랜치 보호를 쓸 수 없다. 쓰기 권한이 있으면 dev, main에 직접 push할 수 있다.

마지막 조건이 권한 설계에 영향을 줬다. 아래 "신뢰 경계"에서 다시 적는다.

## 전체 구조

```
브라우저, 앱 WebView
  │ HTTPS  https://<배포 ID>.cloudfront.net
CloudFront
  │ HTTP 80 (원본 검증 헤더)
EC2 nginx (보안 그룹: CloudFront 원본용 접두사 목록만 80 허용, 22 닫힘)
  │ 127.0.0.1:<앱 포트>
Next standalone server.js (PM2 fork 1개)

GitHub Actions: CI 성공(dev push → 개발, main push → 운영) → 배포 워크플로
  target(대상, CI, 스위치 확인)
  → plan(SSM으로 서버가 실행 중인 커밋을 읽고 바뀐 경로 비교)
  → build(비밀 값과 AWS 권한 없음, 묶음 sha256 계산)
  → deploy(S3 업로드 + SSM 실행)
```

ALB는 두지 않았다. 인스턴스가 하나이고 도메인이 없어 ACM 인증서를 붙일 곳도 없다. HTTPS는 CloudFront 기본 도메인이 맡고, 배포 상태 확인은 SSM으로 서버 안에서 `127.0.0.1`에 한다. 인스턴스를 여러 대로 늘리면 그때 다시 본다.

## 서버에 어떻게 들어갈 것인가

세 가지를 놓고 골랐다.

| 방식 | 판단 |
| --- | --- |
| SSM Run Command + S3 사전 서명 주소 (채택) | 인바운드 포트가 없다. SSH 키를 GitHub에 두지 않는다. 역할 권한을 인스턴스 하나, 문서 하나, 버킷 접두사 하나로 좁힐 수 있고 CloudTrail에 남는다 |
| 러너 IP를 보안 그룹에 잠깐 허용 + SSH | 22번이 잠깐이라도 인터넷에 열린다. 보안 그룹 규칙을 더하는 권한은 IAM으로 포트와 CIDR을 제한할 수 없어, 역할이 탈취되면 무엇이든 열 수 있다. 제거 단계가 실패하면 규칙이 남는다 |
| 자체 호스팅 러너 | 인바운드는 없지만 서버에 저장소 접근 토큰을 가진 상주 프로세스가 생긴다. 러너 갱신과 격리를 따로 관리해야 한다 |

채택한 방식의 흐름은 이렇다.

1. 러너가 GitHub OIDC 토큰으로 AWS 역할을 맡아 임시 자격 증명을 받는다. 장기 키는 어디에도 두지 않는다.
2. 빌드 묶음을 S3에 올리고 사전 서명 주소를 만든다.
3. SSM Run Command로 서버에 명령을 보낸다. 서버는 S3 권한 없이 사전 서명 주소를 `curl`로 받는다.

자격 증명은 서드파티 액션을 더하지 않으려고 러너에 기본으로 있는 `aws` CLI로 직접 처리했다. 시작할 때 OIDC 토큰을 한 번 받아 `aws sts assume-role-with-web-identity`를 한 번 부르고, 받은 임시 키를 그 단계의 모든 호출에 쓴다. 토큰과 키는 `::add-mask::`로 로그에서 가린다.

## 신뢰 경계: environment 규칙을 역할보다 먼저 만든다

순서가 중요했다. GitHub environment의 배포 브랜치 규칙을 먼저 걸고, 그 다음에 AWS 역할을 만든다.

배포 역할의 신뢰 정책은 OIDC 토큰의 `sub`가 특정 environment를 가리킬 때만 역할을 내준다. 그런데 이 역할은 사실상 그 인스턴스의 root 셸이다. SSM의 `AWS-RunShellScript`는 서버에서 root로 돈다. 실제 경계는 "어느 브랜치가 그 environment를 쓸 수 있는가"뿐이다.

규칙 없이 역할부터 만들면, 쓰기 권한이 있는 사람 누구나 아무 브랜치에 그 environment를 참조하는 워크플로를 올려 역할을 맡을 수 있다. 워크플로가 environment를 처음 참조하면 GitHub가 규칙 없는 environment를 자동으로 만들기도 한다.

그래서 이렇게 했다.

- 개발 environment: 브랜치 규칙 `dev`, `main`만 허용
- 운영 environment: 브랜치 규칙 `main`만 허용

개발에 `main`이 들어가는 이유는 뒤의 "`workflow_run`은 기본 브랜치의 파일로 돈다"에서 적는다.

한계도 있는 그대로 적어 둔다. 브랜치 보호를 쓸 수 없으니 규칙을 건 뒤에도 역할을 맡을 수 있는 사람은 저장소 쓰기 권한자 전원이다. 규칙이 막는 것은 다른 브랜치, 태그, 포크에서의 실행이다. 그래서 이 인스턴스와 역할에는 목업 외의 자원과 비밀을 두지 않았고, 역할 권한은 최소로 잡았다.

## AWS 쪽 구성

### EC2

- 기본 VPC 대신 전용 VPC를 새로 만들고 퍼블릭 서브넷에 뒀다.
- 아키텍처는 x86_64다. 빌드 러너가 x64라서 `sharp`의 네이티브 바이너리가 산출물에 그대로 들어간다. Graviton을 쓰려면 빌드 러너도 arm으로 바꿔야 한다.
- 사양은 `t3.small`. 서버에서 빌드하지 않고 Node 프로세스 1개와 nginx만 돈다.
- OS는 Amazon Linux 2023, IMDSv2 필수, 디스크 gp3 30GB.
- 인스턴스 프로필에는 SSM 관리형 정책만 붙였다. S3 권한은 필요 없다.
- 보안 그룹 인바운드는 HTTP 80 하나, 소스는 CloudFront 원본용 관리형 접두사 목록뿐이다. 22번은 열지 않았다.
- 탄력적 IP를 붙이고, CloudFront 원본에는 그 퍼블릭 DNS 이름을 썼다. 정지 후 시작해도 주소가 바뀌지 않는다.

### 서버 초기 설정

접속은 SSM Session Manager로 했다. 배포용 OS 사용자를 만들고 nginx, rsync, Node 24, PM2를 깔았다. 배포 묶음이 standalone이라 서버에는 pnpm도, 의존성 설치도, 빌드도 필요 없다.

Node는 공식 배포본을 받아 체크섬을 확인하고 `/opt`에 푼 뒤 `/usr/local/bin`에 링크했다.

```bash
NODE_VERSION=v24.<x>.<y>
cd /tmp
curl -fsSLO "https://nodejs.org/dist/$NODE_VERSION/node-$NODE_VERSION-linux-x64.tar.xz"
curl -fsSL "https://nodejs.org/dist/$NODE_VERSION/SHASUMS256.txt" \
  | grep " node-$NODE_VERSION-linux-x64.tar.xz\$" | sha256sum -c -
sudo tar -xJf "node-$NODE_VERSION-linux-x64.tar.xz" -C /opt
sudo ln -sfn "/opt/node-$NODE_VERSION-linux-x64" /opt/node
sudo ln -sf /opt/node/bin/node /opt/node/bin/npm /opt/node/bin/npx /usr/local/bin/
```

`sudo`는 `secure_path`로 `PATH`를 바꾼다. 그래서 PM2 설치와 배포 명령 모두에 같은 `PATH`를 직접 줬다. 설치가 끝나면 배포 스크립트와 같은 사용자, 같은 `PATH`로 도구가 다 보이는지 확인한다.

```bash
sudo -H -u <배포 사용자> env -u SUDO_COMMAND PATH=/usr/local/bin:/usr/bin:/bin bash -c \
  'cd / && command -v node pm2 rsync tar curl sha256sum && node -v && echo ok'
```

### 비밀 값은 서버 파일에만

세션 서명 키 같은 비밀 값은 서버의 환경 파일에 한 번 만들어 둔다. GitHub, 빌드 산출물, 로그를 거치지 않는다.

```bash
sudo -u <배포 사용자> install -m 600 /dev/null <앱 상위 폴더>/<환경 파일>.env
```

PM2는 `node --env-file=<서버 환경 파일> --env-file=build.env server.js`로 앱을 띄운다. 값이 Node 프로세스 안에서 읽히므로 PM2 dump에는 경로만 남는다. `build.env`는 러너가 만드는 비밀 아닌 값(포트, 배포 커밋, 빌드한 Node 메이저 버전 등)이다.

### nginx

CloudFront 뒤에서 앱 포트로 넘기는 설정이다. 핵심만 적는다.

```nginx
map $http_cloudfront_forwarded_proto $forwarded_proto {
  default $http_cloudfront_forwarded_proto;
  "" $scheme;
}

server {
  listen 80 default_server;
  server_name _;

  if ($http_<원본 검증 헤더> != "<원본 검증 값>") {
    return 403;
  }

  gzip off;
  add_header X-Robots-Tag "noindex, nofollow, noarchive" always;

  location / {
    proxy_pass http://127.0.0.1:<앱 포트>;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Proto $forwarded_proto;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_buffer_size 16k;
    proxy_buffers 8 16k;
    proxy_busy_buffers_size 32k;
  }
}
```

- 원본 검증 헤더: 접두사 목록만으로는 다른 계정의 CloudFront 배포도 원본에 닿을 수 있다. 긴 무작위 값을 nginx 설정과 CloudFront 원본 사용자 지정 헤더에만 두고 한 번 더 막았다. 저장소에는 두지 않는다.
- 버퍼: Next 응답의 큰 `Link` 헤더가 기본 버퍼를 넘으면 nginx가 502를 낸다. 값을 늘렸다.
- `X-Robots-Tag`: 목업인 동안은 주소를 아는 누구나 열 수 있다. 검색 수집만 응답 헤더로 막았다.
- 압축은 Next가 하므로 nginx에서는 껐다.

### CloudFront

- 원본은 EC2 퍼블릭 DNS, HTTP only, 포트 80. 원본 사용자 지정 헤더에 검증 값을 넣는다.
- 뷰어 프로토콜은 HTTP를 HTTPS로 리다이렉트, 인증서는 기본 인증서.
- 동작은 둘로 나눴다.

| 경로 | 캐시 정책 | 원본 요청 정책 |
| --- | --- | --- |
| 기본(`*`) | `CachingDisabled` | `AllViewerAndCloudFrontHeaders-2022-06` |
| `/_next/static/*` | `Managed-CachingOptimized` | 없음 |

HTML, RSC, API, 세션은 캐시하지 않고 모든 헤더, 쿠키, 쿼리를 원본에 넘긴다. `/_next/static`은 해시 파일명이라 길게 캐시한다. 그래서 배포 뒤 무효화가 필요 없다.

여기서 하나 조심할 것이 있었다. 콘솔이 기본 동작에 미리 골라 두는 값을 그대로 두면 안 된다. 추천 캐시 정책은 응답을 캐시할 수 있고, 추천 원본 요청 정책은 `CloudFront-Forwarded-Proto`를 넘기지 않는다. 두 값을 직접 골랐다.

오류 응답의 "오류 캐싱 최소 TTL"은 0으로 뒀다. 배포 중 잠깐 난 오류가 엣지에 남지 않게 하려는 것이다.

### S3와 배포 역할

- 버킷은 비공개, 퍼블릭 액세스 차단, 기본 암호화. 배포 묶음 접두사는 7일 뒤 삭제하는 수명 주기 규칙을 걸었다.
- 역할은 환경마다 따로 만들었다. 개발 역할을 넓혀서 운영에 쓰지 않는다.

신뢰 정책은 이런 모양이다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Federated": "arn:aws:iam::<account-id>:oidc-provider/token.actions.githubusercontent.com" },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "<이 저장소의 sub 형식>:environment:<환경 이름>"
        }
      }
    }
  ]
}
```

`sub`는 꼭 실제 값을 확인하고 넣어야 한다. 흔히 보는 예시는 `repo:<owner>/<repo>:environment:<이름>`인데, 내 저장소는 소유자와 저장소 이름 뒤에 숫자 ID가 붙는 형식이었다. 신뢰 정책의 `sub`가 토큰과 한 글자라도 다르면 역할 맡기가 `AccessDenied`로 실패한다. 형식은 `gh api repos/{owner}/{repo}/actions/oidc/customization/sub`로 확인할 수 있다.

권한 정책은 세 가지만 준다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::<bucket>/<앱>/<환경>/*"
    },
    {
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ec2:<region>:<account-id>:instance/<instance-id>",
        "arn:aws:ssm:<region>::document/AWS-RunShellScript"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "ssm:GetCommandInvocation",
      "Resource": "*"
    }
  ]
}
```

`s3:GetObject`가 들어간 이유는 사전 서명 주소가 이 역할의 권한으로 서명되기 때문이다.

## 배포 워크플로

### CI가 통과한 커밋만 배포한다

배포 워크플로는 `workflow_run`으로 시작한다. CI가 끝났을 때 깨어나고, 아래를 모두 만족할 때만 진행한다.

- CI 결과가 성공
- CI를 일으킨 이벤트가 push (PR 실행은 제외)
- 같은 저장소 (포크 제외)
- 브랜치가 dev 또는 main
- 그 대상의 자동 배포 스위치(저장소 변수)가 켜져 있음

스위치는 대상별 저장소 변수로 뒀다. 값이 `true`가 아니면 실패가 아니라 건너뜀으로 남는다. AWS 설정이 끝나기 전에 CI가 성공할 때마다 빨간 실행이 생기지 않게 하려는 것이고, 운영만 따로 멈출 수도 있다.

수동 실행은 스위치와 관계없이 돈다. 첫 배포를 수동으로 확인한 뒤 스위치를 켜는 순서로 썼다.

### `workflow_run`은 기본 브랜치의 파일로 돈다

이 점을 놓치면 헷갈린다.

- 워크플로 파일이 main에 들어가기 전에는 자동 배포가 시작되지 않는다.
- 워크플로 YAML을 고치면 main에 반영돼야 적용된다.
- 실행 ref가 main이다. 그래서 개발 environment의 배포 브랜치 규칙에 `dev`와 `main`을 함께 허용해야 했다.

### 서버가 실제로 실행 중인 커밋과 비교한다

바뀐 경로가 있을 때만 배포한다. 비교 기준은 "서버가 지금 실행 중인 커밋"이다.

`plan` job이 SSM으로 서버 안에서 상태 확인 주소를 불러 응답의 `revision`을 읽는다. 기존 상태 확인 주소에 배포 커밋 필드를 하나 더했다.

- `HEAD^1`과 비교하지 않는 이유: CI의 `cancel-in-progress`로 취소된 앞 push의 변경을 놓친다.
- 디스크의 파일을 읽지 않는 이유: 교체 도중 실패하면 실행 중인 버전과 달라질 수 있다.
- 응답이 없으면 "알 수 없음"으로 보고 배포한다. 실패한 배포를 다시 돌리면 건너뛰지 않는다.
- 서버 커밋이 이 커밋이거나 그 후손이면 건너뛴다. 늦게 끝난 옛 CI가 새 버전을 덮어쓰지 않는다.

### 빌드 job에는 권한을 주지 않는다

`pnpm install`과 `next build`는 비밀 값과 AWS 권한이 없는 `build` job에서 돌린다. 의존성 코드가 실행되는 곳에 배포 권한을 두지 않기 위해서다.

무결성은 이렇게 이었다.

- `build` job이 묶음의 sha256을 job 출력으로 낸다.
- `deploy` job이 내려받은 산출물이 그 값과 같은지 확인하고 올린다.
- 서버는 받은 묶음을 그 값으로 다시 확인한 뒤에만 푼다.
- 서버에서 실행하는 스크립트는 빌드 산출물이 아니라 `deploy` job이 체크아웃한 배포 커밋의 파일이다. 빌드 job이 서버 스크립트를 바꿀 수 없다.

### 동시 실행 그룹

GitHub는 같은 concurrency 그룹에 대기 실행을 하나만 둔다. 새 실행이 들어오면 앞의 대기 실행은 취소된다.

`workflow_run`은 PR의 CI가 끝날 때도 깨어난다. 배포 대상이 아닌 이런 실행이 대기 중인 정상 배포를 취소하면 안 된다. 그래서 그룹을 이렇게 나눴다.

- 개발 대상 실행: 개발 그룹
- 운영 대상 실행: 운영 그룹
- 대상이 아닌 실행: 실행마다 다른 그룹(`...-skip-<run_id>`)

개발 배포와 운영 배포는 서로 막지 않고, 같은 대상끼리만 차례로 돈다.

### Next standalone을 환경 변수로 켠다

Next 16은 `output: "standalone"`인 빌드를 `next start`로 띄우면 경고한다. 로컬의 `next dev`와 기존 `next build`, `next start` 흐름을 그대로 두려고, 배포 빌드에서만 환경 변수로 standalone을 켰다. 모노레포라 추적 루트는 저장소 루트로 뒀다.

## 서버에서의 교체

SSM 명령은 root로 시작해 배포용 사용자로 낮춰 실행한다. 서버 스크립트는 순서대로 이렇게 한다.

1. 입력과 배포 폴더 경로 검증
2. 필요한 도구(`node`, `pm2`, `rsync`, `tar`, `curl`, `sha256sum`) 확인
3. 잠금
4. 묶음 sha256 확인 후 풀기
5. 서버 Node 메이저 버전이 빌드한 버전과 같은지 확인
6. 서버 환경 파일 확인
7. 지금 버전 백업(최근 5개)
8. 교체
9. 상태 확인: 새 커밋으로 응답하는지

1번부터 7번까지는 배포 폴더와 실행 중인 앱을 건드리지 않는다. 그 사이에 실패하면 그대로 끝난다.

백업은 "실행 중인 앱이 그 폴더의 커밋으로 상태 확인에 응답할 때"만 만든다. 실패해서 남은 깨진 폴더를 백업해 뒀다가 나중에 그것으로 되돌리는 일을 막으려는 것이다.

### 개발: 한 폴더 재시작

개발 서버는 폴더 하나에 덮어쓰고 PM2를 재시작한다. 새 버전이 상태 확인을 통과하지 못하면 직전 백업으로 되돌린다. 되돌릴 백업이 없거나 되돌리기도 실패하면 앱을 내린다. 깨진 버전이 계속 응답하는 것보다 낫다고 봤다.

### 운영: 두 포트 교대

운영은 끊기지 않게 바꾸고 싶었다. 보통은 PM2 cluster로 프로세스를 여러 개 두고 `reload`하면 된다. 그런데 목업 로그인 세션이 프로세스 메모리에 있다. 프로세스를 상시 2개 두면 요청마다 다른 프로세스로 가서 로그인이 풀린다.

그래서 상시 프로세스는 1개로 두고, 배포할 때만 잠깐 두 개를 띄워 바꾼다.

| 슬롯 | 폴더 | 포트 |
| --- | --- | --- |
| a | `<배포 폴더>.slot-a` | `<포트 A>` |
| b | `<배포 폴더>.slot-b` | `<포트 B>` |

nginx upstream에 두 포트를 모두 적어 둔다.

```nginx
upstream app {
  server 127.0.0.1:<포트 A> max_fails=0;
  server 127.0.0.1:<포트 B> max_fails=0;
}
```

평소에는 한 포트만 열려 있다. 꺼진 포트로 간 요청은 연결이 거부되고, nginx 기본값인 `proxy_next_upstream error timeout`이 다른 포트로 넘긴다. `max_fails=0`이라 이전 연결 실패를 다음 요청의 서버 선택에 반영하지 않는다. 새 슬롯이 연결을 받기 시작하면 바로 요청을 받는다.

이 방식의 좋은 점은 배포마다 nginx를 다시 읽을 필요가 없다는 것이다. 배포 스크립트에 nginx 권한을 주지 않아도 된다.

교대 순서는 이렇다.

1. 지금 살아 있는 슬롯을 확인한다.
2. 쉬는 슬롯을 대상으로 고른다. 대상 포트가 정말 비어 있는지 확인한다.
3. 대상 슬롯에 새 파일을 동기화한다.
4. 새 슬롯을 띄우고 그 포트에서 새 커밋으로 응답하는지 확인한다. PM2 상태가 `online`이고 재시작 횟수가 0인지도 본다.
5. `pm2 save`로 두 앱을 함께 저장한다.
6. 옛 앱을 내리고 다시 저장한다.
7. 살아 있는 슬롯 표시를 바꾼다.

정적 파일에서 하나 걸렸다. Next는 시작할 때 `.next/static` 목록을 한 번 읽는다. 옛 프로세스 폴더에 새 파일을 복사해도 옛 프로세스는 404를 낸다. 두 프로세스가 함께 떠 있는 동안 새 페이지의 정적 파일 요청이 옛 프로세스로 가면 깨진다. `/_next/static/` 위치에만 404도 다른 포트에 다시 묻도록 했다.

```nginx
location /_next/static/ {
  proxy_pass http://app;
  proxy_next_upstream error timeout http_404;
}
```

알고 있는 한계도 있다.

- 두 프로세스가 함께 떠 있는 짧은 구간에는 요청마다 로그인 상태가 달라질 수 있다. 목업 세션이 프로세스마다 다르기 때문이다.
- 배포할 때마다 목업 로그인 세션이 초기화된다.
- 옛 프로세스가 종료 직전에 받은 연결로 이미 보낸 POST는 재전송되지 않아 502가 될 수 있다.

실제 백엔드가 붙어 세션이 프로세스 밖으로 나가면 PM2 cluster와 `reload`를 다시 볼 생각이다.

## 운영 서버는 AMI에서 만들었다

개발 서버가 자리를 잡은 뒤 그 상태로 기반 AMI를 만들고, 운영 인스턴스는 그 AMI로 띄웠다. AMI에는 개발 서버의 값이 들어 있으므로 아래를 바꿨다.

- PM2에 복원된 개발 앱 정리
- 개발 배포 폴더와 작업 흔적 삭제
- 서버 환경 파일의 세션 키를 새 값으로 교체
- nginx 설정을 운영용(두 포트)으로 교체, 원본 검증 값도 새로 발급
- 탄력적 IP, CloudFront 배포, 배포 역할, GitHub environment를 운영용으로 따로 생성

세션 키와 원본 검증 값은 개발과 같은 값을 쓰지 않았다.

여기서 한 번 헷갈린 것이 있다. Session Manager 셸에서 바로 `pm2`를 쓰거나 `sudo pm2`를 쓰면 다른 사용자의 PM2 데몬을 보게 된다. 목록이 비어 보여도 배포용 사용자의 데몬에는 앱이 떠 있을 수 있다. 항상 배포용 사용자로 낮춰서 본다.

```bash
sudo -H -u <배포 사용자> env PATH=/usr/local/bin:/usr/bin:/bin pm2 list
```

## 해 보면서 걸린 것들

- OIDC `sub` 형식이 문서의 흔한 예시와 달랐다. 실제 값을 조회해서 넣어야 한다.
- CloudFront 콘솔의 기본 추천 정책을 그대로 두면 응답이 캐시되거나 프로토콜 헤더가 원본에 가지 않는다.
- `workflow_run`은 기본 브랜치의 워크플로 파일로 돈다. 그래서 environment 브랜치 규칙에 main이 필요했다.
- `sudo`의 `secure_path` 때문에 `node`와 `pm2`를 못 찾을 수 있다. 명령마다 `PATH`를 직접 줬다.
- 셸이 내보내는 `HOSTNAME`을 standalone 서버가 듣기 주소로 쓴다. `127.0.0.1` 상태 확인과 nginx가 닿지 않아서 PM2 환경에서 `HOSTNAME=127.0.0.1`로 고정했다.
- nginx 기본 설정에도 `server_name _`가 있으면 `nginx -t`에서 이름 충돌 경고가 난다. 내 서버 블록이 `default_server`라서 요청은 정상 처리된다.
- Next의 큰 응답 헤더가 nginx 기본 버퍼를 넘으면 502가 난다.

## 지금 상태와 남은 것

- 개발 서버는 dev에 병합하면 자동으로 배포된다. 스위치를 켠 뒤 첫 자동 배포는 CI가 끝난 뒤 4분 남짓 걸렸다.
- 운영 서버는 수동 실행으로 배포해 확인했고, 자동 배포 스위치도 켰다.
- 다만 운영 자동 배포는 아직 한 번도 끝까지 돌지 못했다. 스위치를 켠 뒤 첫 main 병합에서 CI의 승인 검사 하나가 실패해 배포가 건너뛰어졌다. 그 검사는 병합된 PR을 찾아 승인 표시를 확인하는데, dev에서 main으로 가는 병합에서는 PR을 찾지 못했다. 배포 구조가 아니라 CI 검사 쪽을 고쳐야 한다.
- 운영 교대 구간에 200 이외 응답이 얼마나 나오는지는 아직 재지 않았다.

나중에 할 일은 이렇다.

- 도메인이 정해지면 ACM 인증서를 붙이고 공개 주소 변수를 바꿔 재배포한다. 원본 구간 HTTPS도 그때 본다.
- 실제 백엔드가 붙으면 검색 수집 차단 헤더를 운영에서 빼고, 세션 구조에 맞춰 교체 방식을 다시 본다.
- 인스턴스를 늘리면 ALB와 정적 파일 공유를 검토한다.
- 슬롯마다 쌓이는 옛 정적 파일을 정리하는 작업이 필요하다.
- 공개 서버이므로 비용 알림을 걸어 둔다.

## 정리

- 22번 포트를 열지 않고도 배포할 수 있다. OIDC로 역할을 맡고, S3 사전 서명 주소로 묶음을 넘기고, SSM으로 실행한다.
- 배포 역할은 서버의 root 권한과 같다. 그 역할을 누가 맡을 수 있는지가 environment의 브랜치 규칙에 달려 있으므로, 규칙을 역할보다 먼저 만든다.
- 빌드와 배포를 job으로 나누고 sha256으로 잇는다. 의존성 코드가 도는 곳에는 배포 권한을 두지 않는다.
- 인스턴스 한 대에서도 nginx upstream 두 포트로 끊김을 줄인 교체를 만들 수 있다. 배포 때 nginx를 건드리지 않아도 된다.
