---
layout: post
title: "언리얼 엔진 5.9 - 마지막이라더니 에디터에 들어온 Claude Code"
title_en: "Unreal Engine 5.9: The Release After the 'Last' One - External Agents, MCP Toolsets, UI Tooling, and Web"
date: 2026-12-16 11:11:11 +0900
categories: ["unrealengine"]
tags: ["unreal-engine", "ue5-9", "mcp", "claude-code", "umg", "webgpu"]
excerpt: "마지막 메이저라던 5.8 다음에 5.9가 나왔다. 이번 주인공은 렌더링이 아니라 에이전트·MCP·UI 툴링. Claude Code를 에디터 패널에서 고르는 External Agents, 프로덕션 MCP 툴셋, WidgetFinder, 웹(Wasm) 플랫폼까지 공식 릴리스 노트 기준으로 정리"
excerpt_en: "A release-notes-based rundown of Unreal Engine 5.9: external agents (Claude Code, Codex) inside Unreal Assistant, production MCP toolsets, UMG and Common UI tooling with WidgetFinder, an experimental WebAssembly/WebGPU platform, and the upgrade notes worth checking first."
---

언리얼 엔진 5.9가 나왔다.

6월에 [5.8 정리글](/2026/06/18/ue5-8-new-features/)을 쓰면서 제목에까지 "UE5 마지막 메이저"라고 박아놨고, 8월 언리얼 페스트에서도 "UE5의 마지막 버전" 얘기를 그렇게 들었는데.. 반년 만에 5.9 ㅋㅋ

물론 에픽이 거짓말한 건 아님. 그때 공지에 "may add another official release if circumstances warrant it"라고 여지를 남겨뒀었고, 나도 "필요하면 5.9를 낼 여지는 남겨뒀다"고 적어놨었음. 그 '필요'가 생각보다 빨리 온 것뿐.

근데 릴리스 노트 첫 문단을 보면 왜 굳이 한 번 더 냈는지 감이 온다.

> "This release focuses on bringing your workflows into the editor, with improvements to AI integrations with the Unreal MCP server, expanded Python scripting, and asset generation using Unreal Canvas."

5.8이 MegaLights, Mesh Terrain 같은 렌더링·월드빌딩 잔치였다면 5.9는 대놓고 **에이전트 릴리스**다. "What's New"에서 렌더링 항목은 Gaussian Splats 딱 하나고, 나머지는 거의 다 MCP, Python, Unreal Assistant 얘기. 5.8에서 Experimental로 첫 발만 뗐던 MCP가 반년 만에 엔진 곳곳으로 퍼진 버전이라고 보면 된다.

5.8 때 MCP를 붙여서 써본 게 있으니, 그때랑 비교해서 "오 이건 좋아졌네" 싶은 것 위주로 골랐음. 라벨(Experimental / Beta)은 공식 표기 그대로 옮겼다.

## 에디터 안으로 들어온 Claude Code External Agents (Experimental)

제일 먼저 눈에 들어온 건 이거임

![Unreal Assistant 패널의 에이전트 선택 드롭다운에 Epic Developer Assistant, Claude Code, Codex가 나열된 화면](/assets/images/ue5-9-new-features/9d20db95-be3a-4dc2-88bc-cb1fcac163f1.png)

Unreal Assistant(에디터 내장 AI 패널)가 **Agent Client Protocol**로 외부 에이전트를 붙일 수 있게 됐다. 릴리스 노트 표현으로는 "developers can bring the agent they already use". 공식 스크린샷 드롭다운에 Epic Developer Assistant 밑으로 **Claude Code**랑 **Codex**가 떡하니 있다.

7월에 [5.8에서 Unreal MCP를 Claude Code에 붙였을 때](/2026/07/10/claude-code-unreal-mcp-setup/)는 플러그인 켜고, `.mcp.json`이 어디 생겼는지 찾고, `claude mcp add` 치고, 세션 새로 열고.. 이 과정을 다 거쳐야 했다. 지금도 WezTerm 한쪽에 Claude Code 띄워놓고 에디터 옆에서 쓰는 중인데, 이제 반대 방향도 뚫린 셈이다. 터미널에서 에디터를 찌르는 게 아니라, 에디터 패널에서 쓰던 에이전트를 고르는 구조.

