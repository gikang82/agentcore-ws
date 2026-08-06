# AgentCore Workshop - IT Incident Response Agent
본 워크샵은 AWSLAB의 Sample Project인 IT Incident Response Agent(https://github.com/awslabs/agentcore-samples/tree/main/02-use-cases/02-workflow-automation-agents/it-incident-response-agent) 기반으로 진행하는 Hands On Workshop 입니다. 
워크샵을 통해 AgentCore/Strands SDK 를 기반으로 원하는 Agent를 어떻게 개발할 수 있을지 살펴봅니다. 


# 환경 준비하기

## 프로젝트 코드 Clone

```
git clone https://github.com/awslabs/agentcore-samples.git

```


## 프로젝트 배포

0. 프로젝트 폴더로 이동

```
cd agentcore-samples/02-use-cases/02-workflow-automation-agents/it-incident-response-agent/
```

2. 환경 설정 파일을 작성 합니다. 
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

agentcore config disableDependencyManagement true

```

3. 패키지 배포

```
npm run build

export CDK_DEFAULT_ACCOUNT=xxxxxx
export AWS_REGION=us-west-2
envsubst < agentcore/aws-targets.json.template > agentcore/aws-targets.json
cat agentcore/aws-targets.json
```

```
# 부트스트랩
cd agentcore/cdk
npx cdk bootstrap aws://{AccountID}/us-west-2 --bootstrap-kms-key-id AWS_MANAGED_KEY

# 배포
cd ../../
./scripts/deploy.sh


```

# Incident Agent 실행해보기




## 테스트 실행 후 로그 확인하기
테스트 스크립트를 통해 정상 동작 여부를 확인해봅니다. 

```
./scripts/publish_ticket.sh
```
이제 AgentCore Observability 를 통해 결과를 확인 합니다. 


## Trouble Shooting

문제의 원인을 해결 하기 위해 아래의 Policy를 추가 합니다. 
```

aws iam put-role-policy --role-name AgentCore-ITIncidentAgent-ApplicationAgentITInciden-bXLSxOFM98H0 --policy-name AgentCoreMemoryAccess --policy-document '{ 
       "Version": "2012-10-17", 
       "Statement": [{ 
         "Effect": "Allow", 
         "Action": [ 
           "bedrock-agentcore:RetrieveMemoryRecords", 
           "bedrock-agentcore:CreateMemoryRecord", 
           "bedrock-agentcore:DeleteMemoryRecords", 
           "bedrock-agentcore:SearchMemoryRecords" 
         ], 
         "Resource": "*" 
         },
          { 
           "Effect": "Allow", 
           "Action": [ 
             "aws-marketplace:ViewSubscriptions", 
             "aws-marketplace:Subscribe" 
           ], 
           "Resource": "*" 
         }, 
         { 
           "Effect": "Allow", 
           "Action": [ 
             "bedrock:InvokeModel", 
             "bedrock:InvokeModelWithResponseStream" 
           ], 
           "Resource": "*" 
         } 
      ] 
     }' --region us-west-2 
 
```
Polish 추가 후 다시 테스트를 수행합니다. 
```
./scripts/publish_ticket.sh
```

# 구성 살펴보기
구축된 AgentCore Runtime/Gateway/Memory/Policy/Observability를 확인 합니다. 










