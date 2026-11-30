# Exam Builder V2 — Set 2 수정 및 검증

## 실제 입력과 유지 조건

- Set 1: /Users/shinwon/Downloads/Big_Data_Chapter2_Quiz_Timer.html
- Set 2: /Users/shinwon/Downloads/Big_Data_Chapter2_Quiz_Set2_Timer.html
- 강의자료: /Users/shinwon/yonsei/2026 3-2/빅데이터/Chapter 2 updated.pdf (43페이지)
- 사용자가 새로 제공한 PDF를 기준으로 검증했다. 이전 요청의 updated(3).pdf와 동일한 파일인지는 확인할 수 없다.
- 10문항, 객관식 5문항(각 5지선다·단일정답), 영어 용어 주관식 5문항, 하2·중5·상3을 유지했다.
- 수정 범위는 const Q 배열 내용뿐이다. 배열 앞뒤의 모든 문자와 HTML/CSS/기능 JavaScript가 동일하다. 원본은 변경하지 않았다.
- PDF 안의 문구는 출제 근거로만 사용했다.

## 중복 판단 기준

정답을 선택하거나 산출하기 위해 필요한 핵심 지식·판단이 같으면 중복이다. 같은 슬라이드·제품·분야가 등장한다는 사실만으로 중복으로 보지는 않는다. 반대로 표현·문항 유형만 바꾼 동일 개념은 중복이다. 오답 선지나 해설에 주변 개념이 등장하는 것과 실제 평가 개념을 구분했다.

## Set 1의 전체 핵심 평가 개념

| 번호 | 핵심 평가 개념 |
|---|---|
| 1 | Hadoop Map→Shuffle→Reduce 흐름 및 NameNode/DataNode 역할 |
| 2 | Master-Slave와 Peer-to-peer 복제 모델의 읽기·쓰기 구조 |
| 3 | 가용성 비율과 연간 downtime 예산의 대응 |
| 4 | 포화된 Load Balancer와 재시도 부하에 대한 장애 대응 |
| 5 | RDBMS·Document·Graph의 워크로드별 선택 |
| 6 | Failover의 장애 시 예비 노드 전환 |
| 7 | 클러스터 구성 서버인 Node 명칭 |
| 8 | Symmetric/Asymmetric 클러스터 조직 구조 |
| 9 | Sharding의 채널·시간 기준 데이터 분할 |
| 10 | Scaling Up의 단일 서버 자원 증설 |

## 기존 Set 2 → 수정 Set 2 비교

| 번호 | 기존 핵심 개념 | 최종 핵심 개념 | 처리 및 중복 재검증 |
|---|---|---|---|
| 1 | Google 노드 비가용성 사건 통계 | Google 노드 비가용성 사건 통계 | 유지. Set 1의 가용성 계산과 달리 사건 통계의 분모·기간을 평가한다. |
| 2 | LinkedIn HDFS 운영 규모 | LinkedIn HDFS 운영 규모 | 유지. HDFS 작동 구조가 아닌 운영 규모 수치의 정확한 대응을 평가한다. |
| 3 | Key-Value와 Column-Family 모델 선택 | 서로 다른 트래픽 지표의 단위 환산·비교 한계 | 교체. 기존 3번의 두 모델을 6·8번으로 분리하고 지표 비교 문제로 대체했다. |
| 4 | 확장성의 성능·효율 유지 조건 | 확장성의 성능·효율 유지 조건 | 유지. 확장 방식 명칭과 달리 성능·효율 유지라는 정의의 충족 여부를 평가한다. |
| 5 | Discord 일평균·최대 트래픽 해석 | Discord 일평균·최대 트래픽 해석 | 유지. Sharding 설계가 아닌 평균 유입률 계산과 peak 해석을 평가한다. |
| 6 | 데이터 복제 | Key-Value의 키 기반 조회 | 교체. 복제 개념은 Set 1 2번과 중첩되어 제거했다. 기존 Set 2 3번의 Key-Value를 독립 평가한다. |
| 7 | Commodity Hardware | Commodity Hardware | 유지. 확장 방식 선택이 아닌 저비용 하드웨어 용어를 평가한다. |
| 8 | Load-Balancing Cluster | Column-Family의 희소 테이블·쓰기 특성 | 교체. LB 주제와 Set 1 4번의 근접성을 피하고 기존 3번의 Column-Family를 독립 평가한다. |
| 9 | Foreign Key | Foreign Key의 참조 관계 | 유지. RDBMS 모델 선택과 달리 테이블 간 키 참조를 평가한다. |
| 10 | HDFS 블록 분산·복제 구조 | Schema first의 사전 구조 정의 | 교체. Set 1 1번의 HDFS 구조와 기존 Set 2 6번의 복제 구조가 중첩되어 제거했다. |

