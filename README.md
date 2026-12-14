# B팀 --- 영화 《해리 포터와 마법사의 돌》 지식그래프 구축 프로젝트

## 프로젝트 소개

우리 팀은 영화 《해리 포터와 마법사의 돌》을 대상으로 작품 속 등장인물,
집단, 장소, 사건, 사물 간의 관계를 분석하는 지식그래프를 구축합니다.

Neo4j 기반 그래프 데이터베이스를 활용하여 인물 간의 관계뿐 아니라 인물과
사건, 장소와 사물 등의 연결 구조를 체계적으로 표현하고, 이를 통해 작품의
서사 구조와 주요 사건의 연관성을 데이터 기반으로 분석하는 것을 목적으로
합니다.

-   **데이터셋:** 영화 《해리 포터와 마법사의 돌》
-   **노드:** 총 115개
-   **클래스:** 5종
-   **관계 유형:** 14종
-   **최종 산출물:** Neo4j 그래프 데이터베이스, 그래프 시각화 결과,
    프로젝트 결과 보고서

## 팀원

  팀원     학과           담당 업무
  -------- -------------- --------------------------
  김나현   사회학과       장소 데이터 수집
  김민섭   독어독문학과   사물 및 집단 데이터 수집
  우서윤   영어영문학과   인물 데이터 수집
  장소희   서어서문학과   사건 데이터 수집, 발표

-   **공동 작업:** 데이터 입력 및 그래프 구축

## 데이터 출처

-   영화 《해리 포터와 마법사의 돌》 대본 전문
-   [씨네21](https://www.cine21.com/) --- 영화 시놉시스
-   [프로젝트 발표자료 및 결과물](https://dh-harrypotter.vercel.app/)

## 그래프 데이터 설계

### 1. 레이블(클래스)/노드

총 5개 클래스, 115개 노드로 구성합니다.

  -----------------------------------------------------------------------
  레이블                  노드 예시               주요 속성
  ----------------------- ----------------------- -----------------------
  Person (인물)           Harry Potter, Ron       `name`, `name_eng`,
                          Weasley, Hermione       `type`, `role`
                          Granger, Draco Malfoy,  
                          Voldemort               

  Group (집단)            Gryffindor, Slytherin,  `name`, `name_ko`,
                          Ravenclaw, Hufflepuff,  `type`, `reference`
                          Weasley Family          

  Place (장소)            Hogwarts, Diagon Alley, `name`, `name_ko`,
                          Forbidden Forest,       `type`, `description`,
                          Gringotts Bank          `reference`

  Event (사건)            Sorting Ceremony, Troll `name`, `description`,
                          Attack, First Quidditch `source`
                          Match, Final Duel       

  Object (사물)           Philosopher's Stone,    `name`, `name_ko`,
                          Invisibility Cloak,     `type`, `function`,
                          Nimbus 2000, Sorting    `reference`
                          Hat                     
  -----------------------------------------------------------------------

### 2. 관계 타입(엣지)

총 14종의 관계를 정의합니다.

  출발노드         도착노드   관계어
  ---------------- ---------- -------------------
  Person           Group      `BELONGS_TO`
  Person           Person     `FAMILY_OF`
  Person           Person     `FRIEND_OF`
  Person           Person     `RIVAL_OF`
  Person           Person     `SERVES`
  Person           Person     `PROTECTS`
  Person           Person     `SUSPECTS`
  Person / Group   Event      `PARTICIPATES_IN`
  Event            Place      `OCCURS_AT`
  Person           Object     `OWNS`
  Person           Object     `GIVES`
  Object           Event      `USED_IN`
  Object           Object     `GUARDS`
  Place / Object   Place      `LOCATED_IN`

## 주요 그래프 분석 목표

1.  해리가 다른 인물에게 받은 사물은 무엇이며, 해당 사물은 어떤 사건에서
    사용되었는가?
2.  마법사의 돌을 지키는 장치들은 무엇이며, 각각 어느 장소에 위치하는가?
3.  해리와 적대 관계인 인물은 누구이며, 각각 어느 집단에 속하는가?
4.  가장 많은 사건에 참여한 상위 5명의 인물은 누구인가?
5.  해리 포터를 보호하는 인물들과 이들이 함께 참여한 사건은 무엇인가?
6.  라이벌 관계의 인물들이 동시에 참여한 사건과 해당 사건의 발생 장소는
    어디인가?
7.  해리 포터와 드레이코 말포이가 함께 참여한 사건은 무엇인가?
8.  가장 많은 연관 관계를 가진 상위 5개 장소는 어디인가?
9.  해리와 친구들이 함께 참여한 사건은 어느 장소에 집중되어 있는가?
10. 특정 인물을 의심하는 관계가 함께 나타나는 사건은 무엇인가?

## 데이터 범위 및 기준

-   **포함 범위:** 영화 1편 《해리 포터와 마법사의 돌》
-   **제외 범위:** 영화 2\~7편, 1회성 단역, 배우의 실제 신상 정보
-   **기준 시점:** 해리가 프리벳가 4번지에 맡겨지는 장면부터 학년 말
    기차역 작별까지
-   **데이터 기준:** 원작 소설이나 후속 영화의 설정이 섞이지 않도록 영화
    대본을 기준으로 데이터를 구축합니다.

## 클래스별 노드 수

  클래스            노드 수
  --------------- ---------
  Person (인물)          30
  Group (집단)           10
  Place (장소)           17
  Event (사건)           32
  Object (사물)          26
  **합계**          **115**

## 기대 효과

-   영화 속 인물·사건·장소·사물의 관계를 구조화하여 복잡한 서사 구조를
    데이터 기반으로 분석할 수 있습니다.
-   인물 간 관계망과 사건 참여 양상을 파악하고, 네트워크 분석을 통한
    중심 인물 및 주요 장소 분석의 가능성을 제시합니다.
-   후속 영화나 같은 시리즈의 데이터로 확장할 수 있는 지식그래프
    스키마를 구축합니다.
-   비정형 텍스트에서 개체와 관계를 추출하고 Neo4j 그래프 데이터베이스로
    구현하는 데이터 모델링 과정을 경험합니다.