알아둘 것:

- 기본은 꺼져 있고 Editor Preferences에서 켠다.
- 에픽의 통합 테스트 스위트를 통과한 에이전트만 지원한다. 프로토콜 동작만 검사하는 거라 하네스마다 되는 기능이 다르다고 함 (예: 이미지 리플레이가 안 되는 곳도 있음).

터미널이 손에 익어서 당장 갈아탈지는 모르겠다. 그래도 세팅 삽질 없이 "쓰던 거 그대로 고르면 됨"이 된 건 확실히 좋아졌다.

## Unreal MCP  '설명'에서 '실행'으로

### Production Toolsets (Experimental)

> "Unreal MCP gains toolsets for the editor systems that production work runs through, so it can read and change project data instead of only describing how."

5.8에서 `list_toolsets`를 찍어봤을 때 툴셋이 50개가 넘긴 했는데, 씬·애셋·BP·UMG·머티리얼·나이아가라·시퀀서처럼 "콘텐츠를 만드는" 쪽이 대부분이었다. 5.9에 추가된 건 프로젝트가 실제로 굴러가는 시스템들이다.

- 소스 컨트롤
- World Partition / Data Layer 기반 월드 셋업
- Game Features
- Input
- Navigation
- MetaSounds
- Texture Graph
- Media
- 에디터 자체 데이터 스토리지

개인적으론 Input이 반갑다. IA 만들고 IMC에 매핑 거는 건 전형적인 단순 반복이라 에이전트한테 넘기기 딱 좋은 일.

### 오래 걸리는 작업에 진행률이 붙었다

이건 상세 노트 쪽에 있는 내용. MCP 서버가 `tools/call` 진행 상황을 SSE(`text/event-stream`)로 스트리밍한다. 클라이언트가 SSE를 받겠다고 하고 progress token을 보내면 켜진다.

5.8 글 마지막에 "에셋 하나 생성하는데 시간이 생각보다 오래 걸린다"고 적었었다. 빨라졌다는 얘기는 아니지만, 적어도 죽은 건지 일하는 중인지는 알 수 있게 됐다 ㅋㅋ

단, 업그레이드 노트에도 올라와 있는 변경이라 **MCP 클라이언트를 직접 짠 팀은 주의.** progress token을 보내면서 `text/event-stream`을 accept하던 클라이언트는 이제 JSON 한 덩어리가 아니라 SSE 스트림을 받는다.

### 에디터가 MCP 클라이언트도 된다

MCP Client Toolset 플러그인(Experimental)에 로컬 stdio 전송이 추가됐다. 에디터가 로컬 실행 파일을 직접 띄워서 stdin/stdout으로 통신한다. 네트워크 엔드포인트도 인증도 없고, 에디터를 닫으면 서버 프로세스도 같이 내려간다.

설정은 `Editor Preferences > Agentic Workflows > MCP Toolset Servers`에서 Transport를 "Local stdio"로 바꾸고 Exe Path랑 Args를 넣으면 된다.

5.8 때는 에디터를 MCP **서버**로만 써봤는데(외부 에이전트가 에디터를 조작), 반대로 에디터가 **클라이언트**가 돼서 외부 MCP 서버를 물어오는 쪽도 있고, 그쪽이 편해진 것이다.

### Python도 같이 커졌다 (Experimental)

에디터 UI 없이 Python으로 할 수 있는 작업 범위가 넓어졌고, MCP로 붙은 에이전트도 같은 함수를 쓴다. 오래 걸리는 작업은 await할 수 있어서 스크립트가 기다리는 동안 에디터가 얼어붙지 않는다.

그리고 엔진 Python이 **3.13.17**로 올라갔다 (3.11은 은퇴). 에디터 파이썬 스크립트나 패키지를 물려둔 팀은 올리기 전에 확인해야 함.

