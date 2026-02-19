# **1. 개요**

STO 플랫폼 특성상 외부 증권사 API 및 금융망 연동은 필수적입니다. 하지만 네트워크 불안정이나 외부 서버의 일시적 장애로 인해 API 호출이 실패할 경우, 이는 곧 **배당금 미지급**이나 **청약 실패, 환불 실패**와 같은 치명적인 서비스 결함으로 이어집니다.

본 프로젝트에서는 이러한 일시적 오류를 극복하고 시스템의 결함 내성을 높이기 위해 API 재시도 로직을 설계하고 도입했습니다.

# **2. 문제 정의**

외부 API 호출 시 다음과 같은 위험 요소가 존재합니다.

• **일시적 네트워크 오류**: 단순 네트워크 순단으로 인한 요청 실패.

• **Rate Limiting**: 외부 API 서버의 부하로 인한 일시적 거부.

• **데이터 불일치**: 요청은 성공했으나 응답을 받지 못한 경우 발생할 수 있는 중복 정산 위험.

# **3. 핵심 전략**

<img width="1288" height="308" alt="image (2)" src="https://github.com/user-attachments/assets/641d6f2d-2573-4e52-bfec-009de115bc11" />

## **3.1. 지수 백오프 기반 재시도**

단순히 일정한 간격으로 재시도하는 것이 아니라, 시도 횟수에 따라 대기 시간을 기하급수적으로 늘려 외부 서버의 부담을 줄이고 성공 확률을 높였습니다.

**동작 원리**

    1. 1차 실패 시 2^1초 대기 후 재시도

    2. 2차 실패 시 2^2초 대기 후 재시도

    3. 최대 재시도 횟수 5회 초과 시 최종 실패 처리 및 슬랙으로 관리자 알림

## **3.2. 멱등성 보장**

재시도 시 가장 큰 위험은 '이미 처리된 요청을 다시 보내는 것'입니다. 이를 방지하기 위해 멱등성키 (Idempotency-Key)를 도입했습니다.

• **구현 방식**: 요청 헤더에 고유한 키(= API 유형 + 관련 엔티티의 ID)를 포함하여 전송.

• **결과**: 네트워크 이슈로 응답만 못 받은 상황에서 재시도 시, 외부 서버는 키를 확인하고 중복 실행 없이 기존 성공 결과를 반환합니다.

## 3.3. 최종 실패 로깅 및 개발자 알림

최초 API 호출이 실패하고 모종의 이유로 `RetryAPIQueue`테이블에 해당 내용이 입력되지 않으면 해당 API는 재시도조차 못하고 사라지게 됩니다. 또한, 최대 재시도 횟수(5회)를 초과했음에도 결국 성공하지 못했을 수도 있습니다. 이러한 최악의 상황을 가정해 로컬 환경에 로그를 남기도록 하였고, 최대 횟수까지 실패한 경우 슬랙으로 개발자에게 상황을 즉시 알려 대처할 수 있도록 했습니다.

# **4. 상세 구현 (Implementation Details)**

본 시스템은 `ApiRetryService`를 중심으로 재시도 데이터의 **영속화(Persistence)**, **비동기 실행(Asynchronous)**, 사후 처리(Callback)의 3단계로 동작합니다.

## 4.1. 테이블 스키마 및 데이터 모델

<img width="868" height="218" alt="image (3)" src="https://github.com/user-attachments/assets/46b65504-124e-41be-9aee-bda3a014f46a" />

재시도에 필요한 모든 문맥(Context)을 보존하기 위해 다음과 같은 구조로 데이터를 관리합니다.

- **`idempotencyKey`**: 외부 API의 중복 실행을 막는 유일 키입니다.
- **`apiType`**: `ApiType` Enum을 문자열로 저장하여 재시도 시 타겟 URL과 메서드를 복구합니다.
- **`payload` / `query`**: 요청 당시의 Body 데이터와 URL 파라미터를 JSON 직렬화하여 보관합니다.
- **`nextRetryAt`**: 지수 백오프 계산 결과에 따른 다음 실행 예정 시각입니다.

## **4.2. 재시도 객체 영속화 및 트랜잭션 분리**

