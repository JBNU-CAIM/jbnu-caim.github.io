# Contribute a project

[Research home](README.md) · [QDD example](03-robot/qdd-actuator/README.md) · [Project editor](https://jbnu-caim.github.io/guide.html) · [한국어 안내](#한국어-안내)

## Choose the right place

| Material | Where it goes | Who can change it |
| --- | --- | --- |
| Design sources, test data, code and internal reviews | Assigned private project repository | Project team and administrators |
| Public overview and link | This repository | Contributors propose changes. A reviewer checks them before merge. |

**Public branches, forks, issues and pull requests can be read before merge.** Check the wording and attribution with your team before creating a public branch. Omit unpublished specifications, internal links, private file names and personal contact information.

## Add a project

1. Choose an area and a stable folder name. Use lowercase letters, digits and single hyphens. If a project spans areas, keep one primary overview and link to it from the other area.
2. Start with the [project editor](https://jbnu-caim.github.io/guide.html) or [copy the template](RESEARCH_TEMPLATE.md). Describe the question, approach, evidence and next test. Distinguish measured results from model estimates and design targets.
3. Create a branch from the latest `main`. If you need a fork, select **Fork**, then create a branch in your copy. For an existing fork, use **Sync fork** first.
4. On your branch, choose **Add file → Create new file** at the repository root. Enter the full path provided by the editor, paste the overview, preview it and commit. For an existing project, edit its current file.
5. In the same branch, add the editor’s one-line link to the area's README. Replace the empty-list message on the first submission. Keep the home page focused on selected work.
6. Open **Pull requests → New pull request** against `JBNU-CAIM/jbnu-caim.github.io` on `main`. Check **Files changed**. Have another reviewer check the links, technical claims and public scope. Respond to feedback on the same branch. Request a new review after edits.

### Folder map

| Area | Index | Example path format |
| --- | --- | --- |
| Autonomous Ground Vehicles | [01-ground](01-ground/README.md) | `01-ground/project-name/README.md` |
| Drones | [02-drone](02-drone/README.md) | `02-drone/project-name/README.md` |
| Robotics | [03-robot](03-robot/README.md) | `03-robot/qdd-actuator/README.md` |

For the shoulder project, the [Robotics index](03-robot/README.md) contains this link.

```markdown
- [QDD Actuators for Humanoid Robots](qdd-actuator/README.md)
```

## 한국어 안내

1. **원본은 내부에서 관리합니다.** 담당 프로젝트의 저장소 이름 옆에 **Private** 표시가 있는지 확인하세요. 파일을 올릴 수 없으면 관리자에게 내부 채널로 GitHub 아이디와 프로젝트명을 알려 주세요. 이전 개정의 자료가 남도록 새 폴더에 저장하세요.
2. **공개 문구를 먼저 검토합니다.** 공개 저장소에서는 병합 전에도 브랜치와 변경 요청이 보입니다. 미발표 수치, 설계 원본, 내부 링크와 개인 연락처를 제외하고, 모델 예측과 실측을 구분해 주세요.
3. [작성 도구](https://jbnu-caim.github.io/guide.html?lang=ko)에서 **한국어** 안내를 선택하고 영문 소개를 작성합니다. 자율 지상체는 `01-ground`, 드론은 `02-drone`, 로봇은 `03-robot`입니다. 폴더명은 담당자가 바뀌어도 유지할 수 있는 연구 주제로 정합니다.
4. **새 브랜치에서 소개와 링크를 함께 등록합니다.** 권한이 없으면 **Fork**로 사본을 만듭니다. 최신 main에서 새 브랜치를 만들고 **Add file → Create new file**을 선택합니다. 작성 도구가 만든 전체 경로와 소개를 붙여 넣고 저장합니다. 같은 브랜치의 분야별 README에 링크 한 줄을 추가합니다.
5. **동료에게 검토를 요청합니다.** 변경 대상이 공용 저장소의 main인지 확인하고 두 파일을 하나의 PR로 제출합니다. 다른 연구원의 검토가 끝난 뒤 병합합니다. 수정했다면 다시 승인을 받습니다.

공개하면 안 되는 자료를 올렸다면 내부 채널로 관리자에게 즉시 연락하세요. 공개 댓글에 해당 자료를 다시 올리지 마세요.
