# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 언어 및 커뮤니케이션 규칙

- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성
- **커밋 메시지**: 한국어로 작성
- **문서화**: 한국어로 작성
- **변수명/함수명**: 영어 (코드 표준 준수)

---

## 프로젝트 개요

HTML, CSS, JavaScript, TailwindCSS를 사용하는 **정적 개발자 웹 이력서** 프로젝트다. 빌드 도구 없이 브라우저에서 직접 실행된다.

---

## 개발 및 실행 방법

### 로컬 서버 실행

빌드 도구가 없으므로 정적 파일 서버를 사용한다.

```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx 사용)
npx serve .

# VS Code라면 Live Server 확장 사용 권장
```

브라우저에서 `http://localhost:8080/resume/` 로 접속.

### TailwindCSS

CDN 방식을 기본으로 사용한다. CLI 빌드가 필요한 경우:

```bash
# 설치
npm install -D tailwindcss
npx tailwindcss init

# 빌드 (watch 모드)
npx tailwindcss -i ./resume/style.css -o ./resume/output.css --watch
```

---

## 아키텍처

### 구조

```
resume/
├── index.html      # 단일 페이지, 모든 섹션 포함
├── style.css       # TailwindCSS @layer 커스텀 스타일, 애니메이션
├── main.js         # 스크롤 애니메이션, 다크 모드, 네비게이션 동작
└── assets/
    ├── profile.jpg
    └── icons/
```

### 핵심 설계 원칙

- **단일 HTML 파일**: `index.html` 하나에 모든 섹션을 순서대로 배치. JavaScript로 섹션 간 이동.
- **레이아웃**: 사이드바(프로필·기술스택) + 메인 콘텐츠(경력·프로젝트·학력) 2단 구조. 모바일에서는 1단으로 전환.
- **다크 모드**: TailwindCSS `dark:` 접두사 방식. `<html>` 태그에 `dark` 클래스를 `main.js`에서 토글.
- **스크롤 애니메이션**: `IntersectionObserver` API를 사용해 섹션이 뷰포트에 진입할 때 등장 효과 적용.
- **인쇄/PDF**: `@media print` CSS로 네비게이션·버튼을 숨기고 A4 단일 컬럼으로 재배치.

### 이력서 섹션 순서

1. 헤더 (이름, 직함, 연락처)
2. 자기소개 (About)
3. 기술 스택 (Skills)
4. 경력 (Experience)
5. 프로젝트 (Projects)
6. 학력 (Education)
7. 자격증 / 수상 (Certifications)

---

## 배포

GitHub Pages 기준:

```bash
# gh-pages 브랜치로 배포
git subtree push --prefix resume origin gh-pages
```

Netlify는 `resume/` 폴더를 퍼블리시 디렉토리로 지정.

---

## 커밋 메시지 규칙

```
<타입>: <변경 내용 요약>

예시:
feat: 프로젝트 섹션 카드 UI 추가
fix: 모바일 네비게이션 겹침 버그 수정
style: 다크 모드 색상 대비 개선
chore: TailwindCSS CLI 빌드 설정 추가
```