### 프로파일링도 에이전트한테

- **Performance Toolsets (Experimental)**: `PerfToolset` 플러그인이 CPU cycle stat이랑 GPU 프로파일러를 Unreal MCP에 노출하고, 그 수치를 프로젝트 에셋에 다시 매핑해준다. 릴리스 노트 표현이 재밌다. "a performance problem points to the asset to change rather than to a number".
- **Unreal Insights MCP (Experimental)**: 실행 중인 클라이언트의 트레이스를 AI 클라이언트가 시작/정지하고 분석까지 한다.
- **Memory Snapshot Actor Attribution**: 이건 AI랑 상관없이 좋은 것. 메모리 스냅샷이 패키지를 참조하는 액터를 직·간접 전부 보여준다. 기존엔 참조 경로에서 처음 만난 액터에서 멈춰버려서 "얘 말고 또 누가 물고 있는지"가 안 보였다고 한다.

## UI UMG 만지는 사람한텐 이번 버전이 꽤 크다

UMG 글을 몇 번 썼던 입장에서 이번 버전에서 제일 실속 있는 파트.

### Unreal Assistant UI 툴셋 + WidgetFinder (Experimental)

Unreal Assistant(와 unreal-mcp)가 UMG, MVVM, Common UI를 만들고 **디버깅**까지 한다.

- 설명이나 기획 문서만 주면 위젯/에디터 유틸리티 위젯 생성 (레이아웃, 데이터 연결, 애니메이션 포함)
- 기존 위젯이 어떻게 동작하는지 설명 (값이 어디서 오는지, 뭐랑 연결돼 있는지)
- 실행 중인 게임에 입력을 넣어가며 포커스랑 입력이 어디로 가는지 추적 → 제보된 버그를 재현하고 고칠 곳을 짚어줌

5.8 때 WBP 하나 만들어달라고 시켜본 건 위젯 트리 구성하는 수준이었다. 이제 바인딩, 애니메이션, 런타임 디버깅까지 범위가 넓어졌음. 특히 세 번째. 포커스가 왜 저기 가 있는지 찾는 건 사람이 해도 괴로운 일이라..

이걸 받쳐주는 게 **WidgetFinder**다. 실행 중인 위젯 트리를 통째로 인덱싱해두고 쿼리 문법으로 검색하는 도구. Widget Reflector에 검색 엔진이 붙은 느낌으로 이해했다.

- `WidgetFinder.Open`으로 패널 열고 `WidgetFinder.Start`로 서비스 시작 (기본 꺼짐). 에디터에선 `Tools > Debug > WidgetFinder`.
- 런타임 Slate 위젯으로 만들어져서 **쿠킹 빌드에서도 된다.** Development, Test, Shipping 전부.
- 쿼리 문법 문서가 등록된 검색어에서 자동 생성된다. 사람도 보고 에이전트도 본다.

AI를 안 쓰더라도 WidgetFinder는 그냥 디버깅 도구로 탐난다.

### BindWidget이 체크박스로

![위젯 블루프린트 변수 디테일 패널에 Bind Widget, Bind Widget (Optional) 체크박스가 생긴 화면](/assets/images/ue5-9-new-features/b85ea32e-4870-47ee-983c-0ceb9d385416.png)

BP 위젯 변수 디테일에 **Bind Widget / Bind Widget (Optional)** 토글이 생겼다.

[ScrollBox 무한 스크롤 글](/2026/03/04/infinite-scroll-box-unreal-scrollbox/)에서 `meta = (BindWidget)`이 `UScrollBox` 서브클래스에선 에러도 경고도 없이 조용히 실패해서 삽질했던 기억이 있다. 그건 C++ 쪽 얘기라 이번 변경이랑 직접 상관은 없다. 다만 BindWidget이 원래 "눈에 안 보이는 약속"이라 틀려도 티가 안 나는 게 문제였거든. 에디터에서 눈에 보이는 토글이 된 것만으로도 방향은 맞다고 봄.

같이 들어온 것들:

