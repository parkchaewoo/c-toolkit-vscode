# C Toolkit for Visual Studio Code

임베디드 C 작업을 위한 VS Code 확장입니다. **MISRA C 규칙 검사**, **관계 창(누가 부르는지 · 무엇을 부르는지)**, **색 테마 15개**, **글꼴·보기 설정**이 하나에 들어 있습니다.

> **라이선스 번호가 있어야 쓸 수 있습니다.** 번호는 저작권자에게서 받습니다. 번호 없이도 색 테마와 파일 아이콘은 됩니다.

![C Toolkit 화면: 아침 (밝은) 테마. 함수 · 변수 · enum 값 · 타입마다 다른 색, 코드 옆 안내, 아래 상태 표시줄에 검사(방패)와 탐색](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/toolkit-c-light.png)

| 들어 있는 것 | 처음 쓰는 법 |
|---|---|
| **규칙 검사** — MISRA C (2004 · 2012 · 2023 · 2025), CERT C, CWE | C 파일을 열면 바로 검사. 상태 표시줄의 방패 아이콘으로 검사 기준 고르기 |
| **코드 탐색** — 관계 창, 호출 그림, 블록 모델 · UML 모델, RTE 연결(ARXML), 값의 출처, 스택 사용량, 책갈피 | C 파일에서 `Ctrl+Alt+R` |
| **색 테마 15개 (어두운 7 · 밝은 8) + 파일 아이콘** — C 의 함수 · enum 값 · 전역/지역 변수 · 매개변수 · 구조체 멤버까지 색 | `Ctrl+K Ctrl+T` |
| **글꼴·보기 설정** — 글씨체 · 크기 · 간격 · 굵게 · 커서 · 추천 조합 | 명령 팔레트 → **C Toolkit: 글꼴·보기 설정 고르기** |

두 기능 모두 `depend.inc`(-D define, -I include 폴더) 기준으로 **실제로 컴파일되는 코드만** 봅니다. 안 쓰는 `#if` 구간은 파일을 열자마자 흐리게 보입니다. C 표준 헤더(`stdint.h` · `stdbool.h` · `string.h` 등)는 include 폴더에 없어도 기본 헤더로 읽습니다. **코드는 PC 밖으로 나가지 않습니다** (검사와 분석은 모두 이 PC 의 VS Code 안에서 합니다).

## 설치

VS Code 확장 보기(`Ctrl+Shift+X`)에서 **C Toolkit** 을 검색해 설치합니다. 업데이트는 VS Code 가 알아서 합니다.
zip 으로 설치한 예전 C Toolkit(1.2.0 이하)이 있으면, 책갈피와 가져온 설정 파일을 옮긴 뒤 예전 것을 지울지 묻습니다.

## 라이선스 번호 넣기 (처음 한 번)

1. C 파일을 열면 아래 상태 표시줄에 **🔒 C Toolkit** 이 보이고, "라이선스 번호를 넣어야 …" 알림이 나옵니다.
2. **번호 넣기** (또는 자물쇠, 또는 명령 팔레트 → **C Toolkit: 라이선스 번호 넣기**) → 번호 입력 → Enter. 띄어쓰기 · `-` · 대소문자는 상관없습니다.
3. 맞으면 다시 불러오지 않아도 바로 모든 기능이 켜집니다. 이 PC 에서는 한 번만 넣으면 되고, 업데이트해도 그대로입니다.

| 잠겨 있을 때 | 번호 넣기 |
|---|---|
| ![번호를 넣기 전: 상태 표시줄에 자물쇠, 오른쪽 아래에 번호 넣기 알림](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/toolkit-license-locked.png) | ![라이선스 번호 입력 창 (틀렸을 때)](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/toolkit-license-box.png) |

