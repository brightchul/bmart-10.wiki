# Directory 구조

프론트엔드의 폴더 구조는 다음과 같습니다.

```bash
├── config    # webpack, babel 등 설정 파일
├── public    # build에 사용할 html등 정적 파일
│   └── asset
├── scripts   # 명령에 사용되는 scripts 파일들
└── src
    ├── components  # 컴포넌트
    ├── constants   # 사용하는 상수
    ├── contexts    # 전역상태관리와 custom hooks
    ├── fetch       # API 통신을 위한 함수
    ├── pages       # 페이지 컴포넌트 (routing을 위한)
    ├── stylesheets # 공용 스타일 속성
    ├── types       # 타입 정의
    └── utils       # 유틸성 함수들
```