- **뷰모델 상속**: 부모 위젯 클래스에 선언한 뷰모델을 자식 WBP에서 그대로 쓴다. 바인딩을 한 번만 쓰고 물려받는 구조.
- **Shared View-Model Context**: 서로 관계없는 위젯끼리 뷰모델 컨텍스트 하나를 공유.
- **In-World Widget 합성**: 월드 위젯 컴포넌트가 depth랑 velocity를 출력하고, 월드 크기 / 렌더 타깃 해상도 / 레이아웃 크기가 분리됐다. 씬 위에 납작하게 얹히는 게 아니라 프레임에 같이 합성된다.

### Common UI와 입력 라우팅 (Beta)

![Input Mode Query Override에 InputMode.Menu 태그 쿼리를 설정하는 디테일 패널](/assets/images/ue5-9-new-features/0f403b42-bca0-486a-b599-63d0de358467.png)

Activatable 위젯이 떴다 사라질 때 활성 Enhanced Input 모드가 같이 바뀐다. 입력 라우팅을 UI 상태 "옆에서" 따로 관리하는 게 아니라 UI 상태를 따라가게 만든 것.

- **Editor Keybind Pass-Through**: 플레이 중에도 통과시킬 에디터 단축키를 프로젝트가 고른다.
- **Menu Mode Input**: 메뉴 모드에서도 플레이어 컨트롤러가 입력을 계속 받을 수 있다.
- **Focus Diagnostics**: 위젯이 "왜" 포커스를 받았는지 BP에서 읽을 수 있다.
- **Gamepad Input Thread**: 게임패드 전용 입력 스레드 (옵션, 기본 꺼짐).

버그 수정 중엔 이게 눈에 띄었다. 맵 로드 타이밍에 입력 설정 캐시가 꼬여서, 게임패드 아래 버튼이 마우스 왼쪽 클릭으로 **눌린 채 고정**되고 매 틱 액션이 발동하던 문제. 이런 유령 입력은 원인 찾기가 진짜 어려운 종류인데 엔진단에서 잡아줬다.

### 작지만 반가운 것들

- **Designer ↔ Graph 뷰 전환 단축키**가 생겼다 (WBP 에디터 얘기일 듯). 드디어..
- 디테일 패널에서 배열 항목을 추가/삭제하거나 변수를 다시 선택하면 **펼쳐놨던 배열 항목이 다 접히던 것** 수정. 은근히 짜증나던 건데 이제야.
- 위젯 애니메이션 undo/redo 때문에 저장하고 나면 **애니메이션이 텅 비어버릴 수 있던 문제** 수정.
- ListView 내비게이션(인접 항목 이동, 중첩 내비, scroll into view) 개선.

## Fab · Canvas · Doodle

### Fab Agent API and MCP (Experimental)

![Fab Agent API and MCP 항목에 실린 공식 스크린샷 — 안개 낀 숲 레벨의 에디터 뷰포트](/assets/images/ue5-9-new-features/a0c43ccf-159f-4de8-87a6-2e2407bc0790.jpg)

Fab이 검색, 에셋 상세, 라이브러리, 다운로드를 에이전트한테 연다. 카탈로그를 검색하고, 상세를 읽고, 무료 에셋은 라이선스 동의까지 플로우에 넣어서 받아온다. 에디터 쪽 Fab 툴셋은 내 라이브러리 검색이랑 예전에 구매한 것 다운로드·설치까지 된다.

[Fab에 플러그인 두 개 올려놓은](/2026/10/26/report-fab-plugins-release/) 입장에선 생각이 좀 많아진다. 이제 내 플러그인을 찾는 게 사람이 아니라 에이전트일 수도 있다는 거니까. 상품 설명을 에이전트가 읽기 좋게 써야 하나 ㅋㅋ

그리고 Blueprint Analyzer가 "uasset은 바이너리라 LLM이 못 읽으니 텍스트로 바꿔주자"로 시작한 플러그인인데, 엔진이 통째로 그 방향으로 가버렸다. 회고 글에 "요즘엔 AI가 다 읽어준다"고 썼던 걸 5.9가 한 번 더 확인시켜준 기분.

