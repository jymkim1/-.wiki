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

* Unknown message : Unknown message를 설정하며 답변 불가 항목에 대해 보여지는 메세지를 설정합니다.
* Unknown message를 입력 후 추가, 수정, 제거가 가능합니다.
* 버튼 추가로 Greeting message와 같이 나오는 클릭이 가능한 버튼을 생성 할 수 있습니다.
* 버튼명과 클릭시 output되는 전송값을 설정, 수정, 제거가 가능합니다.

![image](https://user-images.githubusercontent.com/68629376/88256203-91006f00-ccf5-11ea-9918-ad7902e24f5a.png)

## 챗봇 추가 화면 (PREITF)

* ITF : 의도 분류 (Intent Finder)
* PREITF 패턴 매칭시 BQA를 SKIP하고 ITF로 진입합니다.
* preitf_id, itf_order, pattern, Action으로 구분되어 있습니다.
* 우측 상단 ADD PATTERN을 통해 신규 등록이 가능합니다.
* Action 에서 정규식을 수정 혹은 제거할 수 있습니다.
### 정규식 작성
* .	문자	1개의 문자와 일치한다. 단일행 모드에서는 새줄 문자를 제외한다.
* [  ]	문자 클래스	"["과 "]" 사이의 문자 중 하나를 선택한다. "¦"를 여러 개 쓴 것과 같은 의미이다. 예를 들면 [abc]d는 ad, bd, cd를 뜻한다. 또한, "-" * 기호와 함께 쓰면 범위를 지정할 수 있다. "[a-z]"는 a부터 z까지 중 하나, "[1-9]"는 1부터 9까지 중의 하나를 의미한다.
* [^ ]	부정	문자 클래스 안의 문자를 제외한 나머지를 선택한다. 예를 들면 [^abc]d는 ad, bd, cd는 포함하지 않고 ed, fd 등을 포함한다. [^a-z]는 알파벳 소문자로 시작하지 않는 모든 문자를 의미한다.
* ^	처음	문자열이나 행의 처음을 의미한다.
* $	끝	문자열이나 행의 끝을 의미한다.
* ( )	하위식	여러 식을 하나로 묶을 수 있다. "abc¦adc"와 "a(b¦d)c"는 같은 의미를 가진다.
* \n	일치하는 n번째 패턴	일치하는 패턴들 중 n번째를 선택하며, 여기에서 n은 1에서 9 중 하나가 올 수 있다.
* *	0회 이상	0개 이상의 문자를 포함한다. "a*b"는 "b", "ab", "aab", "aaab"를 포함한다.
* {m, n}	m회 이상 n회 이하	"a{1,3}b"는 "ab", "aab", "aaab"를 포함하지만, "b"나 "aaaab"는 포함하지 않는다.

* 주로 패턴(pattern)으로 부르는 정규 표현식은 특정 목적을 위해 필요한 문자열 집합을 지정하기 위해 쓰이는 식입니다.
* 문자열의 유한 집합을 지정하는 단순한 방법은 문자열의 요소나 멤버를 나열하는 것입니다.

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
* Answer 우측의 RC(Rich Content) 를 선택하면 Button, Image/URL, API, NONE을 선택할 수 있습니다.
* Button : 사용자의 input에 맞는 버튼을 생성함으로서 답변할 수 있습니다.
* Image/URL : 사용자의 input에 맞는 image나 링크(URL)을 생성함으로서 답변할 수 있습니다.
* API : 사용자의 input에 맞는 API를 출력합니다.
* NONE : Button, Image, URL, API 등을 사용하지 않습니다.

![image](https://user-images.githubusercontent.com/68629376/91267098-90a03b80-e7ad-11ea-9c78-7d659fcd9559.png)

* 우측 상단에서 도메인 인덱스, 엑셀 업로드, 엑셀 다운로드, RICH CONTENT 엑셀 업로드가 가능합니다.

* Q&A Index 화면에서 인덱싱을 할 수 있습니다.
* 전체 인덱싱 혹은 추가 인덱싱을 할 수 있습니다.
* 인덱싱시에 DB에서 solr의 검색 엔진에 data를 보내어 추후 챗봇 ITF 관련 검색 엔진 기능을 향상 시킵니다.
* 인덱싱 내역에서 내역을 확인할 수 있습니다. (No, Total, Type, indexing_started_dtm, committed_dtm, taken_time, creator_id)

![image](https://user-images.githubusercontent.com/68629376/88259098-957c5600-ccfc-11ea-891d-54a803f8a2b1.png)

* Q&A 도메인에서 도메인을 추가, 수정 (이름/설명), 제거 가능합니다.
* 동일질문에 여러 응답을 추가 가능하며, 랜덤으로 output 됩니다.

![image](https://user-images.githubusercontent.com/68629376/88259320-fc9a0a80-ccfc-11ea-87dd-6770cbae4d7d.png)
