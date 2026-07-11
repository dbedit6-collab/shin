# Shin Project 설계 문서

이 저장소는 Shin 프로젝트의 설계 산출물을 관리합니다.

## 폴더 구조

```
docs/
├── 01-requirements/         # 요구사항 정의서
│   └── requirements.md
├── 02-process-map/          # 프로세스 맵 (업무 흐름도)
│   └── process-map.md
├── 03-dfd/                  # DFD (데이터 흐름도)
│   ├── dfd-level0.md        # Context Diagram (Level 0)
│   └── dfd-level1.md        # Level 1 상세
├── 04-screen-definition/    # 화면정의서
│   └── screen-definition.md
└── 05-erd/                  # ERD (데이터베이스 설계, 필요시)
    └── erd.md
```

## 작성 순서 (권장)

1. **요구사항 정의서** → 뭘 만들지 정리
2. **프로세스 맵** → 업무가 어떤 순서로 흘러가는지
3. **DFD** → 데이터가 어디서 와서 어디로 가는지
4. **화면정의서** → 실제 화면 단위로 UI/기능 정의
5. **ERD** → 데이터베이스 테이블 설계 (필요한 경우)

## 문서 규칙

- 모든 다이어그램은 **Mermaid** 문법으로 작성합니다. GitHub에서 마크다운 파일을 열면 자동으로 그림으로 렌더링됩니다.
- 파일명은 영문 소문자 + 하이픈(-)을 사용합니다.
- 문서 수정 시 상단의 "개정 이력" 표에 기록합니다.
