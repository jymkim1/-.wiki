# 도메인 관리 > 시나리오

## 시나리오 메인화면

* 현재 등록되어 있는 시나리오의 목록을 볼 수 있습니다.
* 시나리오 클릭시 그에 해당하는 task graph 화면으로 전환됩니다.
* ETRI 대화 시스템 구성요소 : Domain, Task, Entity, Intent

![image](https://user-images.githubusercontent.com/68629376/88260109-b3e35100-ccfe-11ea-998f-3a3b3ab00b2a.png)

* 우측 상단의 Create Domain으로 도메인을 신규 등록할 수 있습니다.
* 도메인의 이름과 설명을 저장할 수 있습니다.

![image](https://user-images.githubusercontent.com/68629376/88260580-9fec1f00-ccff-11ea-9bea-d2936e581985.png)

## 시나리오 > Task

### Task
* 태스크 그래프 기반 대화 시스템에서 하나의 단순한 세부 목표를 가지는것 입니다.
* 사용자는 여러 태스크의 조합을 통해 하나의 도메인 구축 가능합니다.
* 태스크별로 엔티티와 인텐트를 가질 수 있습니다.

### Task Graph
* 도메인에서의 대화 흐름을 태스크들의 directed edge로 나타난 그래프
* 태스크 이동 조건은 사용자 발화, 발화 이력, DB 값 등에 따라 결정됩니다.

### Task 메인 화면

* 좌측 상단의 task, entity, intent 버튼이 있으며 클릭시, 해당하는 정보로 이동 가능 합니다.
* 우측 상단의 Domains 버튼 클릭시 기존 도메인 목록으로 이동합니다.
* 우측 상단의 Show Training 클릭시, 학습 (Leaning Log) 구동 (Dialog) 가 생성되며 Hide Training 클릭시 기존 화면으로 돌아갑니다.
* Create Task 와 save를 통해 새로운 Task를 생성하거나 기존 Task를 수정후 저장이 가능합니다.
* 좌측 Task 목록에서 Flow 를 확인 가능 하며 각 Flow를 클릭 하면 그에 해당하는 intent와 property가 하위 매뉴로 등장합니다.
* 좌측 Task 목록에서 챗봇의 진행 Flow 를 확인 가능 하며 각 Flow를 클릭 하면 그에 해당하는 intent와 property가 좌측에 하위 매뉴로 등장합니다.

![image](https://user-images.githubusercontent.com/68629376/88260664-ca3ddc80-ccff-11ea-8fd7-e4a706c4e5a1.png)

* Create Task 클릭시 아래와 같이 Task를 생성할 수 있는 화면으로 이동합니다.
* Task 의 이름을 설정 후 Save 버튼으로 저장이 가능합니다.
* Property 에서 task type(essential, optional)을 선택 가능합니다.
* Property 에서 related slots을 설정 가능합니다.
* Property 에서 reset slot 여부(Yes/No)를 설정 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88262319-ef801a00-cd02-11ea-9301-9248ed063e1b.png)

* When the agent starts, the agent says 에 필요한 정보를 입력 가능합니다.
* When the agent restarts, the agent says 에 필요한 정보를 입력 가능합니다.
* The Agent gathers information from user by filling slots 에 필요한 정보를 입력 가능합니다.



## 시나리오 > Entity

### Entity
* 도메인에서 사용자-시스템 간 주고 받는 의미 개념 정의
* ETRI 대화 시스템에서는 엔티티를 클래스와 슬롯의 계층적인 구조로 정의
* Slot : 사용자와 시스템 간 대화를 진행하여 도메인에 주어진 목적을 해결하기 위해 공유해야 할 개념 정보 [ex)피자종류, 피자크기]
* Class : Slot의 그룹

### Entity 메인 화면

* 상단의 검색창에 찾고자 하는 entity에 포함된 text를 입력하면 검색이 가능합니다.
* 각 task 별로 하위 내용과 함께 목록에 나타납니다.
* 우측 상단의 Create Class 를 클릭하면 새로운 Class name과 description을 설정하고 저장 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88263579-3838d280-cd05-11ea-953c-76277e33c30d.png)

* Create Class 클릭시 팝업창

![image](https://user-images.githubusercontent.com/68629376/88264219-5f43d400-cd06-11ea-9e5e-d030c0a5699a.png)

* 각 Task 마다 우측에 Create slot, instances, edit, delete 버튼이 있습니다.
* Create slot 클릭시 Slot name, type, description을 설정 가능하며 저장할 수 있습니다.

![image](https://user-images.githubusercontent.com/68629376/88264502-d11c1d80-cd06-11ea-8fc7-85bfc1cd4dca.png)

* Instance 클릭시 instance를 설정할 수 있는 화면으로 이동하게 됩니다.
* 검색창에 정확한 이름을 입력하면 그에 해당하는 instance 목록이 나타납니다.
* 우측의 Export instances 와 Upload instances 를 클릭하면 instances 를 업로드, 다운로드 가능합니다.
* Instances 를 생성, 수정, 삭제후 저장 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88264614-03c61600-cd07-11ea-9ec0-69488b91a671.png)

## 시나리오 > Intent

* Intent : 사용자(나 시스템 발화)의 발화 의도 [ex)페퍼로니 피자 줘 : 인텐트=피자주문, 종류는 페퍼로니]
* ETRI 대화 시스템에서는 이를 특정한 형태로 나타내고, DA(Dialog Act)라고 부릅니다.
* 발화 의도 인식 결과에 따라 대화 시스템이 출력할 시스템 발화가 결정됩니다.

## Intent 메인화면
* 상단의 검색창에 찾고자 하는 intents에 포함된 text를 입력하면 검색이 가능합니다.
* Intents 목록을 볼 수 있습니다.
* 우측 상단의 Create Intent를 클릭하여 새로운 Intent를 생성 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88265874-32dd8700-cd09-11ea-9003-6cf0faddbc3f.png)

# 도메인 관리 > BQA

* Q&A 관리 화면(List)을 볼 수 있습니다.
* 질문/응답을 선택하여 그에 해당하는 list 검색가능합니다.
* 검색후 나타나는 list에 대한 행의 개수를 설정할 수 있습니다.(5, 10, 15, 20, 30, 50, 100)

![image](https://user-images.githubusercontent.com/68629376/88256954-98c11300-ccf7-11ea-8a1a-0de9210898b0.png)

* 우측상단의 추가하기 버튼으로 Q&A를 생성할 수 있습니다.
* 추가하기에서 Domain name, Team code, 사번, Answer, Question 을 설정할 수 있습니다.

![image](https://user-images.githubusercontent.com/68629376/88257505-d3777b00-ccf8-11ea-8f8e-cb105cbd9cf5.png)

* 우측 상단에서 도메인 인덱스, 엑셀 업로드, 엑셀 다운로드, RICH CONTENT 엑셀 업로드가 가능합니다.

* Q&A Index 화면에서 인덱싱을 할 수 있습니다.
* 전체 인덱싱 혹은 추가 인덱싱을 할 수 있습니다.
* 인덱싱 내역에서 내역을 확인할 수 있습니다. (No, Total, Type, indexing_started_dtm, committed_dtm, taken_time, creator_id)

![image](https://user-images.githubusercontent.com/68629376/88259098-957c5600-ccfc-11ea-891d-54a803f8a2b1.png)

* Q&A 도메인에서 도메인을 추가, 수정 (이름/설명), 제거 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88259320-fc9a0a80-ccfc-11ea-87dd-6770cbae4d7d.png)