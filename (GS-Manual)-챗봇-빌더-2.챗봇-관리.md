# 챗봇빌더 > 챗봇 관리
챗봇빌더에서 사용할 수 있는 챗봇들을 개별적으로 관리(추가,제거,수정)합니다.

## 챗봇관리 메인 화면
* 우측상단의 검색 기능으로 챗봇의 이름 검색이 가능합니다.
* 샘플 챗봇 추가와 챗봇 추가 기능이 있습니다.
* 챗봇들이 목록에 아이콘과 함께 보이며 생성 날짜가 게시되어 있습니다.

![image](https://user-images.githubusercontent.com/68629376/88254249-aa062180-ccef-11ea-8375-ce0af9d17bcc.png)

## 챗봇관리 챗봇 검색기능
* 찾고자 하는 챗봇의 이름에 포함된 단어를 입력하면 그에 해당하는 챗봇들이 검색됩니다.
* 해당하는 챗봇이 없을시에 '데이터 없음'으로 나타납니다.

![image](https://user-images.githubusercontent.com/68629376/88254574-a4f5a200-ccf0-11ea-9bd8-2ce319483ba6.png)

## 샘플 챗봇 추가
* 우측 상단의 샘플 챗봇 추가를 클릭합니다.
* 아래와 같은 샘플 챗봇 추가 팝업이 나타납니다.

![image](https://user-images.githubusercontent.com/68629376/88254743-1fbebd00-ccf1-11ea-8c4d-81012a91303c.png)

* Tutorial Bot 혹은 Tutorial Bot2 중 하나를 선택한 후에 추가하기 버튼을 누르면 'Created' 팝업이 나타납니다.
* 확인을 누르면 샘플 챗봇이 정상적으로 추가됩니다.

![image](https://user-images.githubusercontent.com/68629376/88254818-690f0c80-ccf1-11ea-9817-a11e71051107.png)

### 챗봇 추가
* 우측 상단의 챗봇 추가 버튼을 클릭합니다.
* 아래와 같은 챗봇을 설정할 수 있는 창이 나타납니다.

![image](https://user-images.githubusercontent.com/68629376/88254938-d58a0b80-ccf1-11ea-8160-10422b5d71d7.png)

## 챗봇 추가 화면 (기본정보)
* 챗봇 이름을 설정할 수 있습니다.
* 이미지 파일을 업로드하여 챗봇의 사진을 변경할 수 있습니다.
* 챗봇에 대한 설명을 넣을 수 있습니다.

![image](https://user-images.githubusercontent.com/68629376/88255338-16365480-ccf3-11ea-8d66-9e9a10aa8c8b.png)

* Greeting message : 챗봇이 시작됨과 함께 나오는 인사말을 설정하며 그와 함께 보여지는 버튼을 설정합니다.
* Greeting message를 입력 후 추가, 수정, 제거가 가능합니다.
* 버튼 추가로 Greeting message와 같이 나오는 클릭이 가능한 버튼을 생성 할 수 있습니다.
* 버튼명과 클릭시 output되는 전송값을 설정, 수정, 제거가 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88255410-51388800-ccf3-11ea-9b23-d369f8134b68.png)

* 미리보기 버튼 클릭시 우측 상용화면에서 미리보기가 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88256109-4848b600-ccf5-11ea-83f0-48dc74253f78.png)

* Unknown message : Unknown message를 설정하며 그와 함께 보여지는 버튼을 설정합니다.
* Unknown message를 입력 후 추가, 수정, 제거가 가능합니다.
* 버튼 추가로 Greeting message와 같이 나오는 클릭이 가능한 버튼을 생성 할 수 있습니다.
* 버튼명과 클릭시 output되는 전송값을 설정, 수정, 제거가 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88256203-91006f00-ccf5-11ea-9918-ad7902e24f5a.png)

* Notification images : Notification images를 등록할 수 있고 같이 보여지는 text와 클릭시 이동가능한 링크를 설정할 수 있습니다.

![image](https://user-images.githubusercontent.com/68629376/88256238-b4c3b500-ccf5-11ea-901b-d56cfaae9b54.png)

* 동의어 사전 활용여부를 설정합니다 ON / OFF

## 챗봇 추가 화면 (PREITF)

* ITF : 의도 분류 (Intent Finder)
* PREITF 패턴 매칭시 BQA를 SKIP하고 ITF로 진입합니다.
* preitf_id, itf_order, pattern, Action으로 구분되어 있습니다.
* 우측 상단 ADD PATTERN을 통해 신규 등록이 가능합니다.
* Action 에서 정규식을 수정 혹은 제거할 수 있습니다.

![image](https://user-images.githubusercontent.com/68629376/88256617-be99e800-ccf6-11ea-9bc6-617d3f1528d8.png)

## 챗봇 추가 화면 (Q&A)

* 메인 화면에서 선택 가능한 도메인(좌측) 선택된 도메인(우측)으로 나뉘어 집니다.
* 질문 추천 사용 유무를 ON/OFF 할 수 있습니다.
* 질문 추천 사용시 형태소 매칭 오차 범위를 설정 가능하며, 재확인 메세지를 수정할 수 있습니다.

![image](https://user-images.githubusercontent.com/68629376/88256724-f6a12b00-ccf6-11ea-9d3c-7a901cce94de.png)

* 도메인 생성버튼을 클릭하면 Q&A 관리 화면(List)으로 전환됩니다.
* 질문/응답을 선택하여 그에 해당하는 list 검색가능합니다.
* 검색후 나타나는 리스트에 대한 행의 개수를 설정할 수 있습니다.(5, 10, 15, 20, 30, 50, 100)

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

## 챗봇 추가 화면 (시나리오)

* 챗봇의 시나리오를 선택, 추가, 제거가 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88259514-67e3dc80-ccfd-11ea-97e3-9a516e757053.png)

* 패턴 매칭 기능을 ON/OFF 하여 선택 가능합니다.
* 패턴 매칭 기능에 사용될 패턴을 추가, 수정, 제거가 가능합니다.
* 학습 데이터 기능을 ON/OFF 하여 선택 가능합니다.
* 학습 데이터를 추가, 수정, 제거가 가능합니다.
* 학습 데이터를 반영 가능합니다. (learning ITF)

![image](https://user-images.githubusercontent.com/68629376/88259964-5f3fd600-ccfe-11ea-8474-6a9256497b31.png)


* 시나리오 재확인 메시지를 작성 가능합니다.