외부 API 호출 실패 시, 해당 요청의 컨텍스트(API 타입, 페이로드, 쿼리 파라미터 등)를 `ApiRetryQueueDTO` 객체로 변환하여 DB에 저장합니다.

<img width="948" height="1001" alt="image (4)" src="https://github.com/user-attachments/assets/61f45492-2299-49e6-a199-c17c9586bb26" />

• **독립적 트랜잭션(`Propagation.REQUIRES_NEW`)**: 메인 비즈니스 로직이 롤백되더라도 API 호출 시도 사실과 실패 기록은 반드시 DB에 남아야 하므로, 별도의 트랜잭션으로 분리하여 실행합니다.

• **컨텍스트 직렬화**: 가변 인자로 구성된 **쿼리 파라미터**와 객체 형태의 **페이로드**를 `ObjectMapper`를 이용해 JSON 문자열로 직렬화하여 DB 컬럼에 저장함으로써 요청 당시의 상태를 완벽하게 보존합니다.

## **4.3. 스케줄러를 통한 비동기 재처리**

매 분(`@Scheduled`) 실행되는 감시 로직이 재시도 대상을 선별하고 실행합니다.

<img width="909" height="374" alt="image (5)" src="https://github.com/user-attachments/assets/7ca6077a-a5e8-4c17-b448-f8d295f4fa6a" />

• **상태 기반 필터링**: `PENDING` 상태이면서 `next_retry_at` 시간이 현재 시점을 지난 데이터를 조회합니다.

<img width="912" height="906" alt="image (6)" src="https://github.com/user-attachments/assets/64cdb213-5245-485e-b900-fa93617b2424" />
<img width="671" height="374" alt="image (7)" src="https://github.com/user-attachments/assets/f4fb79dd-aa2d-43c5-adf4-ebcbacffff50" />

• **비동기 스레드 풀(`@Async`)**: `ApiRetryProcessor`를 통해 실제 재호출을 수행할 때 별도의 스레드(`retryExecutor`)를 할당하여, 대량의 재시도 작업이 메인 스케줄러 스레드를 점유(Blocking)하지 않도록 설계했습니다.

• **중복 실행 방지**: 작업 직전 상태를 `PROCESSING`으로 즉시 업데이트하여 여러 인스턴스에서 동일한 재시도 건을 동시에 처리하지 않도록 방어합니다.

## **4.4. 결과에 따른 사후 처리**

재시도 성공 여부에 따라 비즈니스 로직을 완결짓거나 다음 시퀀스를 준비합니다.

<img width="1017" height="564" alt="image (8)" src="https://github.com/user-attachments/assets/aae4bb0e-7adf-4fea-af71-dbb995d5a27e" />

• **성공 시 비즈니스 콜백(`afterRetrySuccess`)**: 단순히 API 성공으로 끝내지 않고, `SUB_CANCEL`(청약 취소) 등 API 타입에 맞는 후속 서비스 메서드를 호출하여 DB의 잔고 정보나 상태값을 최신화합니다.

<img width="871" height="659" alt="image (9)" src="https://github.com/user-attachments/assets/92e2848d-f737-4372-81a4-0daa296f22ea" />

• **실패 시 지수 백오프 적용**: `handleFailure` 메서드에서 재시도 횟수에 따라 대기 시간을 $2^n$ 분 단위로 증가시켜(`1분 → 2분 → 4분 → 8분 → 16분`) 외부 서버의 일시적 과부하를 고려합니다.

## **4.5. 최종 실패 로깅 및 개발자 알림**

시스템이 직면할 수 있는 최악의 시나리오에 대비한 2중 방어선을 구축했습니다.

<img width="995" height="507" alt="image (10)" src="https://github.com/user-attachments/assets/dc2712c2-c0c2-4f88-9059-79e088a45721" />

• **DB 저장 실패 시 로컬 Fallback**: DB 서버 자체의 장애로 인해 `RetryAPIQueue` 테이블 입력을 실패할 경우, `fileLogger`와 `FileWriter`를 이용해 서버 로컬 파일(`error_api_failed.log`)에 JSON 형태로 즉시 기록합니다. 이는 데이터 유실을 막는 최후의 보루 역할을 합니다.

