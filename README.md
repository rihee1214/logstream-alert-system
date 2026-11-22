# 📊 Distributed Centralized Logging & Monitoring Platform

> 여러 서비스의 로그와 메트릭을 한곳에서 살펴보고 이상 징후가 생기면 알림을 받는 도구를 구상했습니다. Kafka에서 로그를 읽어 PostgreSQL에 저장하는 수집기까지 구현했습니다.

## 개발을 멈춘 이유

실제로 로그를 수집할 대상을 정하지 못했습니다. 어느 서비스의 어떤 상황을 살펴볼지 분명하지 않으니, 어떤 데이터를 모으고 어떻게 처리할지 정할 기준이 없었습니다. 그 상태에서는 실제 용도에 맞춰 DB에 무엇을 어떤 형태로 저장할지, 조회 화면에서 무엇을 어떻게 보여줄지도 계획하기 어려워 개발을 멈췄습니다.

---

## 🎯 프로그램 목적

1. **표준화된 로그 수집**
   - Biz Component(라이브러리/정책)를 통해 각 서비스가 동일 포맷으로 로그를 생성
   - Interceptor, MDC 전파, 필터링 규칙 등 사전 처리 내장

2. **유연한 데이터 수집 경로**
   - Fluent Bit + Lua 스크립트를 통한 컨테이너 로그 수집 및 전처리

3. **안정적인 중앙 저장소**
   - 메시지 브로커(Kafka)와 영속 저장소(PostgreSQL 기본)
   - 메시지 키 일원화(LogMessageKeyGenerator)로 중복 방지

4. **운영 가시성 확보**
   - 메트릭 수집(Prometheus)과 대시보드(Monitoring Service)로 실시간 상태 확인
   - 로그 검색·조회 인터페이스 제공

5. **능동적인 알림 체계**
   - 규칙 기반 Alerting Service를 통해 이상 징후를 Slack/Email 등으로 즉시 전달

---

## 🛠 기술 스택

| 영역         | 사용 기술                                    | 설명                              |
|------------|------------------------------------------|---------------------------------|
| Language   | Java 21                                  | 최신 LTS 버전의 JVM                  |
| Framework  | Spring Boot 3.4.x                        | REST API, Kafka Consumer, 설정 관리 |
| Messaging  | Apache Kafka                             | 로그 전달용 메시지 브로커                  |
| Database   | PostgreSQL                               | 로그 영속 저장소                       |
| Build Tool | Gradle (Groovy DSL)                      | 멀티 모듈 빌드 관리                     |
| Monitoring | Spring Boot Actuator, Prometheus (기본 설정) | 헬스 체크 및 기본 지표 수집                |
| Deployment | Docker Compose                           | 로컬 개발 및 테스트 환경 구성               |

---

## 🛠 사용 도구

| 영역                   | 사용 도구         | 도구 설명                                            |
|----------------------|---------------|--------------------------------------------------|
| JDK                  | OpenJDK 21    | 컨테이너 환경을 고려해 최신 LTS 버전인 Java 21 사용               |
| IDE                  | IntelliJ IDEA | 복잡한 멀티 모듈 구조를 효율적으로 관리하기 위한 통합 개발 환경             |
| Documents Management | Obsidian      | 구조적 문서화를 중시하여, 작성·탐색·관리가 용이한 Obsidian으로 문서 관리 수행 |

---


## 🏗 현재 아키텍처 구성도

![Logging Service Architecture](./docs/01.%20architecture/MsaLogHandleProjects.drawio.svg)


---

## 📦 모듈 구성 개요

| 모듈                             | 역할                        | 상태        |
|--------------------------------|---------------------------|-----------|
| **로그 수집기 (Logging Collector)** | Biz 서비스 로그를 표준 포맷으로 수집·저장 | MVP 구현 완료 |
| **모니터링 (Monitoring)**          | 서비스 및 로그 상태를 실시간으로 관찰·시각화 | 구상 단계     |
| **알림 (Alerting)**              | 규칙 기반으로 이상 징후를 감지·전파      | 구상 단계     |

---

## 1️⃣ 로그 수집기 (Logging Collector)

### 구성 요소
- **Biz Component**  
  Biz 서비스에서 로그를 생성·전송하기 위한 라이브러리/정책 모듈(framework).  
  Interceptor, MDC 전파, 필드 필터링 규칙 등을 포함.
- **Fluent Bit**  
  컨테이너 로그 수집기. 필요 시 Lua 스크립트를 통해 전처리 수행.
- **Kafka**  
  데이터 전송을 위한 메시지 브로커. (버퍼)
- **Logging Service**  
  Collector → Validator → Transformer → Persistence 구조의 파이프라인을 통해 로그를 가공·저장.
  `LogMessageKeyGenerator`를 이용해 메시지 중복 방지.
- **PostgreSQL**  
  영속 저장소.

### 동작 흐름
1. Biz Component가 지정된 포맷의 로그를 출력
2. Fluent Bit이 로그를 수집하고 Kafka로 전달
3. Logging Service가 Kafka 메시지를 받아 파이프라인 처리
4. 가공된 로그를 PostgreSQL에 저장

---

## 2️⃣ 모니터링 (Monitoring) *(구상 단계)*

서비스 상태와 수집된 로그를 살펴볼 수 있는 대시보드를 구상했습니다.

---

## 3️⃣ 알림 (Alerting) *(구상 단계)*

정해 둔 규칙에 해당하는 로그가 들어오면 Slack이나 이메일로 알림을 보내는 기능을 구상했습니다.

---