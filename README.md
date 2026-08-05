# AgentCore Workshop - IT Incident Response Agent
본 워크샵은 AWSLAB의 Sample Project인 IT Incident Response Agent(https://github.com/awslabs/agentcore-samples/tree/main/02-use-cases/02-workflow-automation-agents/it-incident-response-agent) 기반으로 진행하는 Hands On Workshop 입니다. 
워크샵을 통해 AgentCore/Strands SDK 를 기반으로 원하는 Agent를 어떻게 개발할 수 있을지 살펴봅니다. 


# 환경 준비하기

## 프로젝트 코드 Clone

```

git clone https://github.com/awslabs/agentcore-samples/tree/main/02-use-cases/02-workflow-automation-agents/it-incident-response-agent


```


## 프로젝트 배포

1. 환경 설정 파일을 작성 합니다. 
```

cp .env.example .env

nano .env

```
설정 내 아래 변수를 수정합니다. Workshop 수행중인 AWS Account ID 를 입력 합니다. 
```

CDK_DEFAULT_ACCOUNT=xxxxx

```

2. agentcore CLI 패키지 설치
프로젝트의 빠른 배포를 위해 CDK 기반의 agentcore CLI 를 설치 합니다.

```
cd agentcore/cdk && npm install

npm install -g @aws/agentcore

cd ../..

```

3. 패키지 배포

```

./scripts/deploy.sh

```


