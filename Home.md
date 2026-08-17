# SceneKit에서 RealityKit으로

`2026TechMap_tutorial`의 학습 위키입니다. 이 프로젝트는 **개발자가 선언한 것만 존재하는 SceneKit의 닫힌 방**에서 출발해, **실제 공간의 정보를 받아들이는 RealityKit + ARKit 경험**으로 나아갑니다. 돼지 캐릭터의 탈출과 숨바꼭질은 기능 목록을 외우기 위한 장치가 아니라, 3D 세계를 만드는 방식이 어떻게 달라지는지 몸으로 이해하기 위한 이야기입니다.

## 이 위키에서 얻을 것

- SceneKit의 `SCNScene`·`SCNNode` 트리가 공간, 모델, 물리, 행동을 어떻게 조직하는지
- RealityKit의 Entity–Component–System(ECS)이 같은 문제를 어떻게 나누는지
- `AnchorEntity`, ARKit 평면 탐지, 장면 재구성이 “현실을 읽는다”는 말에서 각각 맡는 역할
- 기존 SceneKit 코드를 RealityKit으로 옮길 때 API 치환이 아니라 어떤 설계 결정을 다시 내려야 하는지
- 현재 프로젝트의 Chapter 1에서 확정된 사실과 Chapter 2–4에서 **아직 설계하지 않은** 내용을 구별하는 법

## 권장 학습 순서

1. [시작하기](시작하기) — 이야기, 프레임워크 역할, 4개 챕터의 지도
2. [SceneKit](SceneKit) — 닫힌 씬 그래프, 좌표계, 에셋, 행동과 물리
3. [RealityKit](RealityKit) — ECS, 앵커, ARKit 공간 정보, 실기기 검증
4. [비교와 마이그레이션](비교와-마이그레이션) — 구조를 번역하는 방법과 마이그레이션 체크리스트

## 읽는 방법

각 페이지에서 다음 표시를 구분합니다.

| 표시 | 뜻 |
| --- | --- |
| **확정된 프로젝트 범위** | 현재 설계·계획 문서가 승인한 내용입니다. |
| **학습 예시** | 개념을 짧게 드러내기 위한 코드입니다. 앱에 이미 존재한다고 뜻하지 않습니다. |
| **향후 장의 예고** | Chapter 2–4에서 다룰 방향이며, 세부 구현이 확정된 것은 아닙니다. |
| **실기기 확인 필요** | 카메라, ARKit 설정, 센서, 주변 환경이 결과에 영향을 줄 수 있습니다. |

## 현재 범위

현재 상세하게 설계·계획된 구현 범위는 Chapter 1 `ClosedWorld`입니다. SwiftUI 안에 `SCNView`를 배치하고, 방·돼지·가짜 소파·이동 액션·노드 탐구를 씬 뷰와 분리해 학습하는 구성이 핵심입니다. Chapter 2의 평면 앵커링, Chapter 3의 실제 오클루전, Chapter 4의 회고형 비교는 이 위키에서 개념을 먼저 배우되 프로젝트의 완료 기능으로 취급하지 않습니다.

## 한 문장으로 보는 차이

> SceneKit은 내가 만든 씬 그래프를 충실히 렌더링한다. RealityKit은 ECS로 콘텐츠를 구성하고, ARKit이 얻은 실제 환경의 기준에 그 콘텐츠를 연결할 수 있다.

RealityKit이 곧 ARKit은 아닙니다. RealityKit은 3D 렌더링·애니메이션·물리·ECS를 제공하는 엔진이고, ARKit은 기기 움직임 추적·평면 탐지·이미지 인식·장면 재구성과 같은 현실 인식 정보를 제공합니다. 두 프레임워크가 함께 작동할 때 “진짜 방 안에 있는 것처럼 보이는” 경험이 만들어집니다.

## 출발점 자료

- [프로젝트 컨셉 노트](https://github.com/DeveloperAcademy-POSTECH/2026TechMap_tutorial/blob/main/%EC%94%AC%ED%82%B7%EC%97%90%EC%84%9C_%EB%A6%AC%EC%96%BC%EB%A6%AC%ED%8B%B0%ED%82%B7%EC%9C%BC%EB%A1%9C_%EC%BB%A8%EC%85%89%EB%85%B8%ED%8A%B8.md)
- [Chapter 1 설계](https://github.com/DeveloperAcademy-POSTECH/2026TechMap_tutorial/blob/main/docs/superpowers/specs/2026-08-10-ch1-scenekit-closed-world-design.md)
- [Bring your SceneKit project to RealityKit — WWDC25](https://developer.apple.com/videos/play/wwdc2025/288/)