최종 10문항 각각을 Set 1 전체 10개 개념 및 나머지 Set 2 개념과 대조했다. 위 기준에서 동일한 핵심 평가 개념은 없다. Set 2 6·8번은 같은 NoSQL 슬라이드지만 각각 키 기반 조회와 희소 테이블·높은 쓰기 처리량이라는 별개의 모델 특성을 평가한다. 9·10번은 각각 키 참조와 스키마 사전 정의를 평가한다. 강의 범위 내에서 구성 가능하여 조건을 완화하지 않았다.

## 문항별 근거·정답 검토

페이지는 PDF 파일의 1부터 시작하는 물리적 페이지 번호이다. 슬라이드 아래 인쇄된 별도 번호와 구분했다. PDF 전체 텍스트를 추출하고 해당 페이지의 제목·본문과 정답·해설을 대조했다. PDF 이미지 렌더링 도구 실행은 실패하여 이미지 기반 육안 검토는 수행하지 못했다.

| 번호 | 유형·난이도 | 정답 | PDF 페이지 | 실제 슬라이드 제목 | 확인한 근거 |
|---|---|---|---|---|---|
| 1 | 객관식·중 | 2번 | 20 | Node Failures Are Normal at Scale | 1,000–7,000 nodes/storage cell; 15분 초과는 사건의 10% 미만. 노드 비율이나 전체 중단 시간 비율이 아니다. |
| 2 | 객관식·중 | 4번 | 34 | What Does a Real HDFS Cluster Look Like? | ~5 EB / ~10B objects / 10,000+ DataNodes. 다른 선지는 한 수치 이상 불일치. |
| 3 | 객관식·상 | 1번 | 25 | How Big Is the Traffic? GitHub vs. ChatGPT | 15B+/minute ÷ 60 = 250M+/sec. storage requests와 API tokens는 다른 지표이며 정확한 대응 비율이 주어지지 않았다. |
| 4 | 객관식·상 | 5번 | 38–39 | Scaling Up and Scaling Out Storage / Why Storage Scalability Matters | Scalability 정의는 용량 증가와 성능·효율 유지를 함께 요구한다. |
| 5 | 객관식·상 | 1번 | 32 | Sharding + Replication at Discord Scale | 4,000,000,000 ÷ 86,400 ≈ 46,296/s. peak는 평균보다 훨씬 높을 수 있다. 복제본 수를 유입률에 곱하지 않는다. |
| 6 | 영어 용어 주관식·하 | Key-Value | 37 | NoSQL Databases | Fast lookup by key; Caching, sessions. |
| 7 | 영어 용어 주관식·하 | Commodity Hardware | 41 | Scaling Out: Horizontal Scalability | Commodity Hardware: low-cost servers and storage components. |
| 8 | 영어 용어 주관식·중 | Column-Family | 37 | NoSQL Databases | Column-Family: wide rows; Large sparse tables; High write throughput. |
| 9 | 영어 용어 주관식·중 | Foreign Key | 36 | RDBMS: SQL Databases | Relationships: primary keys and foreign keys. |
| 10 | 영어 용어 주관식·중 | Schema | 36 | RDBMS: SQL Databases | Schema first: Tables, columns, types, constraints are defined before inserting data. |

