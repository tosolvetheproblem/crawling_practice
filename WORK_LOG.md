# 크롤링 학습 작업 로그

학습 계획: [python_crawling_study.md](python_crawling_study.md)
연습 사이트: https://books.toscrape.com/

## 진행 현황

| 단계 | 내용 | 상태 |
|---|---|---|
| 1단계 | 환경 준비, 사이트 구조 확인 | 완료 |
| 2단계 | 페이지 1개에서 제목·가격 추출 | 완료 |
| 3단계 | 3페이지 수집 → books.csv 저장 | 완료 |
| 4단계 | pandas로 데이터 정제 | 다음 차례 |
| 5단계 | 별점별 평균 가격 분석 | 예정 |

---

> 시각은 한국 시간(KST) 기준입니다. 파일이 만들어진 시각과 게시 기록에서 가져왔습니다.
> `~`가 붙은 항목은 정확한 기록이 없어 앞뒤 기록으로 추정한 시각입니다.

## 2026-11-25 (수) 밤

### 1단계: 환경 준비와 구조 보기
- **19:30** 학습 계획 `python_crawling_study.md` 작성
- **19:36** 환경 확인: Python 3.14.7. `requests`는 설치되어 있었고 `bs4`는 없었음
- **19:36** 프로젝트 폴더에 가상환경 `.venv` 생성 (시스템 Python은 그대로 둠)
  - 설치: `requests 2.34.2`, `beautifulsoup4 4.15.0`, `pandas 3.1.1`
- **19:40** 작성: `step1_structure.py` (robots.txt 확인, 첫 번째 책의 HTML 구조 출력)
  - robots.txt 응답 404 → 별도 수집 제한 없음
  - 한 페이지당 `article.product_pod` 20개 확인
- **~19:45** 맥에서는 F12가 동작하지 않음 → `Cmd+Option+I` 또는 우클릭 → "검사"로 해결
- **~20:15** 사용자가 브라우저 개발자 도구로 구조 확인 완료

### 2단계: 페이지 하나에서 데이터 뽑기
- **20:19** 작성: `first_crawler.py`
  - md 원본 코드에서 바꾼 점: `res.encoding = "utf-8"` 추가
  - 이유: requests가 인코딩을 잘못 추측해 `£`가 `Â£`로 깨짐
- **~20:25** 크롤링의 기본 흐름을 정리함: **가져오기(requests) → 찾기(BeautifulSoup) → 저장하기(csv)**
- **~20:40** 사용자가 터미널에서 직접 실행해 책 20권 출력 확인

### 3단계: 여러 페이지 수집 후 CSV 저장
- **20:45** 작성: `crawler.py` (1~3페이지, 요청 사이 1초 대기, 인코딩 지정 추가)
- **20:48** 사용자가 직접 실행 → `books.csv` 생성
  - 61줄 = 머리글 1줄 + 책 60권 → 정상
- 오늘 밤 학습 시간: 약 1시간 20분 (19:30 ~ 20:48)

## 2026-11-26 (목) 오전

### 학습용 페이지 제작
- **~08:45** 4·5단계 코드를 임시 폴더에서 60권 데이터로 미리 실행해 동작 확인 (작업 폴더에는 아직 `clean.py`가 없음)
  - 별점별 평균 가격: 1점 £34.31 / 2점 £33.87 / 3점 £38.81 / 4점 £35.53 / 5점 £32.48
  - 별점과 가격 사이에 뚜렷한 관계 없음
- **08:48** 작성: `study_page/index.html` (08:57에 `docs/index.html`로 이동)
  - 내용: 3단계 동작 그림(버튼으로 전환), 학습 순서, 1~5단계 코드, 실행 방법, 오류 해결, 수집 에티켓, 체크리스트
- **08:49** 게시: https://claude.ai/artifact/2YongLFQHMUdSQ9aeFeEn9 (현재 본인만 볼 수 있음)

### 작업 로그
- **08:51** `WORK_LOG.md` 작성
- **08:53** 타임스탬프 추가
- **08:54** `CLAUDE.md` 작성: 설명 방식, 코드 작성, 실행 안내, 로그 규칙 정리

