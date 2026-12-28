> **English summary (Minyeong Ahn)**
> - **AI callbacks:** the API responds right away and receives the generated resume through a callback.
> - **Race condition:** a pessimistic lock and a status recheck stop the timeout job from overwriting successful results.
> - **Three servers:** Redis Pub/Sub sends each interview question only to the server the user is connected to.
> - **MongoDB:** redesigned chat messages as documents with indexes. Teammates handled the data migration.
> - **React:** resume preview, PDF download and voice recording.

# 개발 기여 내역 (안민영)

- **기여자**: 안민영(Zero) @minzer01
- **역할**: 풀스택 — 이력서·모의면접 백엔드, 담당 기능 화면(React)
- **참여 기간**: 2026.01 ~ 2026.03 (V1 ~ V3)

---

## 기술적 도전

### 🔗 이력서 생성 AI 콜백 연동

**문제 상황**

이력서 생성은 LLM 호출이 끝날 때까지 시간이 오래 걸려, 결과를 기다리는 동안 서버 스레드가 묶이는 문제가 있었습니다.

**해결 방안**

- 생성 요청은 바로 응답하고, AI 서버가 작업을 끝내면 완료 콜백으로 결과를 받도록 연동
- 콜백 엔드포인트 보안 설정 정리, 이력서 버전에 처리 상태(`QUEUED → PROCESSING → SUCCEEDED / FAILED`) 반영
- 목록·조회에는 생성에 성공한 이력서만 노출

**관련 커밋**: [AI 콜백 연동](https://github.com/100-hours-a-week/15-team-service-be/commit/56ae4a3) · [성공한 이력서만 조회](https://github.com/100-hours-a-week/15-team-service-be/commit/0a60913)

---

### 🔒 비관적 락으로 이력서 상태 덮어쓰기 방지

**문제 상황**

기능을 확인하던 중 이력서가 정상 생성됐는데도 간헐적으로 실패로 표시되는 문제를 발견했습니다. 이력서 상태를 바꾸는 로직이 AI 완료 콜백과 타임아웃 처리 두 곳이었고, 두 로직의 실행 시점이 겹치면 늦게 실행된 쪽이 앞의 결과를 덮어썼습니다.

**해결 방안**

- 이력서 버전 상태를 조회·변경할 때 `PESSIMISTIC_WRITE` 락 적용
- 타임아웃 스케줄러는 락을 잡은 뒤 아직 `QUEUED`·`PROCESSING`인 버전만 실패 처리 → 콜백이 먼저 성공으로 바꾼 건은 대상에서 제외

**성과**

- 성공한 이력서가 실패로 덮어써지는 문제가 다시 발생하지 않음
- 이후 이력서 저장소를 MongoDB로 옮기면서 팀에서 원자적 연산 기반 구조로 고도화 ([CONTRIBUTIONS.md](./CONTRIBUTIONS.md) 참고)

**관련 커밋**: [타임아웃 스케줄러 및 비관적 락](https://github.com/100-hours-a-week/15-team-service-be/commit/47a2413)

---

### 📡 모의면접 다중 서버 SSE 타겟 라우팅 (Redis Pub/Sub)

**문제 상황**

부하 분산과 장애 대비를 위해 모의면접 서버를 3대로 운영하자, 사용자의 답변을 받은 서버와 사용자의 SSE 연결이 붙어 있는 서버가 달라 다음 질문이 전달되지 않는 경우가 생겼습니다.

**해결 방안**

- SSE 연결 시 Redis에 `면접 ID → 연결된 서버(instanceId)` 경로를 기록
- 질문 전송 시 같은 서버면 바로 전송하고, 다른 서버면 해당 서버 전용 채널에만 publish (브로드캐스트 대신 타겟 전송)
- 서버 3대 환경에서 질문이 연결된 서버로 정상 전달되는지 확인

**관련 커밋**: [Redis Pub/Sub 적용](https://github.com/100-hours-a-week/15-team-service-be/commit/34846f7)

---

### 🗂️ 채팅 메시지 MongoDB 전환 (코드 구조 변경)

**해결 방안**

- 채팅 메시지를 메시지 단위 문서로 저장하고, 채팅방 ID 필드와 조회 패턴에 맞춘 인덱스 설계
- 엔티티·DTO·레포지토리 구조 변경 및 테스트 설정 추가
- 실제 데이터 이전은 클라우드 담당 팀원이 진행

**관련 커밋**: [chat mongo migration 및 repository 구조 변경](https://github.com/100-hours-a-week/15-team-service-be/commit/7a34609)

---

## 담당 화면 (React)

팀에 프론트엔드 담당이 없어 맡은 기능의 화면을 함께 구현했습니다.

- **이력서 미리보기·PDF 다운로드** — [커밋](https://github.com/100-hours-a-week/15-team-service-fe/commit/4659408)
- **모의면접 답변 음성 녹음·전송** — 녹음이 시작되지 않는 문제를 단계별로 확인해 수정하고, 녹음 시간·데이터가 부족하면 다시 녹음하도록 처리 — [커밋](https://github.com/100-hours-a-week/15-team-service-fe/commit/2769276)

