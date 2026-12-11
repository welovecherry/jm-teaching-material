# jm-teaching-material

강사 **정민홍**의 강의 교안 모노레포. 강의별 폴더로 교안을 관리한다.
제작 규칙·워크플로우는 [`CLAUDE.md`](./CLAUDE.md) 참고.

## 폴더명 규칙
`YY-MM-토픽-형태` — 시작 년(2자리)-월 프리픽스 + 영문 kebab-case (하이픈 통일)
(예: `26-08-ai-agent-oneday`). 강의 폴더 내부는 `01-docs / 02-source / 03-samples / 04-build` 순.
강사 예습 사이트가 필요하면 `05-instructor-prep`를 추가한다.

## 강의 인덱스

| 시작월 | 강의명 | 형태 | 포맷 | 상태 | 폴더 |
|--------|--------|------|------|------|------|
| 26-09 | AI·보안 자동화 부트캠프 | multi-month | jupyter | sample | [`26-09-ai-security-automation-bootcamp`](./26-09-ai-security-automation-bootcamp) |

> 상태: `planning` → `sample` → `building` → `done`

## 구조
- `_template/` — 새 강의 뼈대 (복사해서 사용)
- `_shared/` — 여러 강의 공통 자산
- `YY-MM-*/` — 각 강의 폴더

## AI·보안 자동화 부트캠프 바로가기

- [운영 정보](./26-09-ai-security-automation-bootcamp/01-docs/course-info.md) · [커리큘럼](./26-09-ai-security-automation-bootcamp/01-docs/syllabus.md) · [일별 계획](./26-09-ai-security-automation-bootcamp/01-docs/day-plan.md)
- [제공받은 원본 교안·슬라이드](./26-09-ai-security-automation-bootcamp/02-source/)
- [강사 예습 사이트 안내](./26-09-ai-security-automation-bootcamp/05-instructor-prep/README.md)
- [최종 산출물 폴더](./26-09-ai-security-automation-bootcamp/04-build/)

### 샘플 찾기

아래는 각 주제에서 파일명 기준 가장 높은 버전이다. 최종 승인 여부와는 별개다.

| 주제 | 샘플 | 이전 버전 |
|---|---|---|
| 파이썬 기초 | [v5](./26-09-ai-security-automation-bootcamp/03-samples/day01-python-basics/day01-2교시-파이썬기초-v5.ipynb) | [archive](./26-09-ai-security-automation-bootcamp/03-samples/day01-python-basics/archive/) |
| 리스트·딕셔너리 | [v7](./26-09-ai-security-automation-bootcamp/03-samples/day01-lists-dicts/day01-리스트와-딕셔너리-v7.ipynb) | [archive](./26-09-ai-security-automation-bootcamp/03-samples/day01-lists-dicts/archive/) |
| RBAC 데이터 구조 | [v1](./26-09-ai-security-automation-bootcamp/03-samples/subject-3-rbac/3과목-rbac-데이터구조-v1.ipynb) | 없음 |

- 생성용 `*-build.py`는 해당 노트북과 같은 주제 폴더에 둔다. 실행하면 스크립트와 같은 폴더에 결과가 저장된다.
- 이전 버전은 삭제하지 않고 각 주제의 `archive/`에 보관한다.
- [새 강의 뼈대](./_template/) · [MkDocs 사이트 재사용 템플릿](./_shared/mkdocs-course-site/README.md)
