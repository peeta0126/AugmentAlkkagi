# 증강 알까기 (Augment Alkkagi)

돌을 밀어 상대 돌을 보드 밖으로 보내는 물리 알까기에 증강 선택을 결합한 2인 대전 게임입니다. 한 PC에서 번갈아 플레이하거나 GD-Sync 방 코드로 온라인 대전을 시작합니다.

## 01. Project Overview

한 번의 발사뿐 아니라 돌의 변신·발사 방식·필드 조건을 바꾸는 증강 조합을 경기 흐름에 연결합니다. 호스트가 규칙과 물리를 확정하고 참가자는 입력을 요청하는 구조로 로컬·온라인 경기를 구성했습니다.

## 02. Demo & Screenshots

[GitHub](https://github.com/peeta0126/AugmentAlkkagi). 공개 다운로드 URL은 확인되지 않았습니다. 내보내기 프리셋의 존재를 배포 완료로 표시하지 않습니다.

![로컬 경기 보드와 HUD](docs/images/local-game.png)

2026-11-18 Portfolio 작업에서 격리 복사본으로 렌더링한 실제 보드·HUD 이미지를 재사용했습니다. 온라인 연결 성공 화면이나 이번 테스트 실행 캡처가 아닙니다.

실행 → 로컬 대전 또는 온라인 방 생성/코드 참가 → 준비·돌 개수/모드 설정 → 배치·시작 증강 → 조준·발사·증강 사용 → 라운드 보상·승패 순서로 진행합니다.

## 03. Key Features

- **물리 대전:** 중력 0의 `RigidBody2D`, CCD와 감속·정지·보드 이탈 판정으로 발사 결과를 처리합니다. 3~5개 시작 돌과 자유 배치를 지원합니다.
- **증강 22종:** Resource와 개별 Effect를 카탈로그에 등록합니다. 시작·공동 3/6라운드 선택, 최대 3개 보유, 새로고침·혼돈 모드를 적용합니다. 혼돈 모드도 남은 보유 칸을 초과하지 않습니다.
- **라운드 진행:** 양쪽의 정상 행동 완료와 물리 해소·승패 판정을 거쳐 공동 라운드를 증가시킵니다. 경기 종료 뒤 추가 증강 선택을 열지 않습니다.
- **액티브 조작:** 자기 돌·상대 돌·보드 위치 등의 대상을 선택하고 취소할 수 있습니다. 횟수·쿨다운·턴 소비는 증강마다 다릅니다. [22종 명세](docs/AUGMENT_DESIGN.md)
- **동결 차례 넘기기:** 타임 프리즈로 발사할 돌이 없을 때 수동으로 턴을 넘깁니다. 온라인에서는 호스트가 턴 revision과 요청 순서를 검증합니다.
- **온라인 대전:** 6자리 방 코드, 최대 2인, 준비·설정·배치·증강 동기화, 호스트 입력 검증과 참가자 보간을 제공합니다.

기본 조작은 내 돌을 왼쪽 버튼으로 당겼다 놓아 발사, 우클릭/Esc로 조준·대상 선택 취소입니다. 월마리아는 R로 방향을 바꿉니다. 일반 발사를 할 수 없는 상태에서는 HUD의 스킬·턴 넘기기 안내를 따릅니다.

## 04. Tech Stack

`project.godot`은 Godot **4.7** 기능 계열·GL Compatibility·GDScript와 GD-Sync **1.0.2**를 선언합니다. 이번에 설치 실행 파일의 `--version`에서 **4.7.2.stable.official.ed1daf0bf**를 확인했습니다.

게임 물리는 2D `RigidBody2D` 기반입니다. 프로젝트의 Jolt 설정은 3D 항목이며 이 게임의 2D 물리 엔진으로 소개하지 않습니다. 자체 서버·DB·계정 인증은 없고 GD-Sync 호스트/참가자 권한을 사용합니다. 테스트는 Godot SceneTree 스크립트이며 Windows Desktop 내보내기 설정이 있습니다.

## 05. Architecture

```mermaid
flowchart LR
  UI[메뉴·배치·HUD·증강 선택] --> Game[GameManager·상태 머신]
  Game --> Augment[AugmentManager·Resource·Effect]
  Game --> Physics[보드·돌·2D 물리]
  Game --> Net[NetworkManager·GD-Sync]
  Net --> Host[호스트 검증·규칙·난수·물리 확정]
  Host --> Snapshot[빠른 상태·reliable 부가 상태]
  Snapshot --> Client[참가자 보간·로컬 대상 선택 보존]
```

현재 프로토콜은 **v6**입니다. v4에서 도입한 빠른 상태 최대 20Hz·유휴 heartbeat와 변경 시 부가 상태 분리를 유지합니다. 같은 버전끼리 접속해야 합니다. [네트워크 구조](docs/NETWORK_ARCHITECTURE.md)

## 06. Technical Challenges & Solutions

- **참가자 대상 선택 취소 → 호스트 조준 상태가 로컬 선택을 덮음 → 로컬 SKILL_TARGETING 보존·요청/응답 구분 → `test_client_active_skill.gd`.**
- **이전 발사력 표시 잔존 → 초기화·취소·스냅샷·재시작 경로 차이 → 공통 파워 초기화 → `test_shot_power_reset.gd`.**
- **동결 상태에서 차례 진행과 중복 요청 → 발사 불가·지연 응답 → 수동 pass와 호스트 revision/sequence 검사 → `test_stasis_pass_turn.gd`.**

관련 변경은 `ed2086c`, `989b60c`, `0b2f7cb`의 이력과 현 소스·회귀 단언으로 확인했습니다. 이번 실행 결과와 오류 로그의 한계는 [테스트 기록](docs/TEST_REPORT.md)을 참고하세요.

## 07. My Contributions

팀 작업 안내와 이슈·PR 기반 협업 도구가 포함됩니다. 위 항목은 게임 전체 기능입니다. 커밋 작성자만으로 기획·리소스·네트워크 전체를 개인 기여로 확정하지 않습니다. 개인 담당 범위·팀 구성·AI 도구 사용 범위는 추가 확인이 필요합니다. [협업 안내](docs/TEAM_GUIDE.md)

## 08. Getting Started

Godot 4.7.2로 `project.godot`을 열고 F5를 누릅니다. 온라인 기능은 인터넷 연결과 GD-Sync 로컬 키 설정이 필요합니다. [키 예제 복사·공동 환경](docs/COLLABORATION_SETUP.md)과 [온라인 실행 안내](docs/ONLINE_MULTIPLAYER_GUIDE.md)를 확인하세요. 키 값은 문서나 커밋에 넣지 않습니다.

```powershell
& 'C:\Godot\Godot_v4.7.2-stable_win64_console.exe' --path .
& 'C:\Godot\Godot_v4.7.2-stable_win64_console.exe' --headless --path . --script tests/test_stasis_pass_turn.gd
& 'C:\Godot\Godot_v4.7.2-stable_win64_console.exe' --headless --path . --script tests/test_client_active_skill.gd
& 'C:\Godot\Godot_v4.7.2-stable_win64_console.exe' --headless --path . --script tests/test_shot_power_reset.gd
& 'C:\Godot\Godot_v4.7.2-stable_win64_console.exe' --headless --path . --script tests/test_all_augments.gd
```

설치 경로는 환경에 맞게 바꿉니다. 이 스크립트들은 별도 개별 실행이며 전체 회귀 suite나 실제 GD-Sync 2인 접속 검사와 다릅니다. Windows 내보내기에는 같은 버전의 Export Templates가 필요합니다.

## 09. Project Structure

```text
scenes/                 메인·HUD·효과 Scene
scripts/core/           경기 상태·턴·입력 조율
scripts/augments/       카탈로그·정의·22종 Effect
scripts/gameplay/       보드·규칙·물리 밸런스·벽·투사체
scripts/physics/        돌의 물리·변신·상태
scripts/network/       GD-Sync 로비·요청 검증·동기화
resources/augments/     증강 정의 22개
tests/                  개별 headless·네트워크 회귀 검사
docs/                   게임·증강·구조·검증·협업 문서
```

[상세 구조](docs/PROJECT_STRUCTURE.md) · [게임 규칙](docs/GAME_DESIGN.md) · [향후 작업](docs/ROADMAP.md)

## 10. Current Status & Limitations

2026-11-21 선택한 headless 테스트 4개에서 PASS와 종료 코드 0을 확인했습니다. 동시에 GD-Sync null 인스턴스·디버거/profiler, 인증서 저장소·로그 경로 오류가 출력되었습니다. 오류 없는 전체 실행이나 실제 온라인 품질이 검증된 결과로 확대하지 않습니다.

이전 v4 온라인 통합 성공 기록은 보존하지만 현재 v6의 별도 기기·실제 서비스 재검증은 이번에 수행하지 않았습니다. 실제 플레이 밸런스·공개 배포·일부 투사체 확장 등은 [로드맵](docs/ROADMAP.md)의 후속 과제입니다. 설정 영구 저장과 추가 접근성 옵션도 미구현입니다.

## Windows 빌드

Godot 4.7.2 Export Templates를 설치한 뒤 `Project > Export > Windows Desktop`에서 내보냅니다. 기본 경로는 `build/AugmentAlkkagi.exe`이며 PCK가 실행 파일에 포함됩니다.