### Unreal Canvas (Experimental)

![Unreal Canvas 소개 이미지](/assets/images/ue5-9-new-features/af6ebc31-3b3c-4ab8-85d2-d92f63135d59.jpg)

카드 기반 생성형 워크스페이스. 이미지, 영상, 메시 같은 걸 AI 에이전트랑 같이 만든다. 에디터 안에서도 되고 스탠드얼론 앱(Unreal Canvas App)으로도 나온다.

여기서 중요한 건 비용 구조다.

> "Unreal Canvas uses a developer's own model provider keys and CLI agents. Epic does not supply or subsidize models and agents, and generation does not route through Epic services, so the cost and the choice of provider rest with the developer."

모델도 키도 내 것, 비용도 내 몫, 에픽 서버는 안 거친다. 5.8 MCP 때부터 "모델은 안 가린다"던 기조 그대로다. 토큰값은 각자 알아서.. ㅎ

### Doodle (Experimental)

에디터 뷰포트 위에 마우스나 스타일러스로 그냥 **낙서**하는 모드. 펜 굵기/모양/색, 지우개, 도형 브러시가 있고 그린 건 월드 북마크로 저장된다. Doodle 플러그인을 켜야 쓸 수 있다.

재밌는 건 공유 대상이 "collaborators **and AI agents**"라고 적혀 있다는 것. 5.8 때 "어디에 뭘 놔줘" 식으로 레벨 배치를 시켜봤었는데, 그 '어디에'를 말 대신 그림으로 찍어줄 수 있게 된 셈이다.

## Web Platform (Experimental) 브라우저에서 도는 언리얼

요게 제일 궁금했던 업데이트

![크롬 브라우저 탭에서 실행 중인 Lyra (mobile deferred)](/assets/images/ue5-9-new-features/171185f2-96a6-4d0d-876f-53686d1fdba4.jpg)

WebAssembly + WebGPU로 브라우저에서 프로젝트를 빌드하고 돌리는 실험 지원이 들어왔다. 스크린샷은 크롬 탭에서 돌아가는 Lyra.

- 에디터에 Web(Wasm)이 다른 플랫폼이랑 나란히 타깃으로 뜬다.
- 호스팅용 페이지 템플릿이랑 배포 툴을 같이 준다.
- 렌더링 티어 2개: 데스크톱 브라우저는 "mobile deferred", 모바일 브라우저는 "mobile forward".
- 마우스·키보드, 컨트롤러, 터치 지원.
- Windows / Mac / Linux 에디터 전부에서 웹 빌드 가능.

4.24에서 HTML5가 엔진 본체에서 빠진 뒤로 언리얼에서 웹은 사실상 남의 얘기였는데, 꽤 오랜만에 돌아왔다. 그리고 5.8에서 모바일 렌더러를 디퍼드 기본으로 바꿔놓은 게 여기로 이어진다. 웹 데스크톱 티어가 그 mobile deferred를 그대로 쓰니까.

제약은 미리 알고 가자.

- **Nanite, Virtual Shadow Map, 하드웨어 레이 트레이싱 미지원.** 풀 "desktop deferred"는 아직 검토 중이라고 함.
- 힙 4GB 상한. wasm64로 컴파일하되 Safari/iOS가 Memory64를 지원 안 해서, 기본은 메모리를 32비트로 낮춰 링크한다.
- 브라우저 최소 사양이 **iOS 27, Chromium 133**.
- emsdk 6.0.10이랑 Wasm 플랫폼 지원으로 빌드한 엔진이 필요하다.
- 본문엔 "currently supports only code-based projects"라고 돼 있는데 SDK 표에는 "Both code and content-only web projects"라고 적혀 있어서 표기가 엇갈린다. 이건 직접 해봐야 알 듯.

