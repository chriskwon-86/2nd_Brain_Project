---
marp: true
theme: default
paginate: true
title: 같이 배우고, 같이 쌓기
style: |
  section {
    font-family: 'Pretendard', 'Malgun Gothic', 'Apple SD Gothic Neo', 'Noto Sans KR', 'Noto Sans CJK KR', sans-serif;
    font-size: 27px;
    color: #26222f;
    word-break: keep-all;
  }
  h1, h2 { color: #5b34b5; font-size: 46px; }
  h3 { color: #5b34b5; font-size: 32px; }
  strong { color: #5b34b5; }
  table { font-size: 24px; }
  pre { font-size: 23px; }
  section::after { font-size: 20px; color: #444; background: rgba(255,255,255,0.85); padding: 2px 12px; border-radius: 6px; right: 24px; bottom: 20px; }
  footer { font-size: 15px; color: #777; }
  section.cover { background: #5b34b5; color: #fff; }
  section.cover h1, section.cover h2 { color: #fff; font-size: 68px; }
  section.cover p { font-size: 32px; }
  section.cover strong { color: #ffd76a; }
  section.cover footer { color: #ccc; }
---

<!-- _class: cover -->
<!-- _paginate: false -->
<!-- _footer: '사진: Unsplash' -->

![bg brightness:0.4](https://images.unsplash.com/photo-1507842217343-583bb7270b66?w=1920&q=80)

## Second Brain Project

Weekly Presentation using Obsidian & GitHub

---

<!-- _class: cover -->

## 목표: 함께 하는 LLM Wiki 구축

자료는 **개인이 함께** 모으고
정리는 **AI가** 하고
지식은 **계속** 쌓인다

---

<!-- _footer: '출처: Andrej Karpathy, X 게시글 및 GitHub Gist (2026.4.)' -->

## 왜 LLM Wiki인가?

**안드레이 카파시**(OpenAI 공동 창립 멤버)가 2026년 4월에 공개 → 조회수 **2,100만 회** 이상

| 구성         | 하는 일                 | 담당     |
| ---------- | -------------------- | ------ |
| 1. **원본**  | 기사, PDF, 영상 메모 모으기   | 각자     |
| 2. **위키**  | 요약하고, 서로 연결하고, 계속 갱신 | Claude |
| 3. **결과물** | 궁금한 것을 묻고, 발표자료 만들기  | 같이     |

- 카파시 또한 **옵시디언** + **Marp 슬라이드** 조합을 사용
- 지금은 1단계: **매주 하나씩 노트를 쌓으면, 그게 곧 위키의 재료**

---

<!-- _footer: '사진: Unsplash' -->

![bg right:36%](https://images.unsplash.com/photo-1455390582262-044cdead277a?w=1280&q=80)

## 공부했는데 왜 안 남을까?

- 좋은 영상 링크는 카톡에 쌓이고 **다시 안 봄**
- 메모는 여기저기 흩어져 **못 찾음**
- 혼자 읽고 끝나서 **금방 잊음**

### → 모으기만 하고, 꺼내 쓰지 않아서!

<!--
"최근에 저장해 놓고 다시 안 본 영상 있어?"라고 물어보며 시작.
-->

---

## 그래서 이렇게 바꿔 보자

| 단계          | 하는 일            | 도구          |
| ----------- | --------------- | ----------- |
| 1. **적기**   | 알게 된 것을 내 말로 짧게 | Obsidian    |
| 2. **나누기**  | 노트를 그대로 슬라이드로   | Obsidian    |
| 3. **발표하기** | 일주일에 한 번, 화면 공유 | Google Meet |
| 4. **쌓기**   | 서로의 노트를 한곳에     | GitHub      |
* 매주 남에게 설명해야 하니, **대충 읽고 넘어가지 않게** 됨
* **누군가를 가르치는 지식**만이 **내 지식**으로 남음
* **마크다운 슬라이드**는 **클로드 데스크톱**이 옵시디언 노트(MD) 읽어 **자동**으로 만들기 가능

---

## 노트가 곧 발표자료

```
## 전세가율이란?

- 매매가 대비 전세가의 비율
- 높을수록 내 돈이 적게 들지만 위험도 커짐

---

## 우리 동네는?
```

- `#` 또는 `##` → 제목
- `-` → 글머리표
- `---` → 다음 장
- 외울 건 이 세 가지뿐. 디자인은 자동

<!--
여기서 옵시디언 화면을 직접 보여 주기: 왼쪽에서 글을 고치면 오른쪽 슬라이드가 바뀌는 모습.
-->

---

<!-- _footer: '사진: Unsplash' -->

![bg right:34%](https://images.unsplash.com/photo-1531403009284-440f080d1e12?w=1280&q=80)

## 도구는 두 개, 코딩은 없음

| 도구       | 설명             |
| -------- | -------------- |
| **옵시디언** | 노트끼리 연결되는 메모장  |
| **깃허브**  | 둘이 같이 쓰는 공유 폴더 |

GitHub Desktop에서 기억할 동작도 **두 개**

- **Pull**: 친구가 올린 것 받기
- **Commit → Push**: 내가 쓴 것 올리기

---

## 둘이 쓰면 좋은 점

* **"최종", "진짜최종" 파일이 없음**: 늘 최신본 하나, 카톡으로 주고받기 없음
* **실수해도 괜찮음**: 예전 내용으로 되돌리기 가능
* **공부량 두 배**: 각자 다른 주제를 맡아 서로 가르쳐 줌
* **비용 0원**: 둘 다 무료로 충분

### ※ 주의 : 같은 노트를 동시에 고치지 않기

---

## GitHub 저장소 공개 / 비공개 구분

| 저장소                   | 넣을 것         | 누가 보나      |
| --------------------- | ------------ | ---------- |
| **2nd_Brain_Project** | 공부 노트, 매주 발표 | (비공개) 참여자만 |
| **(others)**          | 남에게 보여 줄 자료  | (공개) 누구나   |

- 재테크·부동산 노트는 **study**에
- 중요한 개인정보는 **어디에도 적지 않기**
- **★2nd_Brain_Project ➜ 비공개 전환 필요**

---

<!-- _footer: '사진: Unsplash' -->

![bg right:36%](https://images.unsplash.com/photo-1588196749597-9ff075ee6b5b?w=1280&q=80)

## 매주 40분

| 시간     | 할 일                |
| ------ | ------------------ |
| 10~15분 | A 발표 5~10분 + 질문 5분 |
| 10~15분 | B 발표 5~10분 + 질문 5분 |
| 10분    | 다음 주 주제 정하기        |

- 발표는 **5장**이면 끝
- 궁금했던 것 → 알게 된 것 → 근거 → 내 생각 → 다음에 알아볼 것

---

<!-- _footer: '사진: Unsplash' -->

![bg right:36%](https://images.unsplash.com/photo-1560518883-ce09059eeffa?w=1280&q=80)

## 예를 들어, 부동산이라면

* 1주: 전세가율이란?
* 2주: 금리가 오르면 집값은?
* 3주: 관심 지역 비교하기
* 4주: 대출은 얼마까지 가능할까?

노트끼리 링크로 이으면
**네 번의 발표가 하나의 지도**가 됨

<!--
숫자, 세금, 대출 규정은 자주 바뀜. AI로 조사했어도 '근거' 장에 출처를 꼭 넣기로 약속.
-->

---

<!-- _class: cover -->
<!-- _footer: '화면: Obsidian 공식 도움말(그래프 뷰)' -->

![bg right:46% invert hue-rotate:180deg brightness:1.8](https://raw.githubusercontent.com/obsidianmd/obsidian-help/470806064063320db1336cf748d74d2479edc650/en/Attachments/obsidian-graph-view.png)

## 12주 뒤, 발표 24개

혼자였다면 잊었을 것들이
**함께 하는 세컨드브레인**으로 남는다

<!--
이 장에서 잠깐 멈추기. 화면의 점 하나가 노트 하나, 선이 연결.
12주 × 2명 = 24개.
-->

---

## 이번 주에 할 일

1) **옵시디언 설치**
2) **깃허브 가입** (github.com)
3) 각자 **주제** 선정
4) 다음 모임 날짜 선정

옵시디언 세팅 · 깃허브 연결 · 깃허브 데스크톱 세팅은
다음 모임에서 **화면 공유하며 같이 진행**

### AI 시대 공부하며 살아남자!

---

## [참고 1] 깃허브 연결과 보관함

1. **GitHub Desktop** 설치 → 각자 **본인 계정**으로 로그인
2. File → **Clone repository** → 초대받은 저장소 선택
   - 저장 위치는 OneDrive·드롭박스·기존 보관함 **밖으로**
3. Repository settings → **Ignored files**에 `.obsidian/` 입력
   - 저장소마다 한 번만. 내 옵시디언 설정이 올라가지 않게 함
4. 옵시디언 → 보관함 관리 → **폴더를 보관함으로 열기**
   - 발표 폴더 하나가 아니라 **저장소 폴더 전체**를 선택
5. 공개 저장소에는 빈 파일 `.nojekyll` 추가 (한 번만)

---

## [참고 2] 옵시디언 설정

| 설정 위치 | 항목 | 바꿀 값 |
| --- | --- | --- |
| 커뮤니티 플러그인 | **Marp Slides** (samuele-cozzi) | 설치 후 활성화 |
| Marp Slides | HTML Export Mode | **bespoke** |
| 파일 및 링크 | 위키링크 사용 | **끄기** |
| 파일 및 링크 | 새 링크 형식 | **파일 기준 상대 경로** |
| 파일 및 링크 | 새 첨부 파일을 생성할 위치 | **현재 파일과 같은 폴더** |

---

## [참고 3] 수정 및 반영 순서

- 수정 및 반영 순서
	1. (GitHub Desktop) **Fetch origin → Pull (필요시)**
	2. (Obsidian) **수정 → Export HTML**
	3. (GitHub Desktop) **Commit → Push**
- 노트를 옮기거나 이름을 바꾸면 **옛 HTML 파일은 직접 삭제**

<!--
새 링크 형식을 '보관함 절대 경로'로 두지 않기. 보관함 맨 바깥에 있는 노트를 내보낼 때 노트가 지워질 수 있음.
-->

---

## [참고 4] 한 줄씩 나오게 하기

| 이렇게 쓰면 | 발표할 때 |
| --- | --- |
| `- 내용` | 한꺼번에 보임 |
| `* 내용` | 누를 때마다 **한 줄씩** |
| `1. 내용` | 번호, 한꺼번에 보임 |
| `1) 내용` | 번호, **한 줄씩** |

- 슬라이드마다 섞어 써도 됨. **중요한 장에만** 쓰기
- 옵시디언 미리보기와 PDF에서는 한꺼번에 보임 → **내보낸 HTML에서 확인**
- 표와 그림에는 적용 안 됨

---

## [참고 5] 그리면서 발표하기

| | Zenbook Duo + 펜 | 아이패드 + 애플펜슬 |
| --- | --- | --- |
| 준비 | **ZoomIt** 설치 (무료) | **Export PDF** → 아이패드로 보내기 |
| 발표 화면 | 크롬에서 HTML 열기 | 필기 앱에서 PDF 열기 |
| Meet 공유 | PC에서 **전체 화면** 공유 | 아이패드로도 입장 → **화면 공유** |
| 그리기 | `Ctrl+2` → 펜으로 쓰기, `Esc`로 끝내기 | 애플펜슬로 바로 쓰기 |
| 한 줄씩 나오기 | 됨 | 안 됨 |

- Zenbook: **탭만 공유하면 그린 것이 안 보임**
- 아이패드: **마이크·소리 끄기** (울림 방지), **방해금지 모드** 켜기 (알림 가리기)