객관식 1~5번의 정답 인덱스는 각각 2·4·1·5·1번이다. 모든 오답 선지를 대조했으며, 근거 문장·계산 또는 추론 한계에 따라 정답이 하나씩이다. 주관식은 각 문항에 영문 표기·하이픈 지시를 제공했다. 기존 채점기는 대소문자와 앞뒤 공백만 정규화하며, 하이픈 생략·다른 동의어·내부 공백 차이는 정답으로 받지 않는다. 채점 코드는 요청에 따라 유지했다.

난이도는 실측 정답률이 아닌 출제 설계 기준이다. 하: 직접 용어 확인(6·7), 중: 통계/규모 해석과 특성 식별(1·2·8·9·10), 상: 지표 환산 및 비교 한계·정의 적용·평균과 peak 추론(3·4·5).

## V2 10항목 검증 결과

| 번호 | 항목 | 결과 | 수행 내용 |
|---|---|---|---|
| 1 | 전체 문항 수 및 유형 | 충족 | 10문항; 객관식5(각 선지5개), 영어 용어 주관식5 |
| 2 | 난이도 분포 | 충족 | 하2·중5·상3; 난이도는 출제자 판단 |
| 3 | 객관식 정답의 유일성 | 충족 | 5문항 정답·오답 선지별 수치/개념 대조 |
| 4 | Set 2 내부 개념 중복 | 충족 | 최종 10개 평가 개념 상호 비교 |
| 5 | Set 1과 개념 중복 | 충족 | Set 1 전체 개념과 최종 Set 2 전체 개념 대조 |
| 6 | 정답 및 해설 정확성 | 충족 | 제공 PDF 본문 대조 및 계산 재확인; 외부 최신 사실 검증은 범위 밖 |
| 7 | PDF 페이지·슬라이드 제목 일치 | 충족 | 실제 43페이지 PDF 텍스트에서 제목·본문 확인; 이미지 육안 검토 미실시 |
| 8 | 기존 기능 및 코드 유지 | 충족 | Q 배열 제외 문자열 완전 동일 및 실제 주요 기능 통과 |
| 9 | JavaScript 문법 | 충족 | 최종 script 컴파일 통과 및 Chrome pageerror 0 |
| 10 | 실제 브라우저 실행 | 충족 | 실제 headless Chrome에서 아래 시나리오 실행 |

## 실제 브라우저 테스트

Playwright로 설치된 Google Chrome을 실제 실행했다. 처음 제한된 환경에서 실행 실패 후 권한 검토를 통과한 재실행이 성공했다. 소스 검토만으로 실행 성공을 추정하지 않았다.

- 초기 타이머가 1초 이상 증가함.
- 객관식 답안 선택 후 다음·이전 이동 시 선택 유지.
- 응답 수 및 진행률 갱신.
- 객관식5·주관식4 정답, 주관식1 오답 입력 → 90/100점.
- 제출 후 타이머 정지.
- 틀린 문제만 복습 → 정확히 1문항.
- 대문자 답안 및 앞뒤 공백 정규화 확인.
- 복습 정답 → 10/10점; 최초 시험 소요 시간 표시 유지.
- 전체 초기화 → 10문항·0응답 복구.
- 미응답 제출 확인창 수락 → 0/100점.
- 브라우저 JavaScript pageerror 0.

한 종류의 데스크톱 headless Chrome에서 수행했다. 다른 브라우저·모바일·장시간 경과·시각적 전체 레이아웃은 별도로 검증하지 않았다. 답안 유지는 문항 이동 중 유지이며, 원본에도 없는 새로고침 후 영구 저장 기능을 추가하지 않았다.

## 코드 동일성 증빙

- Q 배열을 제외한 원본과 수정본의 SHA-256(UTF-8): `6917317b999469aae917bdf746cb296a684aeec8c3095e5d50a44186ef446b62`
- 원본 Set 2 SHA-256: `f6fab5af882301d5dacfe007d1f4f14450fcb780b19d870dfe47443666546c8f`
- 수정 Set 2 SHA-256: `c5aa4b09c8833c98b7b23264e9b382c590bff5a93fd5f277dfeb6761749f9221`