6월에 [모바일 캐주얼 프로토타입을 Unity로 만든 이유](/2026/06/11/unreal-dev-unity-prototype/) 중 하나가 패키징 용량이었다. 웹은 용량이 곧 로딩 시간이라 여기선 더 민감할 텐데, 깔게 되면 빈 프로젝트 빌드 용량부터 떠볼 생각.

## 게임플레이 / 프레임워크

여긴 짧게.

- **Mass Characters (Experimental)**: 리플리케이트되는 캐릭터를 Mass로 굴린다. 클라이언트마다 중요도(significance) 높은 몇 명만 풀 Pawn으로, 나머지는 경량 Mass 엔티티 + 인스턴스드 스켈레탈 메시로 복제한다. "캐릭터당 Pawn 하나"로는 못 가던 규모를 노리는 것.
- **Mass Animation and Movement (Experimental)**: 인스턴스드 스킨드 메시에서 블렌드 스페이스랑 레이어 애니메이션이 된다. 군중이 클립 하나씩만 재생하던 한계가 풀림.
- **StateTree**: 상태/태스크의 완료 상태를 런타임에 리포트하고, 진입 조건 평가 없이 바로 점프하는 강제 전이가 생겼다. 루트 간 전환 때 글로벌 evaluator/task 데이터도 유지된다.
- **DebugDraw (Experimental)**: 톤매핑 **이후**에 그리는 락프리 디버그 드로우. 라인을 엄청 많이 그려도 싸고, 포스트프로세스에 색이 안 먹는다. `RewindDebugger.DebugRender.*` CVar가 별칭 없이 `UE.DebugDraw.*`로 이름이 바뀌었으니 쓰던 사람은 주의.
- **Unreal Animation Framework, UAF (Experimental)**: 차세대 노드 기반 애니메이션 런타임 맛보기. Motion Matching, Chooser, StateTree, Montage, Layer Stack을 새 런타임 위에 다시 올렸고 Anim Tree 에디터가 새로 생겼다.
- **GaiA (Experimental)**: 시퀀서 안에서 AI로 애니메이션을 생성한다. 첫 포즈 생성기는 NVIDIA Kimodo. 스플라인을 따라가게 하거나, 텍스트로 스타일을 주거나, 특정 프레임에 키 포즈를 주면 사이를 채워준다.
- **MetaHuman Animator**: 영상 임포트 → 처리 → 익스포트 전 단계를 에이전트나 Python으로 돌릴 수 있다. 릴리스 노트 예시가 "오늘 촬영분 전부 이 메타휴먼에 처리해줘".
- **GAS 수정 두 개**: 스택형 GE의 Overflow Effect가 첫 적용 때 발동하던 것, 태그를 주던 GE가 제거됐는데도 루핑 GameplayCue가 남던 것.
- **CMC `bIgnoreBaseAttachedActors`**: 움직이는 키네마틱 베이스 위에서 그 베이스에 붙은 액터에 캐릭터가 끼는 문제용 옵션.
- **BP 리페어런팅**: 부모를 바꾼 뒤에도 오버라이드 함수가 원래 부모 함수를 가리키고 있으면 이제 노트를 띄워준다.
- **SavePackage**: 저장 에러가 더는 assert로 안 터진다. 릴리스 노트에 "에디터는 데이터 손실 가능성이 있을 때 말고는 크래시 나면 안 된다"는 취지로 적혀 있는데, 맞는 말..

FName 관련 수정도 하나 있다 (인접한 name number끼리 해시 충돌). 9월에 [FName 대소문자 때문에 패키징 빌드에서만 터진 이슈](/2026/09/09/unreal-fname-rule/)로 고생한 뒤라 FName 글자만 보면 눈이 가는데, 그 이슈랑은 다른 건이다. 그건 버그가 아니라 사양이라 안 고쳐짐 ㅎ

## 렌더링 · 모바일