- PC 를 넘겨줄 때: 명령 팔레트 → **C Toolkit: 라이선스 번호 지우기 (이 PC)**
- 여러 PC 에 미리 넣어 두려면 환경 변수 `C_TOOLKIT_LICENSE` 에 번호를 넣어도 됩니다.

## 규칙 검사

- 기본으로 **MISRA C:2012 · CERT C · CWE · HIS 메트릭 · CPU 트랩**을 검사합니다. 상태 표시줄 방패 → **검사할 표준 켜기 · 끄기** 에서 체크로 켜고 끕니다 (MISRA C:2004 · 2023 · 2025 도). 고르기만 하면 되는 기준 파일도 들어 있습니다.
- 입력하는 동안 바로 밑줄로 알려 주고, 마우스를 올리면 왜 문제인지 · 어떻게 고치는지 보여 줍니다.
- 고칠 방법이 정해진 위반(`{ }` 감싸기, `default:` · `else` 추가, `(void)`, `U` 접미사 등)은 **바뀔 내용을 미리 보고, 체크한 것만** 고칩니다.
- **코드 메트릭 (HIS)**: v(G) · PATH · STMT · LEVEL · CALLS · CALLING · COMF 등을 재서, 기준을 넘는 함수를 MISRA 처럼 표시하고 보고서(CSV)로 냅니다.
- **CPU 트랩 · 리셋 위험**: 0 확인 없는 정수 · 실수 나누기, 범위를 모르는 실수 → 정수 변환과 NaN · ∞, 실수 넘침, 정수 비트를 실수로 읽기를 경고합니다 (트랩을 켠 환경에서 리셋으로 이어지는 연산). 앞에서 확인하거나 범위를 제한한 코드(`fabsf(b) > EPS`, `if (x > 255.0f) { x = 255.0f; }`, `fminf` · `CLAMP` 등)는 조용합니다.
- 이 줄 · 이 파일만 예외로 두기, 사내 규칙 추가, HTML · CSV · SARIF · JSON 리포트.

| 밑줄 | 마우스 설명 |
|---|---|
| ![검사 결과 밑줄](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/03-squiggles.png) | ![규칙 설명과 고치는 법](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/04-hover.png) |

## 코드 탐색

