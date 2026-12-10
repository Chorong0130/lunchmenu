<div align="center">

# 🍱 lunchmenu

**`!lunch` 한 번으로 이번 주 학식을 디스코드에 띄워 주는 봇**

![Python](https://img.shields.io/badge/Python%203.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![discord.py](https://img.shields.io/badge/discord.py-5865F2?style=flat-square&logo=discord&logoColor=white)
![BeautifulSoup4](https://img.shields.io/badge/BeautifulSoup4-8BAA5B?style=flat-square)
![requests](https://img.shields.io/badge/requests-2E5E4E?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-3DA639?style=flat-square&logo=opensourceinitiative&logoColor=white)

</div>

> 대진대학교 학식 페이지를 긁어서, 디스코드에서 `!lunch` 한 번으로 이번 주 식단을 채널에 띄워 주는 봇입니다.

```
!lunch
[중식]  월: ...  화: ...  수: ...  목: ...  금: ...
[석식]  월: ...  화: ...  수: ...  목: ...  금: ...
```

---

## 🔁 동작 방식

```mermaid
sequenceDiagram
    autonumber
    participant U as 디스코드 사용자
    participant B as LunchMenu.py
    participant D as 대진대 학식 페이지

    U->>B: !lunch
    B->>D: requests.get(학식 페이지)
    D-->>B: HTML
    B->>B: BeautifulSoup 파싱
    Note over B: tr 순회 · th 식사 구분<br/>td 요일별 셀
    B-->>U: 주간 식단 메시지 전송
```

1. `requests`로 학식 페이지(`https://www.daejin.ac.kr/daejin/6396/subview.do`) HTML을 가져옵니다.
2. `BeautifulSoup`으로 표 행(`<tr>`)을 순회하며 식사 구분(`<th>`)과 요일별 셀(`<td>`)을 나눕니다.
3. 디스코드 메시지가 `!lunch`이면 정리한 표를 해당 채널로 보냅니다.

## ▶️ 사용법

1. Python 3.10 이상

2. 의존성 설치

   ```bash
   pip install -r requirements.txt
   ```

3. [Discord Developer Portal](https://discord.com/developers/applications)에서 봇을 만들고 **MESSAGE CONTENT INTENT**를 켠 뒤, `LunchMenu.py`의 `TOKEN` 값을 발급받은 봇 토큰으로 바꿉니다.

   ```python
   TOKEN = 'Discord Bot Token'   # ← 본인 봇 토큰으로 교체
   ```

4. 봇을 서버에 초대하고 실행한 뒤, 채널에서 `!lunch`를 입력합니다.

   ```bash
   python LunchMenu.py
   ```

## 🗂 프로젝트 구조

```
lunchmenu/
├── LunchMenu.py       크롤링(crawl_data) + 디스코드 이벤트 처리
├── requirements.txt   discord.py · requests · beautifulsoup4
└── LICENSE            MIT
```

## ⚠️ 참고

- 봇 토큰은 절대 커밋하지 마세요. 이 저장소의 `TOKEN` 값은 자리표시자입니다.
- 학교 홈페이지의 표 구조가 바뀌면 파싱이 깨집니다. 그때는 `crawl_data()`의 `find_all('tr')`과 `<th>` 처리 부분을 확인하면 됩니다.

## 🧱 기술 스택

`Python` · `discord.py` · `requests` · `BeautifulSoup4`

## 📄 라이선스

MIT © 2024–2026 윤수인 (Chorong0130)