- **Gaussian Splats (Experimental)**: 다른 툴에서 만든 가우시안 스플랫을 PLY/SPZ로 임포트해서 월드에 놓는다. Niagara 연동으로 조작도 된다. 이번 버전 렌더링 신기능은 사실상 이거 하나.
- **레거시 레이 트레이싱 패스 정리 예고**: 라이트 그림자는 MegaLights로 넘어오라고 권장하고, RT AO / Translucency / Skylight 레거시 패스는 `r.RayTracing.*.Supported` CVar로 직접 켜야 한다. 앞으로 제거한다고 못 박았음. 5.8에서 MegaLights가 Production-Ready 된 것의 후속이다.
- **모바일은 신기능보다 수리.** 모바일 디퍼드에서 스태틱 스카이라이트일 때 리플렉션 캡처가 과하게 밝던 것, 스페큘러 하이라이트 값이 폭주하던 것을 고쳤다. 5.8에서 디퍼드를 기본으로 바꾼 뒤의 뒷정리로 보인다.
- **기기 한정 크래시 수정**: Adreno GPU의 GLES `discard` 관련 크래시, Mali-G68 MP5(갤럭시 A54) 크래시, PowerVR GPU의 Vulkan 크래시. 특정 칩셋에서만 터지는 크래시는 재현할 기기가 없으면 손쓸 방법이 없어서, 엔진 버전업으로 사라져 주면 제일 고마운 종류다.
- **Android LandscapeLeft / LandscapeRight 정의 변경**: 애플 기준(홈 버튼 위치)으로 통일하면서 Android 매핑이 조정됐다. 예전에 만든 [자이로 패럴랙스](/2026/04/16/ue5-gyro-parallax-umg/)처럼 기기 방향에 따라 값이 달라지는 코드가 있으면, 올린 뒤에 좌우가 뒤집히지 않았는지 확인해볼 것.
- Android 네이티브 제스처 API 연동(회전 감지 포함), UPL에 `addNamespace` / `additionalJavaSrcDirs` 노드 추가.
- **Windows에서 iOS 빌드가 실패하던 문제 수정.** `.mobileprovision` 로딩 버그였다고 한다.

## 빌드 환경 / 올리기 전 체크

![5.9 지원 플랫폼 SDK 로고 모음](/assets/images/ue5-9-new-features/78ab034d-9561-41ab-aecd-2aaaf1753d27.jpg)

- **Visual Studio 2026 권장**, 최소는 VS 2022 17.14. MSVC 권장 버전은 14.50. (닌텐도 개발이나 구버전 GDK/AGDE는 VS 2022 유지)
- **iOS**: 최소 Xcode 26.0, 최소 OS는 iOS 17. SM6는 iOS 26 이상 + A17 Pro 이상에서 Beta고 프로덕션엔 비권장.
- **Android**: SDK 36 권장, NDK r27c, 최소 설치 SDK 26. 출시용 기본 타깃 SDK가 34로 적혀 있는데, 플레이 스토어가 요구하는 타깃 API는 이미 그보다 높다. 스토어에 올릴 빌드면 프로젝트 설정에서 직접 올려줘야 함.
- **Python 3.13.17** (위에서 말한 그것).
- **FileSystem DDC deprecated.** 파일 시스템 캐시를 쓰던 팀은 Zen Storage Server나 Cloud DDC로 옮기라는 경고가 뜬다. 당장은 config로 끌 수 있다.
- **Linux**: Rocky/RHEL 8은 이번까진 되지만 UE6에서 지원 종료 예고.

### UBACloud (Experimental)

Horde 서버에 UBA를 물려서 빌드를 분산해 쓰는 중이라 이건 따로 적는다.

UBA 헬퍼를 **내 GCP나 AWS 계정의 스팟 VM**으로 띄워주는 기능이다. 빌드가 코어를 필요로 할 때만 VM이 뜨고 5분 놀면 내려간다. 셋업은 한 명이 `Engine\Extras\UBACloud\UBACloud.bat setup gcp`(또는 `setup aws`)를 한 번 돌리고, 나머지는 `UBACloud.bat token add`가 뱉어주는 `BuildConfiguration.xml`만 받으면 된다고 한다. 브로커가 Horde 호환이라 엔진 수정도 필요 없다.

