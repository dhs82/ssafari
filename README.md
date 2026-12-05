<a id="top"></a>

<p align="center">
  <img src="docs/assets/readme/project-cover.jpg" alt="ssafari 프로젝트 표지" width="100%">
</p>

<h1 align="center">8명의 캐릭터, 목표가 바뀌는 아레나</h1>

<p align="center">캐릭터를 골라 로컬 봇 경기나 공식 온라인 방에 참가합니다.<br>같은 맵에서도 젬을 지킬 때와 마지막까지 살아남아야 할 때의 선택이 달라집니다.</p>

> [!NOTE]
> 이 프로젝트는 삼성 청년 SW·AI 아카데미(SSAFY)에서 진행한 팀 프로젝트입니다. 프로젝트 소스 코드는 외부 반출이 금지되어 있어 이 저장소에 포함하지 않았습니다.
> 직접 맡은 기능과 검증 결과는 아래에 정리했으며, [실행 화면](#screenshots)에서 기능별 시연을, [기술 아키텍처](#architecture)에서 설계 구조를 확인할 수 있습니다.

### 내가 맡은 일과 검증 결과

6인 팀에서 인프라와 백엔드를 맡아 로그인 재시도와 경기방별 상태 전송을 개선했습니다. 여러 방의 상태가 한꺼번에 전송되는 현상을 줄이기 위해 방마다 첫 전송 시점을 달리했습니다. 60 FPS를 기준으로 일곱 방의 전송이 최소 세 프레임에 나뉘는지 검사하는 테스트를 추가했고, Unity에서 해당 테스트를 포함한 네트워크 검사를 다시 실행해 통과했습니다. [일곱 방의 상태 전송이 겹쳤을 때](#case-study)

<p align="center">
  <a href="#tech-stack">기술 스택</a> &nbsp;·&nbsp;
  <a href="#features">플레이와 모드</a> &nbsp;·&nbsp;
  <a href="#screenshots">실행 화면</a> &nbsp;·&nbsp;
  <a href="#architecture">기술 아키텍처</a> &nbsp;·&nbsp;
  <a href="#documentation">시연·자료</a>
</p>

---

<a id="tech-stack"></a>

## 01. 게임을 구성하는 기술

<p><strong>클라이언트 · 경기</strong><br>
  <img alt="Unity" src="https://img.shields.io/badge/Unity-3E4248?style=flat-square&amp;logo=unity&amp;logoColor=white">
  <img alt="WebGL" src="https://img.shields.io/badge/WebGL-8C2634?style=flat-square&amp;logo=webgl&amp;logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-276491?style=flat-square">
  <img alt="Linux 전용 서버" src="https://img.shields.io/badge/Linux%20%EC%A0%84%EC%9A%A9%20%EC%84%9C%EB%B2%84-50545B?style=flat-square&amp;logo=linux&amp;logoColor=white">
</p>

<p><strong>방 관리 · 계정</strong><br>
  <img alt="Python" src="https://img.shields.io/badge/Python-386085?style=flat-square&amp;logo=python&amp;logoColor=white">
  <img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-70558B?style=flat-square">
  <img alt="Java 17" src="https://img.shields.io/badge/Java%2017-456078?style=flat-square">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-477936?style=flat-square&amp;logo=springboot&amp;logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-356987?style=flat-square&amp;logo=mysql&amp;logoColor=white">
</p>

게임 클라이언트와 경기 서버의 구성은 [요구사항 명세서](docs/spec/requirements.md)에 정리돼 있습니다. 이 저장소에서는 게임 규칙과 시각·음향 자료를 볼 수 있습니다.

<a id="features"></a>

## 02. 한 경기의 흐름과 승리 조건

<table>
  <tr><th width="33%">로비</th><th width="33%">경기</th><th width="33%">결과</th></tr>
  <tr><td valign="top">캐릭터와 스킬을 고른 뒤 방을 만들거나 참가합니다. 방에서는 팀과 준비 상태를 확인합니다.</td><td valign="top">이동·조준·기본 공격에 고유 스킬과 공용 질주를 조합해 모드 목표를 수행합니다.</td><td valign="top">승패와 보상을 확인하고 대기방으로 돌아갑니다. 리플레이와 랭킹은 로그인 계정에서 확인합니다.</td></tr>
</table>

| 모드 | 판도를 바꾸는 규칙 |
| --- | --- |
| 젬 그랩 | 10개 이상을 모아 상대보다 앞선 채 15초를 유지합니다. 젬을 든 캐릭터가 쓰러지면 젬을 떨어뜨립니다. |
| 솔로·듀오 쇼다운 | 마지막 개인 또는 팀이 승리합니다. 듀오는 동료가 살아 있으면 다시 합류할 수 있습니다. |
| 브롤 볼 | 먼저 두 골을 넣거나 제한 시간까지 더 많은 골을 넣은 팀이 이깁니다. |
| 제한시간 | 직접 처치로 얻은 팀 점수를 겨루고, 동점이면 20초 연장전을 진행합니다. |

[전체 모드의 승리·부활 규칙](docs/design/game-modes.md) · [모드별 기본 맵과 기믹](docs/design/map.md)

<a id="screenshots"></a>

## 03. 실행 화면

### 일곱 경기방의 첫 상태 전송 시점 확인하기 · 9초

각 방이 50ms마다 상태를 보낼 때 첫 전송을 언제 시작할지 계산합니다. 게임의 전송 시점 계산 함수를 Unity 6000.5.4f1에서 실행하고, 인접한 방 일곱 개의 결과를 시간축에 느리게 재생했습니다. 60 FPS를 기준으로 첫 프레임에 2개 방, 다음 프레임에 3개 방, 세 번째 프레임에 2개 방이 배정됩니다. 점의 위치는 함수가 정한 첫 전송 예정 시각입니다.

![Unity에서 계산한 일곱 방의 첫 전송 시점이 세 프레임에 두 방, 세 방, 두 방으로 나뉘는 모습](docs/assets/readme/room-snapshot-timing.gif)

### 로컬 3 대 3 경기 · 12초

Unity 6000.5.4f1의 Windows 빌드에서 제한시간 모드를 실행해 녹화했습니다. 로컬 봇이 두 팀으로 나뉘어 플레이합니다. 상단의 양 팀 점수와 남은 시간을 보면서 경기 흐름을 따라갈 수 있습니다.

[![로컬 3 대 3 제한시간 경기에서 두 팀이 이동하고 점수와 경기 시간이 갱신되는 장면](docs/assets/readme/match-clip.gif)](docs/assets/readme/match-clip.mp4)

[고화질 MP4 보기](docs/assets/readme/match-clip.mp4)

### 공식 WebGL 시연

공식 WebGL 빌드의 제한시간 모드입니다. 로비에서 캐릭터를 선택하고 대기방에서 팀을 정한 뒤, 경기장에 들어가면 점수와 남은 시간이 상단에 표시됩니다.

### 제한시간 경기

<a href="docs/assets/readme/demo-match.jpg"><img src="docs/assets/readme/demo-match.jpg" alt="섬 경기장에서 두 팀이 겨루는 WebGL 경기 화면. 상단에는 점수와 남은 시간, 하단에는 체력과 스킬이 표시된다" width="100%"></a>

<table>
  <tr>
    <td width="50%" valign="top"><strong>캐릭터 선택</strong><br><a href="docs/assets/readme/demo-lobby.jpg"><img src="docs/assets/readme/demo-lobby.jpg" alt="명사수 캐릭터와 공식 방 목록, 빠른 입장 버튼이 있는 WebGL 로비" width="100%"></a></td>
    <td width="50%" valign="top"><strong>팀 편성</strong><br><a href="docs/assets/readme/demo-room.jpg"><img src="docs/assets/readme/demo-room.jpg" alt="제한시간 모드의 6인 대기방에서 캐릭터와 양 팀의 준비 상태를 확인하는 화면" width="100%"></a></td>
  </tr>
</table>

<a id="gallery"></a>

<details>
<summary>캐릭터 원화·모델과 맵 레퍼런스 보기</summary>

<table>
  <tr>
    <td width="50%" valign="top"><strong>연금술사 콘셉트 원화</strong><br><a href="art-source/characters/alchemist/concepts/alchemist-approved.png"><img src="art-source/characters/alchemist/concepts/alchemist-approved.png" alt="비약 병을 든 사막여우 캐릭터의 앞·옆·뒷모습 원화" width="100%"></a><br>실루엣, 의상, 소품을 여러 각도에서 정리한 원화입니다.</td>
    <td width="50%" valign="top"><strong>3D 모델 검토</strong><br><a href="art-source/characters/alchemist/review/alchemist-front-three-quarter.png"><img src="art-source/characters/alchemist/review/alchemist-front-three-quarter.png" alt="회색 배경에서 비약 병을 든 사막여우 3D 모델" width="100%"></a><br>같은 캐릭터를 비스듬한 앞면에서 본 모델 검토 이미지입니다.</td>
  </tr>
</table>

### 맵 레퍼런스

경기장 외곽과 장애물 배치를 검토할 때 사용한 이미지입니다. 벽·수풀·물·텔레포터의 동작은 맵 문서에서 이어서 살펴볼 수 있습니다.

<a href="art-source/concepts/map-skin-refinement/current-map-reference.png"><img src="art-source/concepts/map-skin-refinement/current-map-reference.png" alt="게임 HUD와 초록색 경기장, 회색 장애물이 보이는 맵 레퍼런스" width="100%"></a>

</details>

<a id="architecture"></a>

## 04. 기술 아키텍처

<a href="docs/assets/readme/architecture.png"><img src="docs/assets/readme/architecture.png" alt="WebGL의 Python 브리지 경로와 Windows의 직접 UDP 경로가 Unity 경기 서버로 연결되고, 계정은 Spring Boot와 MySQL에서 관리하는 아키텍처" width="100%"></a>

<details>
<summary>요청 흐름을 Mermaid로 보기</summary>

```mermaid
flowchart LR
    B["WebGL 클라이언트"] -->|"WSS"| R["WebSocket ↔ UDP 브리지"]
    R --> S["Unity 전용 경기 서버"]
    W["Windows 클라이언트"] -->|"UDP"| S
    M["Python 방 관리자"] -->|"경기 서버 생성"| S
    U["클라이언트"] --> A["Spring Boot 계정 API"]
    A --> D[("MySQL")]
```

도식에 사용한 아이콘 · [Devicon](https://github.com/devicons/devicon/tree/v2.17.0) · [Simple Icons](https://github.com/simple-icons/simple-icons/tree/13.21.0)

</details>

공식 경기의 적중·피해·충돌·승패는 전용 서버가 확정합니다. 서버는 60 FPS를 목표로 초당 20회 스냅샷을 전송하고, 클라이언트는 수신 간격에 맞춰 움직임을 보간합니다. [성능과 화면 보간 설계](docs/systems/performance.md)

<a id="case-study"></a>

### 일곱 방의 상태 전송이 겹쳤을 때

일곱 방을 동시에 채우자 화면의 FPS는 유지되는데 캐릭터가 불규칙한 속도로 걷는 것처럼 보였습니다. 방을 줄이면 증상이 사라져, 서버의 프레임 시간과 클라이언트가 경기 상태를 받는 간격을 따로 살펴봤습니다.

각 방이 첫 상태를 보내는 시점을 방별로 분산했고, 서버 처리가 잠시 늦어지면 다음 예정 시점부터 전송하도록 바꿨습니다. 네트워크 테스트에서는 인접한 일곱 방이 60 FPS 기준 최소 세 프레임에 걸쳐 전송하는지 확인합니다. Unity 6000.5.4f1에서 이 조건을 포함한 네트워크 검사를 다시 실행한 결과 오류는 0건이었습니다. 이 테스트의 측정 대상은 방별 전송 시점입니다. [경기 상태 전송과 화면 보간](docs/systems/performance.md)

<a id="documentation"></a>

## 05. 시연과 제작 자료

| 자료 | 살펴볼 내용 |
| --- | --- |
| [게임 시연 순서](docs/demo-scenario.md) | 방 생성부터 대전·보상·리플레이까지 따라가는 발표 동선 |
| [게임 개요와 조작](docs/design/game-overview.md) | 캐릭터, 고유 스킬, 기본 공격과 질주 |
| [캐릭터 제작 자료](art-source/characters) | 원화·텍스처·3D 모델과 검토 이미지 |
| [환경 콘셉트 아트](art-source/concepts) | 아레나 지형과 장애물의 시각 설계 |
| [대표 이미지](frontend/website/assets/key-art.jpg) | 게임 키 아트 원본 |
| [움직이는 키 아트](frontend/website/assets/key-art-motion.webm) | 웹 소개 화면에 사용한 영상 |
| [배경음악 22곡](game/Assets/Resources/Music) | 로비와 경기에 쓰는 트랙과 짧은 효과 음악 |

<details>
<summary>원본 문서와 발췌 기준</summary>

GitLab 기본 브랜치 `master`의 문서에서 관련 절을 발췌하고 일부 문장을 정리했다. 문서에 적힌 제안, 측정 결과와 적용 범위는 원문 작성 시점을 기준으로 한다. [원본 문서 디렉터리](https://lab.ssafy.com/s15-webmobile2-sub1/S15P11B207/-/tree/6716e27e2036618907407ded879e5795b425d4db/docs)

</details>

---

<p align="center"><strong>ssafari</strong> &nbsp;·&nbsp; <a href="#top">맨 위로 돌아가기 ↑</a></p>
