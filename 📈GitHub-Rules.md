<h2>📔 Git Branch Rule</h2>

<h3>Git Flow (1차 MVP 출시까지)</h3>

![solitour-frontend-github-flow drawio](https://github.com/user-attachments/assets/3386069f-ff01-450f-ba22-b45edae83697)

Branch | Description | Naming Examples | CI/CD
-- | -- | -- | --
main | 출시 가능한 프로덕션 코드를 모아두는 브랜치입니다. 배포된 각 버전을 Tag를 사용하여 표시해둡니다. Tag Naming은 v1.0.1과 같이 표시합니다. | v1.0.1 | dev 브랜치에서 main 브랜치로 merge 시 적용
dev | 다음 버전 개발을 위한 코드를 모아두는 브랜치입니다. 개발이 완료된 경우 main 브랜치로 merge 합니다. |   |   |
dev_[기능명] | 하나의 Front-end 기능을 개발하기 위해 사용하는 브랜치입니다. dev 브랜치에서 생성하며, 기능 개발이 완료될 경우 dev 브랜치에 merge합니다. | dev_diary | |

<br />

<h3>GitHub Flow (1차 MVP 출시 이후)</h3>

![solitour-mobile drawio](https://github.com/user-attachments/assets/fc06c792-7fd8-4dfc-aade-aee4fba26ade)

| Branch | Description | Naming Examples | CI/CD |
| -- | -- | -- | -- |
| main | 출시 가능한 프로덕션 코드를 모아두는 브랜치입니다. 배포된 각 버전을 Tag를 사용하여 표시해둡니다. Tag Naming은 v1.0.1과 같이 표시합니다. | v1.0.1 | dev 브랜치에서 main 브랜치로 merge 시 적용 |
| dev | 기능 개발을 위한 코드를 모아두는 브랜치입니다. 기능 개발이 완료된 경우 main 브랜치로 merge 합니다. | dev/#1 |  |

<br />

<h2>💬 Git Commit Message Rule</h2>

| 태그 이름 | 설명 |
| -- | -- |
| bug | 버그가 발생한 경우 |
| chore | 빌드 설정, 의존성 업데이트 등의 사소한 작업을 수행한 경우 |
| comment | 주석을 작성하거나 변경한 경우 |
| design | UI 관련 작업을 수행한 경우 |
| docs | 문서를 추가하거나, 삭제, 또는 변경한 경우 |
| feat | 새로운 기능을 추가한 경우 |
| fix | 버그를 고친 경우 |
| refactor | 기능 변경 없이 코드 리팩토링을 수행한 경우 |
| release | 배포를 수행한 경우 |
| remove | 파일 또는 폴더를 삭제한 경우 |
| rename | 파일 또는 폴더 명을 수정하거나 파일을 옮기는 작업만을 수행한 경우 |
| test | 테스트를 추가하거나 테스트 리팩토링을 수행한 경우 |