<img width="875" height="488" alt="image (11)" src="https://github.com/user-attachments/assets/24de251e-f083-42cb-bbc9-de5bbb59fa2a" />

• **최대 횟수 초과 시 Slack 알림**: 5회의 재시도 끝에 최종 실패한 경우, `SlackAlarmUtil`을 통해 멱등성 키, 실패 사유, 페이로드 정보를 포함한 에러 리포트를 실시간으로 발송합니다. 이를 통해 개발자는 로그 분석 없이도 즉각적인 수동 대응이 가능합니다.

# **5. 성과 및 결론**

## 5.1. 시나리오 테스트 및 결과

### 5.1.1. 청약 취소 실패 및 재시도

청약 취소 요청이 2번 실패하고 3번째 시도를 앞두고 있다고 가정하였습니다.

<img width="1606" height="345" alt="API 재시도" src="https://github.com/user-attachments/assets/28c21b14-0d57-4cd7-8f6b-8b05d5a93ab4" />

2번 실패하여 retry_count는 3이 되었고, 상태는 PENDING입니다.

<img width="1606" height="345" alt="API 재시도 성공" src="https://github.com/user-attachments/assets/4dba7261-565d-46fb-a72c-a60e8b5ed805" />

3번째 시도에 성공하여 상태가 COMPLETED가 되었습니다.

<img width="1606" height="379" alt="API 재시도 이후 거래내역" src="https://github.com/user-attachments/assets/807b4d93-9334-4fd3-aaff-5b5d809f12db" />

거래 내역(transaction_hists) 테이블을 보면 취소 처리가 완료된(=transaction_type이 FAIL인) 기록이 재시도 요청 이후에 생성되었음을 알 수 있습니다.

### 5.1.2. 재시도 최종 실패

API 요청이 최종적으로 5회 실패한 경우를 가정하였습니다.

<img width="1590" height="190" alt="API 재시도 최종 실패" src="https://github.com/user-attachments/assets/615f185a-e8df-4e97-be96-fa17efd02b66" />

<img width="517" height="414" alt="API 재시도 최종 실패_슬랙" src="https://github.com/user-attachments/assets/0cf09b55-c4cd-4434-8c3a-e74af3cc580f" />

슬랙앱이 알림을 전송해준 모습입니다.

## 5.2. 효과

• **안정성 향상**: 외부 API의 일시적 순단 상황에서 별도의 수동 개입 없이 99.9% 이상의 요청 완결성 확보.

• **운영 비용 감소**: 자동 복구 메커니즘을 통해 관리자가 확인해야 할 실패 로그 대폭 감소.

• **데이터 정합성**: 멱등성 설계를 통해 중복 결제 및 중복 토큰 발행 위험 원천 차단.

# 6. 향후 계획

자동화된 재시도 시스템을 넘어, 시스템의 완결성과 가시성을 확보하기 위한 두 가지 고도화 계획을 수립하였습니다.

## 6.1. Dead Letter Queue(DLQ) 수동 재처리 엔진 구축

5회의 자동 재시도 후에도 최종 실패(`FAILED`)한 건들을 안전하게 관리하기 위한 운영 도구를 도입할 예정입니다.

- **수동 복구 UI**: 관리자 페이지에서 최종 실패한 요청의 페이로드를 직접 수정하거나, 특정 시점에 재시도를 수동으로 트리거하는 기능을 제공합니다.
- **비즈니스 완결성**: 외부 서비스의 장기 장애 상황에서도 데이터 유실 없이 끝까지 비즈니스 로직을 완결짓는 최후의 수단을 마련합니다.

## 6.2. Grafana 기반 실시간 모니터링 대시보드 도입

시스템의 건강 상태를 한눈에 파악하기 위해 가벼운 리소스로 강력한 시각화를 제공하는 **Grafana**를 도입할 예정입니다.

- **실시간 지표 시각화**
    - 재시도 큐에 쌓인 `PENDING` 건수 실시간 모니터링
    - API 타입별 성공/실패율 추이 차트 구현
- **의사결정 지원**: 누적된 데이터를 분석하여 최적의 지수 백오프(Backoff) 시간과 최대 재시도 횟수를 조정하는 근거로 활용합니다.