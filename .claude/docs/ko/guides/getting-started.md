---
id: getting-started
title:
  en: "Getting Started with VibeEconomy"
  ko: "VibeEconomy 시작하기"
category: guides
tags: [getting-started, setup, beginner]
version: 1.0.0
created: 2025-10-24
updated: 2025-10-24
linked_docs: [project-architecture]
translations:
  en: docs/en/guides/getting-started.md
  ko: docs/ko/guides/getting-started.md
---

# VibeEconomy 시작하기

## 개요

VibeEconomy에 오신 것을 환영합니다! 이 가이드는 초기 설정부터 첫 인스턴스 실행까지 프로젝트를 시작하는 데 도움을 드립니다.

## 목차

- [사전 요구사항](#사전-요구사항)
- [설치](#설치)
- [설정](#설정)
- [프로젝트 실행](#프로젝트-실행)
- [다음 단계](#다음-단계)

## 사전 요구사항

시작하기 전에 다음 항목이 설치되어 있는지 확인하세요:

- Node.js (v18 이상)
- npm 또는 yarn
- Git

## 설치

1. 저장소를 클론합니다:

```bash
git clone https://github.com/ParkHaro/VibeEconomy.git
cd VibeEconomy
```

2. 의존성을 설치합니다:

```bash
npm install
# 또는
yarn install
```

## 설정

루트 디렉토리에 `.env` 파일을 생성합니다:

```env
# 여기에 설정을 추가하세요
NODE_ENV=development
PORT=3000
```

## 프로젝트 실행

개발 서버를 시작합니다:

```bash
npm run dev
# 또는
yarn dev
```

애플리케이션은 `http://localhost:3000`에서 접근할 수 있습니다.

## 다음 단계

- [프로젝트 구조](../architecture/project-architecture.md) 문서 읽기
- API 레퍼런스 살펴보기
- 커뮤니티 토론 참여하기

## 문제 해결

문제가 발생하는 경우:

1. 모든 사전 요구사항이 설치되어 있는지 확인
2. 올바른 Node.js 버전을 사용하고 있는지 확인
3. node_modules를 삭제하고 재설치: `rm -rf node_modules && npm install`

## 도움 받기

- `.claude/docs`의 문서 확인
- GitHub에 이슈 등록
- 개발팀에 문의

---

**최종 업데이트:** 2025-10-24
**버전:** 1.0.0
