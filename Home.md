# 두콩(DOCONG)
<img width="1000" alt="image" src="https://user-images.githubusercontent.com/44612896/161991250-2d06877d-f4d6-4911-9c94-7ea4c364bc72.png">
<br/>
<br/>

**웹 기반 Pomodoro Timer 및 집중 시간 분석 서비스**
> 여러분은 집중을 잘하고 계신가요?<br/>
>
> `얼마나 프로젝트에 집중했는지`, `어떤 분야에 내가 시간을 투자했는지` 궁금한 적이 있지 않으신가요? <br/>
> 
> 할 일을 생성하고 타이머 사용해 최대한 집중력을 발휘해 보세요! <br/>
>
> 콩을 모아서 여러분의 시간을 분석해보세요!
<br/>

## 프로젝트 목차
- [두콩(DOCONG)](#두콩DOCONG)
  - [프로젝트 목차](#프로젝트-목차)
  - [1️⃣ 프로젝트 소개](#1️⃣-프로젝트-소개)
    - [📋 기술 스택](#-기술-스택)
  - [2️⃣ 프로젝트 파일 구조](#2️⃣-프로젝트-파일-구조)
    - [Backend](#backend)
    - [Frontend](#frontend)
  - [4️⃣ 프로젝트 결과](#4️⃣-프로젝트-결과)
<br/>

## 1️⃣ 프로젝트 소개
1. 일정 : 2021-02-12 ~ 2021-04-07 (총 7주)
2. 인원 (총 5인)
    - [이정음](https://github.com/jeongum) : 팀장, Backend,  Machine Learning
    - [김영훈](https://github.com/HoonyCode) : Backend, Infra
    - [유혜승](https://github.com/hazel-u) : Backend, Frontend
    - [이재희](https://github.com/Hui-Story) : Frontend
    - [이남수]() : Backend, Infra
    - [하현서](https://github.com/hyunse0) : Backend, Machine Learning
<br/>

### 📋 기술 스택
| 역할         | Tool                                                         |
| ------------ | ------------------------------------------------------------ |
| 이슈관리     | Jira                                                         |
| 형상관리     | Gitlab                                                       |
| 커뮤니케이션 | Mattermost, Notion, Slack                                    |
| 디자인       | Figma                                                        |
| 개발 환경    | - OS : Windows 10<br/>- DB : MariaDB 10.7.3<br/>- Server : AWS EC2, Ubuntu 20.04 LTS, Docker 20.10.14, Nginx 1.18.0, Jenkins 2.303.2 |
| Backend      | - Java JDK 11<br/>- SpringBoot 2.6.4, Spring JPA, Spring Security<br/>- Lombok 1.18.20, Swagger 2.9.2, Jwt 3.18.2 |
| Frontend     | - HTML5, Node-Sass 7.0.1, TypeScript 4.6.2<br/>- React 17.0.2, React-Redux 7.2.6, Node.js 16.14.0, Yarn 1.22.17<br/>- Redux-Saga 1.1.3, React-router-dom 6.2.2, Styled-components 5.3.3, Material-UI 5.5.0, React-Apexcharts 1.4.0 |
| Machine Learning | - Pandas<br/>- Scikit-learn                              |
| IDE          | - Intellij 21.3.2<br/>- Visual Studio Code 1.65.2<br/>- HeidiSQL             |
<br/>

## 2️⃣ 프로젝트 파일 구조
### Backend
```
backend/docong/src
├── main
│   ├── java
│   │   └── com
│   │       └── b5f1
│   │           └── docong
│   │               ├── DocongApplication.java
│   │               ├── aop
│   │               ├── api
│   │               │   ├── controller
│   │               │   │   └── ...
│   │               │   ├── dto
│   │               │   │   ├── request
│   │               │   │   │   └── ...
│   │               │   │   └── response
│   │               │   │       └── ...
│   │               │   ├── exception
│   │               │   │   ├── CustomException.java
│   │               │   │   ├── ErrorCode.java
│   │               │   │   ├── handler
│   │               │   │   │   └── ...
│   │               │   │   ├── model
│   │               │   │   │   └── ...
│   │               │   │   └── sender
│   │               │   │       └── ...
│   │               │   ├── resolver
│   │               │   │   └── ...
│   │               │   └── service
│   │               │       └── ...
│   │               ├── config
│   │               │   ├── ...
│   │               │   ├── auth
│   │               │   │   └── ...
│   │               │   ├── jwt
│   │               │   │   └── ...
│   │               │   └── oauth
│   │               │       └── provider
│   │               │           └── ...
│   │               ├── core
│   │               │   ├── domain
│   │               │   │   ├── BaseEntity.java
│   │               │   │   ├── group
│   │               │   │   │   └── ...
│   │               │   │   ├── mattermost
│   │               │   │   │   └── MattermostProperties.java
│   │               │   │   ├── pomodoro
│   │               │   │   │   └── ...
│   │               │   │   ├── todo
│   │               │   │   │   └── ...
│   │               │   │   └── user
│   │               │   │       └── ...
│   │               │   ├── queryrepository
│   │               │   │   └── ...
│   │               │   └── repository
│   │               │       └── ...
│   │               └── security
│   │                   └── jwt
│   │                       └── fill.txt
│   └── resources
│       ├── application-aws.yml
│       ├── application-local.yml
│       └── application.yml
└── test
    ├── java
    │   └── com
    │       └── b5f1
    │           └── docong
    │               ├── DocongApplicationTests.java
    │               └── api
    │                   ├── controller
    │                   │   └── ...
    │                   ├── dto
    │                   └── service
    │                       └── ...
    └── resources
        └── application.yml
```

### Frontend
```
frontend/docong/src
├── @types
│   ├── apexcharts.d.ts
│   └── index.d.ts
├── App.test.js
├── App.tsx
├── api
│   └── ...
├── components
│   ├── auth
│   │   └── ...
│   ├── group
│   │   └── ...
│   └── user
│       └── ...
├── containers
│   ├── NavBarContainer.tsx
│   ├── auth
│   │   └── ...
│   ├── group
│   │   └── ...
│   └── user
│       └── ...
├── hooks
│   └── user
│       └── ...
├── index.scss
├── index.tsx
├── lib
│   └── ...
├── logo.svg
├── modules
│   ├── group
│   │   └── ...
│   ├── groupTodo
│   │   └── ...
│   ├── index.ts
│   ├── todo
│   │   └── ...
│   └── user
│       └── ...
├── pages
│   ├── NavBarPage.tsx
│   ├── auth
│   │   └── ...
│   ├── group
│   │   └── ...
│   └── user
│       └── ...
├── reportWebVitals.ts
├── serviceWorkerRegistration.js
└── setupTests.ts
```
<br>

## 4️⃣ 프로젝트 결과
🥉삼성 청년 SW 아카데미 삼성전자 MX사업부 연계 프로젝트 3등🥉