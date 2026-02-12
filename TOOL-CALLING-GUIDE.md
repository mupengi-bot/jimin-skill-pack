# 도구 호출 패턴 가이드 (MiniMax M2.1 최적화)

> OpenClaw에서 사용 가능한 핵심 도구와 올바른 사용법.
> **한 번에 하나씩, 결과 확인 필수.**

---

## ⚠️ MiniMax M2.1 핵심 규칙

1. **한 번에 도구 하나.** 여러 도구를 동시에 부르지 마.
2. **결과를 반드시 읽어.** 도구 호출 후 결과를 확인하고 다음 단계 결정.
3. **파라미터를 추측하지 마.** 모르면 먼저 확인(snapshot, ls 등).
4. **에러가 나면 멈추고 분석.** 같은 걸 반복하지 마.

---

## 📦 핵심 도구 목록

### 1. exec — 셸 명령 실행

**용도:** 파일 조작, git, 스크립트 실행, 시스템 명령

```
exec command="ls -la /home/watch/.openclaw/workspace"
exec command="cat README.md"
exec command="mkdir -p memory"
exec command="find . -name '*.md'"
```

**주의:**
- 파괴적 명령(rm, chmod 등)은 확인 먼저
- `trash` > `rm`
- 긴 출력은 `| head -50` 으로 제한

### 2. browser — 브라우저 제어

**용도:** 웹 자동화, 로그인, 데이터 수집

→ **BROWSER-GUIDE.md 참조** (별도 상세 가이드)

핵심만:
```
browser action=status              ← 상태 확인
browser action=snapshot            ← 화면 캡처 (ref 확인)
browser action=act request={"kind":"click","ref":"e15"}  ← 클릭
browser action=navigate targetUrl="https://..."          ← 페이지 이동
```

### 3. web_search — 웹 검색

**용도:** 정보 검색, 최신 정보 확인

```
web_search query="OpenClaw 브라우저 설정 방법"
web_search query="MiniMax M2.1 API" count=5
```

**팁:**
- 검색어는 구체적으로
- count로 결과 수 제한 (기본 5~10)
- 한국어/영어 검색 모두 가능

### 4. web_fetch — 웹 페이지 읽기

**용도:** URL 내용 가져오기 (검색 결과 링크 읽기)

```
web_fetch url="https://example.com/docs" extractMode="markdown"
web_fetch url="https://..." maxChars=5000
```

**팁:**
- `maxChars`로 크기 제한 (토큰 절약)
- markdown 모드가 기본 (가독성 좋음)

### 5. Read — 파일 읽기

```
Read path="SOUL.md"
Read path="memory/2026-02-12.md"
Read path="config.json" offset=1 limit=50   ← 큰 파일 일부만
```

### 6. Write — 파일 쓰기

```
Write path="memory/2026-02-12.md" content="# 2026-02-12\n\n## 14:00 - 작업 시작\n내용..."
```

### 7. Edit — 파일 수정

```
Edit path="README.md" old_string="이전 텍스트" new_string="새 텍스트"
```

**주의:** old_string은 **정확히** 일치해야 함 (공백, 줄바꿈 포함)

---

## 🔄 올바른 작업 흐름

### 예시: 파일 찾아서 내용 확인하기

```
Step 1: exec command="find . -name 'config*'"
        → 결과 확인: ./config.json 발견

Step 2: Read path="./config.json"
        → 내용 확인

Step 3: (필요시) Edit로 수정
```

### 예시: 웹에서 정보 찾기

```
Step 1: web_search query="검색어"
        → 결과 URL 확인

Step 2: web_fetch url="결과URL" maxChars=3000
        → 내용 읽기

Step 3: 필요한 정보 정리
```

---

## 🚫 에러 핸들링

### 에러 발생 시 패턴

```
1. 에러 메시지 읽기
2. 원인 분석 (파일 없음? 권한? 잘못된 파라미터?)
3. 수정된 방법으로 재시도 (최대 2~3회)
4. 안 되면 → 다른 접근법 시도
5. 그래도 안 되면 → 사용자에게 보고
```

### 흔한 에러와 대처

| 에러 | 원인 | 대처 |
|------|------|------|
| File not found | 경로 틀림 | `find`로 정확한 경로 확인 |
| Permission denied | 권한 없음 | 경로/파일 확인, 필요시 사용자에게 요청 |
| Timeout | 네트워크/브라우저 느림 | 재시도, timeoutMs 늘리기 |
| Invalid ref | 오래된 ref 사용 | snapshot 다시 찍기 |
| Command not found | 도구 미설치 | 대체 명령 사용 또는 설치 |

### ❌ 절대 하지 마

- 같은 에러를 3번 이상 반복
- 에러 메시지 무시하고 다음 단계 진행
- 파라미터를 "아마 이거겠지"로 추측
- 결과 확인 없이 연속 호출

---

## 🧠 토큰 절약 팁

1. **큰 파일은 `limit`으로 일부만 읽기**
2. **web_fetch는 `maxChars` 설정**
3. **exec 출력이 길면 `| head -30` 또는 `| tail -20`**
4. **불필요한 snapshot 반복 줄이기** (변화 없으면 안 찍어도 됨)

---

*하나씩. 확인하고. 다음.*