- **관계 창**: 커서에 있는 함수를 누가 부르는지 · 무엇을 부르는지, 전역 변수와 구조체 멤버를 어디서 읽고 쓰는지.
- **그림**: 호출 관계를 상자와 화살표로 (SVG · PNG 저장), 호출 순서 그림, 상태 전이도.
- **매크로 정의 흐름**: 매크로 값이 어디서 왔는지(다른 매크로, 정의를 감싼 `#if`, depend.inc 의 `-D`)와 어디에 쓰이는지를 그림으로.
- **매크로 · enum 값 한눈에**: `#define C B` 줄 끝에 `⇒ C = B = A = 1`, 값을 쓰지 않은 enum 상수 옆에 `= 1`, "이 파일에서 쓰는 매크로" 표 (값 · 펼친 단계 · 정의된 곳 · 쓰는 줄).
- **구조체 끝까지 펼치기**: 정의 미리보기에서 버튼 하나로 안의 구조체 · 배열까지 멤버마다 위치 · 크기 · 빈 칸.
- **이 파일의 헤더**: `#include` 줄 끝에 읽는 순서와 실제로 쓰는 이름, 안 쓰는 include · 두 번 쓴 include · include 순서에 기대는 헤더를 알려 줍니다. 헤더 안의 include 까지 읽는 순서대로 보여 주는 표. 함수 · 변수 · 타입 · 매크로에 마우스를 올리면 어느 헤더에 선언됐는지와 거쳐 온 include(`app.h → sens.h`).
- **실수를 줄이는 안내**: `#if` · `#define` 의 정의 안 된 이름(`TURBO_ON (정의 안 됨)`)과 `#if` 에 쓴 enum 상수, 함수를 부를 때 매개변수 범위와 `@param` 설명, 숫자의 16진 · 2진 · 비트 칸 그림, 실수의 IEEE 754 풀이(저장되는 값 · 16진)와 8진수(`010`) 실수, 멀리 떨어진 `}` · `#endif` 가 무엇을 닫는지, 구조체의 빈 칸(정렬).
- **레지스터 비트 그림**: 마스크 매크로로 레지스터 칸 그림. 레지스터에 쓰는 값을 칸마다 풀고(`MODE = 2 = LOOP`), 예약 비트에 쓰기 · 칸보다 큰 값이 옆 칸으로 넘치는 것을 알려 줍니다.
- **상수 배열을 표 · 그래프로**: 보정 맵 · 변환표에 마우스를 올리면 색 칠한 표나 그래프, 축 배열, 잘못 친 값(튀는 값) 표시.
- **#if 위치**: 줄 번호 옆 `#if` 겹마다 색 띠(켜짐 · 꺼짐), 화면 위 고정 줄과 경로 표시에 지금 `#if` · `#else`.
- **함수 위 요약 한 줄**(부르는 곳 · 복잡도 · 스택 · 전역 쓰기), **구조체 멤버 쓰임**(읽기 · 쓰기 수, 안 쓰는 멤버), **모듈 관계 그림**(함수에서 함수로 이어진 선 · UML 컴포넌트 다이어그램 요약, 순환은 빨간 선), **따라간 길**(F12 로 들어간 길을 나무 모양으로).
- 호출 순서 그림이 커서를 따라가고, 그림 내보내기에 **XMI (UML 2.1)**.
- **블록 모델**: 함수를 블록과 선으로 — 왼쪽 입력, 오른쪽 출력, 문장마다 블록(종류 · 읽기 · 쓰기), 조건은 참 / 거짓 칸, 값이 어디서 와서 어디로 가는지 이어 주는 선. 마우스를 올리면 그 블록의 선만 켜지고, 함수 호출을 두 번 누르면 그 함수 안으로. 색은 VS Code 테마를 따릅니다.
- **UML 모델**: 폴더 · 파일 · 함수 · 자료형을 UML 모델로 읽어 상세 설계 쪽(인터페이스 그림 · 표, 동작 흐름, 호출 순서)으로 보여 주고, 브라우저로 보는 HTML 과 **XMI 2.1** 로 내보냅니다.
- **RTE 연결 (ARXML)**: `Rte_Write_…` · `Rte_Read_…` · `Rte_Call_…` · `Rte_CData_…` 가 어디서 어디로 연결되는지 — 컴포지션의 커넥터를 따라 상대 SWC, 상대편 코드, 실행되는 러너블, 버스 신호까지. 보정 파라미터(`Rte_CData`) · 러너블 사이 변수(`Rte_IrvRead` / `IrvWrite`) · 인스턴스 메모리(`Rte_Pim`)는 쓰는 러너블 → 읽는 러너블. 마우스 · Ctrl+클릭 · 관계 창 · 연결 그림 · 정의 미리보기 옆 RTE 연결 창(커서를 따라감). ARXML 은 depend.inc 처럼 한 번 정해 두면 됩니다.
- **코드 옆 안내를 색으로 구분**: 정보(값 · union 크기 · 빠진 enum case · 실행 조건)는 파란 상자, 코딩 룰 위반은 주황(오류는 빨강) 상자. enum 상수 표.
- **함수 상세 설계 문서**: 함수마다 표와 구현 흐름도를 Markdown · CSV · **UML 2.1 XMI**(활동 다이어그램)로.
- 값의 출처, 이 줄이 실행되는 조건, 스택 사용량, 매크로 펼침, 변경 영향, 안 쓰는 코드, 책갈피 + 메모.

| 호출 그림 | 함수 정보 카드 |
|---|---|
| ![호출 관계 그림](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/05-graph.png) | ![함수에 마우스를 올리면 나오는 카드](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/06-hover-card.png) |