빌드 머신을 사서 관리할 여력은 없는데 풀 리빌드는 종종 도는 소규모 팀한테 딱 맞는 그림이다. 스팟 요금이 얼마나 나올지는 돌려봐야 알겠지만.

### Lore 플러그인

![Lore 로고](/assets/images/ue5-9-new-features/67f0e17f-cad1-46b0-9215-3abe6452d723.png)

5.8 글에서 State of Unreal 때 같이 풀렸다고 적었던 에픽의 오픈소스 VCS **Lore**. UEFN에만 있던 플러그인이 언리얼 엔진으로 들어왔다. 로컬이나 셀프호스트 Lore 서버에 붙어서 에디터 안에서 변경 추적이랑 서브밋을 하고, Python이랑 Unreal MCP로 소스 컨트롤 워크플로를 스크립팅하거나 에이전트한테 맡길 수도 있다.

난 아직 git + lazygit 조합이라 당장 옮길 일은 없다. 그래도 바이너리 애셋 때문에 git이 버거워지는 순간이 오면 후보에 올려볼 만함.

## 그 외 (제목만)

내 영역이 아니라 깊게는 못 보는 것들.

- **Skeletal Mesh Modeling Tools**: 쿼드 메시 임포트(Retain Polygons 옵션), GPU 기반 선택 백엔드(엣지 루프 선택, 실시간 마키 프리뷰).
- **Markerless Motion Capture (Beta)**: 카메라 기울기 보정, SMPL-FN 스켈레톤으로 리타기팅 품질 개선.
- **Movie Render Graph**: PSD 멀티레이어 출력, 180도 파노라마, Quick Render 기본 구성, Unreal Assistant/MCP로 그래프 세팅이랑 렌더 잡 시작.
- **nDisplay (Beta)**: ICVFX 콘텐츠를 Movie Render Graph로 프리렌더, 뷰포트 경계 이음매 없는 Seamless Bloom.
- **Composure (Beta)**: 새 패스들(Resample, Sharpen, Chromatic Aberration 등), PIE 라이브 편집, Python/MCP 연동.
- **OpenXR 확장 (Beta)**: 영속 공간 앵커로 MR 콘텐츠를 실제 위치에 고정.

## 정리

- 5.9는 **렌더링 버전이 아니라 워크플로 버전.** MCP·Python·Unreal Assistant가 주인공이고 렌더링 신기능은 Gaussian Splats 정도다.
- **External Agents**로 Claude Code나 Codex를 에디터 패널에서 바로 고른다. 5.8 때처럼 `.mcp.json` 찾아 헤맬 일이 줄었다.
- **Unreal MCP 툴셋**이 소스 컨트롤·월드 셋업·Input 같은 프로덕션 시스템까지 내려왔고, 진행률 스트리밍이 붙었다.
- UI 쪽은 **WidgetFinder, BindWidget 토글, Common UI 입력 라우팅(Beta)**, 거기에 Designer↔Graph 단축키 같은 소소한 것까지 실속이 많다.
- **Web(Wasm) 플랫폼**이 Experimental로 돌아왔다. Nanite/VSM/HWRT 없음, 힙 4GB 상한.
- 올리기 전 체크: **VS 2026 권장 / Xcode 26 / Python 3.13 / FileSystem DDC deprecated / 레거시 RT 패스 / Android 가로 방향 정의.**
- 새 기능은 **대부분 Experimental**이다. 프로덕션에 바로 올릴 버전이라기보단 "UE6에선 이런 식으로 일하게 될 거다"를 미리 보여주는 버전에 가깝다.

5.8 때 MCP 플러그인을 두고 "UE6 파이프라인의 첫 발"이라고 썼는데, 5.9는 두 번째 발을 꽤 크게 디뎠다. 이쯤 되면 5.10도 나오는 거 아닌가 싶고.. ㅋㅋ

시간 날 때 깔아서 External Agents랑 WidgetFinder부터 만져볼 예정.

## 출처

- Epic Games, [Unreal Engine 5.9 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes)  본문의 인용과 이미지
