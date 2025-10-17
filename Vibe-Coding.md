# 더욱 슬기로울 '바이브 코딩' 생활 

> 2025.10.17.-10.18. 구미

## 강의목표

1. 아이디어를 현실로 만들어 주는 '바이브 코딩' 이론
2. '바이브 코딩' 도구와 프로그래밍 프롬프트 이해
3. 수업자료와 업무지원 앱을 바이브 코딩으로 제작

---

# 생성형 인공지능의 한계는 어디까지?

- 2005년 이세돌 9단과 Google Deepmind의 바둑 대결
- 생성형 인공지능의 등장으로 인공+지능 이라는 이름에 걸맞은 지능을 갖춤

# Vibe Coding이란?

- Development > Programming > Coding : Vibe Coding

> 고심해서 상세하게 묘사하고 지시하지 않아도 됩니다. 마치 마음이 통한듯 그 느낌을 살려서 코드를 생성해줍니다.

## 프로그래밍 프롬프트

- 초급, 중급, 고급 프롬프트라는 의미가 크게 없음.
- (상황) (절차) (결과)의 단계가 포함되면 잘 알아들음.

## 바이브 코딩 환경 준비

Google 계정을 이용하면 편리함.

### Claude 
- https://claude.ai
- 회원가입, 로그인

### Google AI Studio 
- https://aistudio.google.com
- 회원가입, 로그인

---

# 1. (실습) Claude 프로젝트로 수업도구 제작하기 (https://www.claude.ai)

## 1.1 Claude 프로젝트 생성
## 1.2 첫 프롬프트 : 주사위 놀이, 파이 타이머, 팀게임 점수판 (선택)

- 주사위놀이 https://claude.ai/public/artifacts/b0bb3345-f1b9-4604-919f-6ecd52ee18ca

<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/ca2386a3-dbf4-4469-b20b-8c5134f0abe5" />

[프로그래밍 프롬프트]
```
3D 입체로 만들어진 빨강과 파랑 두 개의 주사위를 던져서, 무작위 숫자를 뽑고 합계를 보여주는 
간단한 모바일 웹페이지를 만들어보자.
```

  - 쉬는시간테트리스 https://claude.ai/public/artifacts/c6279dd6-3283-4a3a-8210-9738f1513283

<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/4ce59f06-e6a5-47d9-8c1c-d746ff13b8f8" />

[프로그래밍 프롬프트]
```
쉬는 시간에 가볍게 즐길 수 있는 게임이 필요해.
복잡하지 않고 간단하게 실행할 수 있는 테트리스 게임을 만들어줘.
1. 점수를 기록하기
2. 다음에 나올 블록을 미리 보여주기
3. 모양이 같은 블록끼리 색깔도 같도록 하기
```

## 1.3 디버깅과 기능개선

## 1.4 게시하여 공유하기

---

# 2. AI Studio Build 로 업무용도구 개발하기 (https://aistudio.google.com)

## 2.1 Build 기능 활성화

- Google Drive 연결 권한 설정


## 2.2 Copy App으로 복사하기

  - AI학생관찰기록 https://ai.studio/apps/drive/1SKNlSYYjBnQE4u_-iBNdC8XlGKs5V8qP

<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/0c2b2077-1eaa-4c7b-879f-3d4f10db33ba" />


## 2.3 개발 프롬프트

(역할) - (목적) - (조건)

[프로그래밍 프롬프트]
```
나는 초등학교 6학년 담임 교사이고, 너는 시니어 개발자야. 
지금까지 교실에서 일어나는 학생들을 관찰한 기록을 노트에 기록해 왔는데, 이제는 PC의 웹브라우저로 누적해서 기록 하고 싶어. 
학생별로 날짜와 함께 누적해서 기록한 뒤, 인공지능을 이용해서 학생마다 태도와 학습상태를 분석하고, 요약해서 정리하는 도구가 필요해.
```

- 초기에 생성된 프로그램은 모양이 모두 다르고, 생성 할 때마다 다릅니다.

## 2.4 프롬프트로 디버깅과 기능개선

### 디버그 : 작동하지 않는 문제를 수정

- 직접 실행하면서 문제를 찾아보기
- 현재상태 + 요구사항 + (진행방법) 프롬프트로 요청
- 문제가 해결되지 않았어. 라고 해도 해결함.

### **기능 개선** : 여기부터 창의력과 디테일의 영역 (실습)

#### 불편함 찾기

- 학생 이름을 수정할 수 없음
- 시간을 선택할 수 없음
- (찾아보기)

#### 프롬프트로 요청

(상태) - (요구사항) - 절차

[프롬프트 예시]

```
학생의 이름을 수정할 수 없어서 불편해. 학생 이름의 옆에 아이콘을 눌러서 수정할 있도록 개선해보자.
```

```
학생의 이름을 수정하는 기능을 추가해보자. 학생 이름을 더블클릭해서 이름을 수정할 수 있도록 개선해보자.
어떻게 할 것인지 몇 가지 계획을 세워 설명해주고, 가장 좋은 방법을 골라서 적용하자.
```

```
기능이 개선될 때마다, README 파일을 만들어서 사용설명서를 업데이트 해줘.
```

---

## 3. 보다 전문적인 바이브 코딩 도구 소개

- Cursor, VSCode Copilot
- 전문적인 배포와 더욱 쓸모있는 도구로

### AI ClassNote 웹서비스

https://mcnorton.github.io/ai-classnote/

<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/bf43d797-10ff-4f51-9737-1c7f6d553f0e" />

1. AI Studio로 초안 제작 후
2. Download App 으로 내려받기
3. Cursor AI를 이용해서 정교한 기능 추가
4. Gemini API Key 를 발급받아서 넣으면, 인공지능 요약 기능이 활성화 됨. (AI Studio Build 에서는 인공지능 Gemini API Key가 기본으로 추가되어 있음)
5. Github Pages에 업로드하여 온라인 서비스 (AI Studio 에서는 Share app 기능으로 소수에게 공유)


---

# 인공지능 활용교육과 정보윤리

  - 생성형 인공지능의 발전 속도
  - 사람과 닮은 모습
  - 교육 + 인공지능
  - 더 중요해지는 개인정보와 정보보안
