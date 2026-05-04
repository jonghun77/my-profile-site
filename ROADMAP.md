# 개발자 웹 이력서 개발 로드맵

## 프로젝트 개요

HTML, CSS, JavaScript, TailwindCSS를 사용하여 정적 개발자 웹 이력서를 제작한다.

---

## 기술 스택

- **HTML5** — 시맨틱 마크업 구조
- **CSS3** — 커스텀 스타일 및 애니메이션
- **JavaScript (Vanilla)** — 인터랙션 및 동적 요소
- **TailwindCSS** — 유틸리티 기반 반응형 레이아웃

---

## 디렉토리 구조

```
resume/
├── index.html
├── style.css
├── main.js
└── assets/
    ├── profile.jpg
    └── icons/
```

---

## 구현 단계

### Phase 1 — 프로젝트 셋업
- [ ] 디렉토리 및 파일 생성
- [ ] TailwindCSS CDN 연결 (또는 CLI 빌드 설정)
- [ ] 기본 HTML 보일러플레이트 작성

### Phase 2 — 레이아웃 설계
- [ ] 전체 페이지 레이아웃 (사이드바 + 메인 콘텐츠 구조)
- [ ] 반응형 그리드 / 플렉스 설정
- [ ] 색상 팔레트 및 타이포그래피 정의

### Phase 3 — 섹션별 콘텐츠 구현

#### 3-1. 헤더 / 프로필
- [ ] 이름, 직함(예: Frontend Developer)
- [ ] 프로필 이미지
- [ ] 연락처 (이메일, GitHub, LinkedIn)

#### 3-2. 자기소개 (About)
- [ ] 2~3문장의 간결한 소개 문구

#### 3-3. 기술 스택 (Skills)
- [ ] 언어: HTML, CSS, JavaScript, TypeScript
- [ ] 프레임워크: React, Vue 등
- [ ] 도구: Git, Figma, VS Code 등
- [ ] 숙련도 표시 (프로그레스 바 또는 태그 형태)

#### 3-4. 경력 (Experience)
- [ ] 회사명, 직책, 재직 기간
- [ ] 주요 업무 및 성과 (불릿 포인트)

#### 3-5. 프로젝트 (Projects)
- [ ] 프로젝트명, 기술 스택, 설명
- [ ] GitHub 링크 또는 라이브 데모 링크
- [ ] 썸네일 이미지 (선택)

#### 3-6. 학력 (Education)
- [ ] 학교명, 전공, 졸업연도

#### 3-7. 자격증 / 수상 (Certifications)
- [ ] 자격증명, 취득 기관, 취득일

### Phase 4 — 인터랙션 및 UX
- [ ] 스크롤 애니메이션 (섹션 등장 효과)
- [ ] 네비게이션 메뉴 (스크롤 이동)
- [ ] 다크 모드 토글
- [ ] 인쇄 / PDF 저장 버튼

### Phase 5 — 반응형 및 최적화
- [ ] 모바일 / 태블릿 / 데스크탑 대응
- [ ] 이미지 최적화
- [ ] 접근성(a11y) 점검 (alt 태그, ARIA)

### Phase 6 — 배포
- [ ] GitHub Pages 또는 Netlify 배포
- [ ] 커스텀 도메인 연결 (선택)

---

## 이력서 콘텐츠 (샘플)

| 항목 | 내용 |
|------|------|
| 이름 | 홍길동 |
| 직함 | Frontend Developer |
| 이메일 | hong@example.com |
| GitHub | github.com/honggildong |
| 경력 | 3년 |
| 주요 기술 | React, JavaScript, TailwindCSS |

---

## 마일스톤

| 단계 | 목표 | 예상 소요 시간 |
|------|------|---------------|
| Phase 1~2 | 셋업 및 레이아웃 | 1일 |
| Phase 3 | 섹션 콘텐츠 구현 | 2~3일 |
| Phase 4~5 | 인터랙션 및 반응형 | 1~2일 |
| Phase 6 | 배포 | 0.5일 |

**총 예상 기간: 4~6일**
