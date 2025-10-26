# 🎨 PicoArt v4

AI 아트 스타일 변환 웹 애플리케이션 - 완전 새 버전

## ✨ 주요 개선사항

### v4의 새로운 기능
- ✅ **완벽한 API 통신**: predictionId 명확하게 반환
- ✅ **실시간 디버깅**: 모든 단계를 콘솔에서 확인 가능
- ✅ **향상된 UI**: 더 세련된 디자인과 애니메이션
- ✅ **상세한 로깅**: 문제 발생 시 정확한 원인 파악
- ✅ **에러 처리 강화**: 모든 단계에서 에러 핸들링

### 이전 버전과의 차이점
- ❌ v3: `predictionId=undefined` 문제 발생
- ✅ v4: `predictionId`를 명확하게 반환하는 구조

## 📁 파일 구조

```
picoart-v4/
├── index.html          # 프론트엔드 (디버깅 기능 포함)
├── api/
│   ├── convert.js      # 변환 API (predictionId 명확 반환)
│   └── status.js       # 상태 확인 API
├── vercel.json         # Vercel 설정
└── README.md           # 이 파일
```

## 🚀 배포 방법

### 1단계: GitHub에 새 저장소 생성

1. GitHub 웹사이트 접속
2. "New repository" 클릭
3. 저장소 이름: `picoart-v4`
4. Public으로 설정
5. "Create repository" 클릭

### 2단계: 로컬에서 Git 초기화

```bash
# picoart-v4 폴더로 이동
cd C:\Users\user\Desktop\picoart\picoart-v4

# Git 초기화
git init
git add .
git commit -m "Initial commit: PicoArt v4"

# GitHub 저장소와 연결
git remote add origin https://github.com/jeongwoo78/picoart-v4.git
git branch -M main
git push -u origin main
```

### 3단계: Vercel에 배포

#### 방법 A: Vercel 웹사이트에서 배포
1. https://vercel.com 접속
2. "New Project" 클릭
3. GitHub 저장소 `picoart-v4` 선택
4. "Deploy" 클릭
5. 완료!

#### 방법 B: GitHub Desktop 사용
1. GitHub Desktop 열기
2. "Add" → "Add Existing Repository"
3. `C:\Users\user\Desktop\picoart\picoart-v4` 선택
4. "Publish repository" 클릭
5. Vercel이 자동으로 감지하여 배포

## 🧪 테스트 방법

### 1. 로컬 테스트 (선택사항)

```bash
# HTTP 서버 실행 (Python이 설치되어 있다면)
python -m http.server 8000

# 브라우저에서 열기
# http://localhost:8000
```

### 2. 배포 후 테스트

1. Vercel 배포 URL 접속 (예: `https://picoart-v4.vercel.app`)
2. F12를 눌러 개발자 도구 열기
3. Console 탭에서 디버그 로그 확인
4. Replicate API 토큰 입력
5. 사진 업로드
6. 스타일 선택
7. 변환 시작!

## 🔧 문제 해결

### API 토큰 발급
https://replicate.com/account/api-tokens

### 디버그 모드
- 페이지 하단에 디버그 정보가 자동으로 표시됩니다
- Console 탭에서 모든 API 호출을 확인할 수 있습니다

### 주요 확인 사항

#### ✅ convert API 응답 확인
```json
{
  "predictionId": "abc123...",
  "status": "starting",
  "message": "Prediction created successfully"
}
```

#### ✅ status API 호출 확인
```
/api/status?predictionId=abc123&apiToken=r8_xxx
```

#### ❌ 만약 여전히 404 에러가 발생한다면
1. Vercel 대시보드에서 Functions 탭 확인
2. `api/convert.js`와 `api/status.js`가 배포되었는지 확인
3. 빌드 로그 확인

## 💰 비용 정보

- Replicate 크레딧: 변환 1회당 약 $0.0059
- $10로 약 1,700회 변환 가능
- Vercel: 무료 (Hobby 플랜)

## 📊 기술 스택

- **프론트엔드**: HTML5, CSS3, Vanilla JavaScript
- **백엔드**: Vercel Serverless Functions (Node.js)
- **AI 모델**: Replicate - fofr/style-transfer
- **호스팅**: Vercel

## 🎯 주요 특징

1. **실시간 디버깅**
   - 모든 API 호출을 Console에서 확인
   - 페이지 하단에 디버그 정보 표시

2. **명확한 에러 메시지**
   - 각 단계에서 발생하는 에러를 명확하게 표시
   - 해결 방법 제시

3. **단계별 진행 상태**
   - 변환 진행률을 퍼센트로 표시
   - 각 단계마다 상태 메시지 표시

## 📝 업데이트 내역

### v4.0 (2025-10-27)
- ✨ 완전히 새로 작성된 코드
- 🔧 predictionId 반환 문제 완전 해결
- 🎨 향상된 UI/UX
- 🐛 디버깅 기능 추가
- 📊 상세한 로깅 시스템

## 🆘 지원

문제가 발생하면:
1. Console 탭의 에러 메시지 확인
2. Debug 정보 확인
3. Vercel 대시보드의 Functions 로그 확인

---

**Made with ❤️ by jeongwoo78**