| 블록 모델 | UML 모델 |
|---|---|
| ![블록 모델: 입력 · 블록 · 갈래 · 출력과 값 선](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/07-block-model.png) | ![UML 모델: 모델 나무와 상세 설계 쪽](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/08-uml-model.png) |

| RTE 연결 그림 (러너블) | 정의 미리보기 옆 RTE 연결 창 |
|---|---|
| ![RTE 연결 그림: 왼쪽 보내는 곳, 가운데 러너블, 오른쪽 받는 곳](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/09-rte-connections.png) | ![아래 패널의 RTE 연결 창: 쓰는 러너블 → 러너블 사이 변수 → 읽는 러너블](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/10-rte-panel.png) |

## 색 테마와 파일 아이콘

| 어두운 | 밝은 |
|---|---|
| 숯 · 석판 · 자정 · 올리브 · 밤하늘 · 라벤더 · 심해 | 백지 · 고전 · 선명 · 아침 · 모래 · 안개 · 단정 · 자두 |

- 개발자들이 오래 써 온 색 배치를 따라 만들었고, 코드 글자는 모두 바탕과 대비 4.5:1 이 넘습니다.
- C 의 함수 · 변수 · 매개변수 · 구조체 멤버 · 매크로 · enum 값 색은 C Toolkit 의 색인이 알려 줍니다.
- C · Python · BAT · PowerShell · XML(.xdm) · Makefile 이 같은 색 규칙을 씁니다. 파일 아이콘: 명령 팔레트 → "파일 아이콘 테마" → **C Toolkit 파일 아이콘**.

![테마 15개로 같은 C 파일을 연 화면](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/toolkit-themes.png)

| 안 쓰는 #if 흐리게 | XML(.xdm) |
|---|---|
| ![안 쓰는 #if 구간이 흐리게](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/toolkit-dim-light.png) | ![XML 설정 파일 색](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/toolkit-xdm-light.png) |

## 글꼴·보기 설정

명령 팔레트 → **C Toolkit: 글꼴·보기 설정 고르기**. 처음에는 모두 VS Code 기본 그대로이고, 위아래로 옮기면 바로 보입니다 (Esc 로 되돌리기).

- 추천 조합: 한글 주석이 많을 때 · 오래 봐도 편하게 · 한 화면에 많이 · 발표·회의 화면 · 기호 합자 · 공백·탭 확인 · 클래식(고전 테마) · VS Code 기본으로
- 글씨체 13 · 글자 크기 · 자간 · 줄 간격 · 굵게 · 주석 기울임 · 기호 합자 · 공백/탭 보이기 · 커서 모양
- 설치되지 않은 글꼴을 고르면 내려받는 곳을 열어 줍니다.

| 처음 목록 | 추천 조합 |
|---|---|
| ![글꼴·보기 설정 첫 목록](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/toolkit-look-menu.png) | ![추천 조합을 고르는 동안 바로 보이는 모습](https://raw.githubusercontent.com/parkchaewoo/c-toolkit-vscode/main/images/toolkit-look-preset.png) |

## 켜고 끄기

설정에서 "C Toolkit" 을 검색합니다. `cToolkit.checker.enabled` (규칙 검사), `cToolkit.navigator.enabled` (코드 탐색) — 창을 다시 불러오면 적용됩니다.

## 상표 · 라이선스

- MISRA 는 The MISRA Consortium Limited 의 등록 상표입니다. C Toolkit 은 MISRA 에서 인증받거나 승인받은 제품이 아니며, 규칙 설명은 원문이 아니라 직접 쓴 요약입니다. 인증용 보고서는 인증받은 정식 검사 도구로 만드세요.
- 사용 조건: [LICENSE](https://github.com/parkchaewoo/c-toolkit-vscode/blob/main/LICENSE.txt) — 라이선스 번호를 받은 사람만 쓸 수 있습니다.
