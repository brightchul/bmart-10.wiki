# GitHub Action을 이용한 지속적 배포(Continuous Deployment)

> 깃헙 액션을 이용한 자동 배포에 대해서 설명합니다.

CI(Continuous Integration) 란?

Build , Test를 실시하는 프로세스를 말하며 통합을 지속적으로 수행하는 것 입니다.

CD(Continuous Delivery or Continuous Deploy) 란?

소프트웨어를 더 빠르게, 더 주기적으로 빌드하고 테스트하고 출시하는 것을 목표로 하는 작업인데요,

즉, 지속적 배포입니다.

이러한 접근은 더 많은 증분 업데이트를 업무 애플리케이션에 적용할 수 있게 함으로써 변경사항의 배포에 대한 비용, 시간, 위험을 줄일 수 있습니다.

## GitHub Action

Github Action은 Github 저장소를 기반으로 소프트웨어 개발 Workflow를 자동화 할 수 있는 도구입니다.

간단하게 말하자면 Github에서 직접 제공하는 CI/CD 도구

Workflow는 Github 저장소에서 발생하는 build, test, package, release, deploy 등 다양한 이벤트를 기반으로 직접 원하는 Workflow를 만들 수 있다. (yml파일로)

Workflow는 Runners라고 불리는 Github에서 호스팅 하는 머신의 Linux, macOS, Windows 환경 그리고 컨테이너에서 실행할 수 있다.

즉 깃헙에서 제공하는 인스턴스의 가상머신에서 실행하는 과정입니다.

물론 Runners를 사용자 호스팅 환경에서 직접 구동시킬 수도 있습니다.

## workflow

Workflow는 저장소마다 최대 20개까지 등록할 수 있습니다.

그리고 Workflow 안에 존재하는 Job이라는 단위마다 최대 6시간 동안 실행될 수 있고, 초과하게 되면 자동으로 중지된다.

workflow의 구성은 다음과 같습니다.

- 어떤 이벤트가 발생했을 때 실행될 수 있다.
- 최소 1개 이상의 Job을 정의해야 한다.
- Job 안에는 여러 Step을 정의할 수 있다.
- Step 안에는 단순한 커맨드 실행이나 Action을 지정할 수 있다.
- Action은 저장소에 직접 작성한 것을 사용하거나 Github 마켓플레이스에 공유된 Action을 사용할 수 있다.

다음 예를 살펴볼까요?

```yml
name: Greet Everyone
# 이 Workflow는 저장소에 Push가 되면 실행 되도록 한다
on: [push]

jobs:
  # Job ID: 문자와 -(대시), _(언더바)로 구성된 Job 고유 식별자
  build:
    # Job 이름
    name: Greeting
    # 이 Job은 리눅스에서 실행된다
    runs-on: ubuntu-latest
    steps:
      # 이 Step은 Github이 제공하는 `hello-world-javascript-action` Action을 사용한다
      - name: Hello world
        uses: actions/hello-world-javascript-action@v1
        with:
          who-to-greet: "Mona the Octocat"
        id: hello
      # 이 Step은 이전 Step에서 나온 출력을 사용한다
      - name: Echo the greeting's time
        run: echo 'The time was ${{ steps.hello.outputs.time }}.'
```

## 자동배포의 과정

저희는 workflow를 다음과 같이 구성했습니다.

1. release branch가 업데이트 되었을 때
2. ssh로 배포 서버 인스턴스에 접속합니다.
3. 접속 후에 직접 bash 명령어를 통해 배포합니다.
4. 인스턴스에 있는 repository에서 release 브랜치의 내용을 Pull 합니다.
5. frontend & backend 각 폴더에서 npm install을 합니다.
6. frontend 폴더의 내용을 build 하고 (리액트 빌드)
7. pm2로 실행한 backend서버를 끄고
8. 다시 backend 서버를 실행합니다.

ssh 접속을 위해서 appleboy/ssh-action@master 액션을 사용했습니다.

[깃헙 링크](https://github.com/appleboy/ssh-action)

실제 코드는 다음과 같습니다.

```yml
name: Deploy Project to Amazon EC2

on:
  push:
    branches:
      - release

jobs:
  deploy:
    name: DEPLOY
    runs-on: ubuntu-18.04

    steps:
      - uses: actions/checkout@v2
      - name: stop server via ssh and build
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            # 배포 스크립트 내용
```

여기서 secrets로 관리되는 내용들은 GitHub 저장소 settings의 Secrets 탭에서 추가 가능합니다.

각각의 Secrets는 key & value로 이루어진 쌍입니다.

SSH_PRIVATE_KEY 에는 EC2 인스턴스의 pem 파일의 내용을 넣어주세요

## S3를 이용한 과정

[참고 글](https://velog.io/@loakick/Github-Action-AWS-S3%EC%97%90-React-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)

아마존 S3에서 정적 파일을 이용해 배포를 할 수 도 있습니다.

리액트로 빌드하면 정적파일들이 생성되는데, 이를 S3에 올려 배포하는 방식입니다.

순서는 다음과 같습니다.

1. frontend에서 build를 수행하고
2. awscli 명령을 이용해서 S3에 배포합니다.

자바 프로젝트의 경우는 jar파일을 만들고 awscli를 이용해 S3에 올린 뒤에 사용하기도 합니다.
