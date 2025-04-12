Welcome to the goforawalk_server wiki!

```mermaid
flowchart LR
%% 스타일 정의 - 배경색 제거하고 테두리만 유지
classDef developer stroke:#01579b,stroke-width:2px
classDef jenkins stroke:#f57f17,stroke-width:2px
classDef gcp stroke:#2e7d32,stroke-width:2px
classDef lb stroke:#6a1b9a,stroke-width:2px
classDef storage stroke:#2e7d32,stroke-width:2px
classDef appengine stroke:#0d47a1,stroke-width:2px
classDef sql stroke:#e65100,stroke-width:2px
classDef user stroke:#424242,stroke-width:2px

%% 노드 정의
User["👥 사용자"]
Developer["👨‍💻 개발자"]
Jenkins["🚀 로컬 Jenkins<br>(CI/CD 서버)"]


%% GCP 인프라 서브그래프
subgraph GCP["Google Cloud Platform"]
direction TB
  subgraph NetworkServices["네트워크 서비스"]
    LB["☁️ Cloud Load Balancer"]
    CDN["🌐 Cloud CDN"]
  end
  
  subgraph Storage["스토리지"]
    CS["📦 Cloud Storage<br>(이미지 저장)"]
  end
  
  subgraph Compute["컴퓨팅"]
    AppEngine["🍃 App Server<br>(GCP Compute Engine)"]
  end
  
  subgraph Database["데이터베이스"]
    SQL["💾 Cloud SQL"]
  end
end

%% 연결 관계
User -->|요청| LB

LB -->|API 요청| AppEngine
LB -->|정적 콘텐츠 요청| CDN
CDN -->|캐싱된 콘텐츠| CS
AppEngine -->|데이터 저장/조회| SQL
AppEngine -->|이미지 저장| CS
Developer -->|배포 트리거 실행| Jenkins
Jenkins -->|🚀 자동/무중단 배포| AppEngine

%% 클래스 적용
class Developer developer
class Jenkins jenkins
class LB,CDN lb
class CS storage
class AppEngine appengine
class SQL sql
class User user
class GCP,NetworkServices,Storage,Compute,Database gcp
```