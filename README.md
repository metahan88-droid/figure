<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# 나만의 피규어 생성기

AI를 활용하여 캐릭터 이미지를 실사 같은 피규어로 변환해주는 웹 애플리케이션입니다.

View your app in AI Studio: https://ai.studio/apps/drive/1Sadc-3ZlOSBktAdlUNwoFmkTHObbAwF_

## 시작하기

**필수 요구사항:** Node.js

### 로컬에서 실행하기

1. 의존성 설치:
   ```bash
   npm install
   ```

2. Gemini API 키 설정:
   - `.env.local` 파일을 열고 `GEMINI_API_KEY`를 실제 Gemini API 키로 교체하세요
   - API 키는 [Google AI Studio](https://aistudio.google.com/apikey)에서 발급받을 수 있습니다

3. 개발 서버 실행:
   ```bash
   npm run dev
   ```

4. 브라우저에서 http://localhost:3000 접속

## 주요 기능

- 캐릭터 이미지 업로드 (PNG, JPG, WEBP)
- AI 기반 1/7 스케일 피규어 이미지 생성
- 현실적인 배치 (컴퓨터 책상 위)
- 패키지 박스 포함 완성도 높은 이미지

## 프로젝트 구조

```
.
├── App.tsx                 # 메인 React 컴포넌트
├── index.tsx              # 애플리케이션 엔트리 포인트
├── index.html             # HTML 템플릿
├── services/
│   └── geminiService.ts   # Gemini API 연동
├── utils/
│   └── fileUtils.ts       # 파일 처리 유틸리티
└── .env.local             # 환경 변수 (API 키)