### GitHub Pages 게시
- **08:57** 페이지를 `docs/index.html`로 옮기고 `README.md`, `.gitignore`(.venv 제외) 추가
  - `CLAUDE.md`의 경로에서 맥 사용자 이름을 지우고 `~`로 바꿈
- **~08:58** `crawling_practice` 폴더를 별도 git 저장소로 만듦 (기존 git 루트가 홈 폴더 전체였기 때문)
  - 이 저장소의 커밋 이메일만 GitHub 익명 주소(noreply)로 설정. 전역 설정은 그대로 둠
- **~08:58** GitHub `tosolvetheproblem/crawling_practice`(공개)에 올리고 Pages를 `main` 브랜치의 `/docs`로 설정
- **08:58** 배포 완료 확인 (HTTP 200): https://tosolvetheproblem.github.io/crawling_practice/

### 소스 코드 주석 강화
- **09:09** `step1_structure.py`, `first_crawler.py`, `crawler.py` 주석 보강
  - 파일 맨 위에 안내 추가: 목적, 실행 방법, 실행 결과, 이 파일에서 배우는 것
  - 각 부분이 크롤링 ① 가져오기 ② 찾기 ③ 저장하기 중 어디인지 표시
  - 줄마다 "왜 이렇게 하는지" 설명 추가 (예: `extend`와 `append` 차이, 404를 오류가 아닌 "끝" 신호로 처리하는 이유)
  - 직접 해볼 `[실습]` 표시 추가 (인코딩 끄기, 별점 출력, 50페이지 전체 수집)
  - 확인: 코드 자체는 바뀌지 않음(AST 비교). 세 파일 모두 이전과 같은 결과, 새로 만든 books.csv도 기존 파일과 동일

---

## 파일 목록

| 파일 | 설명 |
|---|---|
| `python_crawling_study.md` | 2시간 학습 계획 (원본) |
| `step1_structure.py` | 1단계: robots.txt와 HTML 구조 확인 |
| `first_crawler.py` | 2단계: 1페이지 20권 출력 |
| `crawler.py` | 3단계: 3페이지 60권 → books.csv |
| `books.csv` | 수집 결과 (60권) |
| `docs/index.html` | 학습용 페이지 (GitHub Pages) |
| `README.md` | 저장소 소개 |
| `CLAUDE.md` | Claude 작업 스타일 규칙 |
| `WORK_LOG.md` | 작업 로그 (타임스탬프) |
| `.venv/` | 가상환경 (git에 올리지 않는 것이 좋음) |

## 다음에 할 일 (11/26 오전)
1. 터미널에서 폴더 이동 → `source .venv/bin/activate`
2. 4단계: `clean.py` 작성·실행 → `books_clean.csv` 생성
3. 5단계: 별점별 평균 가격 확인
4. (선택) `range(1, 4)`를 `range(1, 51)`로 바꿔 1,000권 전체 수집

---

## 2026-11-30 (월) — Steam API 크롤러 프로젝트 시작

### 수집 대상 변경
- **~오전** 메이플스토리 대신 Steam으로 수집 대상 변경 결정 (회의)
- **~오전** 수집 대상 게임 20개 목록 확정 (`게임 유저 댓글 데이터 수집.md`)
- **~오전** 수집 데이터 스펙 작성: API 컬럼·필터링·라벨링 계획 (`PaperBird_유저반응모니터링_수집데이터.md`)
- **~오전** 에이전트 프롬프트 작성 (`paperbird_steam_agent.md`)

### PaperBird 레포 티켓
- **~오전** #35 `[fullstack] Steam app_ids.csv 구성 및 API 단건 호출 검증` (S) 생성
- **~오전** #36 `[fullstack] Steam 게임 리뷰 수집기 구현 (20개 게임, CSV 출력)` (M) 생성

### 학습 페이지
- **~오전** `docs/steam.html` 작성 — Steam Web API, cursor 페이지네이션, SHA-256 해시, 게임 20개 목록, 작업 순서

## 다음에 할 일 (11/30~)
1. PaperBird #35: `app_ids.csv` 20개 작성 & API 단건 호출 검증
2. PaperBird #36: `collect_steam.py` 구현 → 1개 게임 시험 수집
3. `docs/steam.html` commit → GitHub Pages 배포 확인
4. 전체 20개 게임 수집 실행
