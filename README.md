# 나의 할 일 — 배포 가이드

## GitHub에 올리기

1. github.com 로그인
2. 우측 상단 **+** → **New repository**
3. Repository name: `my-todo`
4. **Create repository** 클릭
5. 이 폴더 안 파일들을 모두 업로드
   - **Add file → Upload files** 클릭
   - 파일 전체 드래그 앤 드롭
   - **Commit changes** 클릭

## Vercel로 배포하기

1. vercel.com 접속 → **Sign Up with GitHub**
2. **Add New Project**
3. `my-todo` 저장소 선택 → **Import**
4. 설정 그대로 두고 **Deploy** 클릭
5. 1분 후 `https://my-todo-xxx.vercel.app` 같은 URL 생성!

## 아이폰 홈 화면에 추가

1. Safari에서 Vercel URL 열기
2. 하단 공유 버튼 (□↑) 탭
3. **홈 화면에 추가** 선택
4. 완료 — 진짜 앱처럼 전체화면으로 실행돼요 📱

## 나중에 업데이트할 때

코드 수정 후 GitHub에 파일 다시 업로드하면
Vercel이 자동으로 재배포해요. (별도 작업 불필요)
