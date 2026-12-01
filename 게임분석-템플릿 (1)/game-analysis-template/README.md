# 게임 분석 템플릿

실제 게임 하나를 골라 화면을 분석하고, 클래스 설계와 자료구조 · 알고리즘을 정리하는 문서 틀입니다.

## 들어 있는 것

```text
game-analysis-template/
├─ README.md                  이 파일
├─ template/                  빈 템플릿 (이 폴더를 복사해서 씁니다)
│  ├─ game-analysis.md
│  └─ images/                 game-screen · class-diagram · ds-1 · ds-2 · algo-1 · algo-2 (.png 자리)
└─ example-tetris/            테트리스로 채운 예시
   ├─ tetris-analysis.md
   └─ images/                 클래스 다이어그램, 자료구조 2장, 알고리즘 4장 (+ 게임 화면 자리)
```

## 문서 구성

1. **게임 정보** — 제목, 출시 연도 · 개발, 장르, 분석한 판, 한 줄 요약
2. **실제 게임 분석** — 게임 화면 PNG, 화면에서 찾은 요소 표, 관찰한 규칙
3. **클래스 설계** — 클래스 다이어그램 PNG, 아래에 클래스 설명 표 · 관계 표 · 설계 판단
4. **자료구조와 알고리즘** — 항목마다 그림 PNG와 설명 (담는 것 · 이유 · 단계 · 시간 복잡도 · 코드), 마지막에 한눈에 정리 표
5. **참고 자료** — 그림 출처

## 쓰는 순서

1. `template` 폴더를 통째로 복사하고 이름을 게임 이름으로 바꿉니다 (예: `pong-analysis`).
2. `game-analysis.md`를 엽니다. VS Code라면 `Ctrl + Shift + V`로 미리보기를 띄우면 그림까지 보입니다.
3. 그림은 `images` 폴더의 같은 이름 PNG를 덮어쓰면 문서에 바로 나타납니다. 그림을 더 넣으려면 파일을 추가하고 `![설명](images/파일이름.png)` 줄을 복사합니다.
4. 표의 빈칸과 ( ) 안내 문장을 채우고, 다 쓰면 안내 문장은 지웁니다.
5. 막히면 `example-tetris/tetris-analysis.md`에서 같은 칸을 어떻게 채웠는지 봅니다.

## 그림 만드는 법

- **게임 화면:** 직접 플레이하며 캡처합니다 (Windows: `Win + Shift + S`). 다른 곳의 이미지를 쓰면 4장 참고 자료에 출처를 적습니다.
- **클래스 다이어그램:** draw.io (diagrams.net), PowerPoint, 손으로 그린 그림 사진 무엇이든 좋습니다. PNG로 저장해 `class-diagram.png`를 바꿉니다.
- **자료구조 · 알고리즘 그림:** 배열의 칸, 큐의 앞과 뒤, 단계별 전후처럼 "무엇이 어떻게 바뀌는지"가 보이게 그립니다.

## 클래스 다이어그램 표기법 (UML)

| 그림 | 뜻 | 테트리스 예 |
| --- | --- | --- |
| 실선 + 빈 삼각형 | 상속 (자식 → 부모) | `TShape` → `Tetromino` |
| 점선 + 빈 삼각형 | 인터페이스 구현 | `KeyboardInput` → `IInputSource` |
| 검은 마름모 + 실선 | 포함 (전체가 부분을 만들고 가진다) | `TetrisGame` ◆— `Board` |
| 실선 화살표 | 연관 (필드로 가리킨다) | `TetrisGame` → `Tetromino` (현재 블록) |
| 점선 화살표 | 사용 · 생성 (잠깐 쓴다) | `PieceBag` ⇢ `Tetromino` |

상자 안: `+` public, `-` private, `#` protected · 추상 클래스는 이름을 기울여 쓰거나 «abstract», 인터페이스는 «interface»를 붙입니다.
