# RealityKit — ECS, 앵커, 실제 환경의 기준

## RealityKit을 한 문장으로 읽기

RealityKit은 모델을 렌더링하고, 애니메이션·물리·오디오·상호작용을 구성할 수 있는 현대적인 고수준 3D 엔진입니다. 구조의 중심은 **Entity–Component–System(ECS)** 입니다. Entity는 씬에 놓는 대상, Component는 대상에 붙는 기능별 상태, System은 같은 조건의 대상들을 갱신하는 규칙입니다.

```text
Piggy (Entity)
├── Transform: 위치·회전·크기
├── ModelComponent: 메시와 재질
├── CollisionComponent: 보이지 않는 충돌 모양
└── PhysicsBodyComponent: 질량·중력·물리 모드

Physics System → 물리 Component를 가진 모든 Entity를 갱신
```

Entity에도 부모·자식 계층은 있습니다. ECS는 트리를 없애는 방식이 아니라, **보이는 것·물리·상태·반복 로직을 어떤 경계로 나눌지**를 바꾸는 방식입니다.

## Entity, Component, System을 구분하기

| 요소 | 하는 일 | 돼지 예시 | 피해야 할 오해 |
| --- | --- | --- | --- |
| Entity | 씬에 놓인 대상·변환·계층의 중심 | `pig`, `anchor`, 보이지 않는 트리거 | Entity가 단순 ID만이고 계층이 없다는 뜻은 아닙니다. |
| Component | 한 기능에 필요한 데이터와 설정 | 모델, 충돌 shape, 물리 body, 숨기 목표 | 같은 타입 Component는 Entity 하나에 하나만 둡니다. 새 값은 기존 값을 대체합니다. |
| System | 조건에 맞는 Entity를 반복해서 갱신 | `HideIntent`가 있는 캐릭터를 매 프레임 이동 | 모든 로직을 무조건 System으로 옮겨야 한다는 뜻은 아닙니다. |

`ModelEntity`는 모델을 나타내기 편하도록 여러 기능을 조합한 RealityKit 제공 타입입니다. 내부 원리를 볼 때는 “`Entity`에 `ModelComponent`가 이미 붙어 있는 편의형”이라고 이해하면 좋습니다.

## Component로 기능을 조합하는 예시

```swift
let shape = ShapeResource.generateSphere(radius: 0.1)
let pig = ModelEntity(
    mesh: .generateSphere(radius: 0.1),
    materials: [SimpleMaterial(color: .systemPink, isMetallic: false)]
)

pig.components.set(CollisionComponent(shapes: [shape]))
pig.components.set(PhysicsBodyComponent(
    shapes: [shape], mass: 1, material: nil, mode: .dynamic
))
```

이 코드에는 보이는 sphere와 충돌에 쓰는 sphere가 별도로 드러납니다. 현실적인 모델일수록 렌더링 메시 그대로를 충돌에 쓰는 것은 비쌀 수 있으므로, 충돌 shape는 보통 더 단순한 보이지 않는 형태로 설계합니다. RealityKit 물리 시뮬레이션에 참여하려면 `PhysicsBodyComponent`와 `CollisionComponent`가 모두 필요합니다. 동적으로 움직이는 물체의 속도까지 제어하려면 `PhysicsMotionComponent`도 관련됩니다.

## System: 여러 대상에 같은 규칙을 적용하기

SceneKit에서 여러 노드에 같은 반복 행동을 부여하려면 각 노드에서 action을 실행하거나 별도의 관리 코드가 필요할 수 있습니다. RealityKit에서는 “숨기 목표를 가진 모든 Entity”처럼 조건을 Component로 표현하고, System이 한 번에 조회할 수 있습니다.

```swift
struct HideIntent: Component {
    var target: SIMD3<Float>
}

final class HideSystem: System {
    required init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        // HideIntent를 가진 Entity만 조회해 목표 쪽으로 갱신한다.
    }
}
```

이 코드는 구조를 보여 주는 골격입니다. 실제 System은 Entity query, 갱신 주기, 컴포넌트 등록과 System 등록, 프레임 시간 보정을 설계해야 합니다. 핵심은 다음과 같습니다.

- Entity별로 다른 목표 위치·속도·상태는 Component에 둡니다.
- “숨기 행동을 갱신한다”는 공통 알고리즘은 System에 둡니다.
- System은 매 업데이트에 불필요한 일을 하지 않고, 필요한 Component 조합만 조회합니다.
- 한 번만 일어나는 UI 이벤트나 단순한 연출을 항상 System으로 만들 필요는 없습니다.

## 앵커: 가상 좌표계를 실제 환경의 기준에 붙이기

`AnchorEntity`는 Entity 계층을 씬에 연결하는 특별한 시작점입니다. 월드 원점에 고정할 수도 있고, ARKit이 찾은 수평면·수직면 같은 조건에 붙일 수도 있습니다.

```swift
let anchor = AnchorEntity(.plane(
    .horizontal,
    classification: .any,
    minimumBounds: SIMD2<Float>(0.2, 0.2)
))

anchor.addChild(pig)
arView.scene.addAnchor(anchor)
```

이 코드는 “가로 20cm 이상인 적절한 수평면을 찾으면, 그 기준 아래에 `pig`를 둔다”는 의도를 표현합니다. 앵커가 실제 바닥이나 테이블로 결정된 뒤에는 그 자식 Entity가 그 기준 좌표계를 따릅니다.

### 앵커의 종류를 목적에 맞게 고르기

| 기준 | 적합한 질문 | 예 |
| --- | --- | --- |
| 월드 원점 | “AR 환경이 아니라 가상 월드의 중심에 둘까?” | `AnchorEntity(world: .zero)` |
| 평면 | “발견된 바닥·테이블 위에 둘까?” | `AnchorEntity(.plane(.horizontal))` |
| 이미지·객체 등 추적 결과 | “특정 실제 기준을 발견했을 때 시작할까?” | ARKit 설정과 추적 데이터에 맞춘 앵커 설계 |
| 장면 재구성 결과 | “환경의 형태와 관계를 맺어야 하나?” | 지원 기기와 설정을 확인한 뒤 mesh·occlusion 기능 검토 |

앵커는 “현실의 의미를 알아내는 AI”가 아닙니다. 예를 들어 평면 앵커는 표면의 기하학적 조건을 찾는 것이지, 그것이 소파·식탁·바닥 중 무엇인지 완전하게 이해하는 것은 아닙니다. 필요한 의미 수준에 맞춰 ARKit의 입력, 자체 분류, 사용자 배치 UI를 함께 설계해야 합니다.

## RealityKit과 ARKit의 역할 분담

```text
카메라·IMU·LiDAR 등 기기 입력
            ↓
ARKit: 추적, 평면 탐지, raycast, 장면 재구성
            ↓
RealityKit: AnchorEntity 기준으로 Entity를 배치·렌더링·물리 처리
            ↓
ARView 또는 플랫폼별 RealityView: 사용자에게 합성된 장면 표시
```

| 필요한 경험 | 주로 확인할 것 |
| --- | --- |
| 바닥에 캐릭터 놓기 | ARKit 추적 상태, 평면 탐지, `AnchorEntity` 조건 |
| 화면 탭한 곳에 배치 | 화면 점에서 raycast해 실제 표면과 만나는 결과 |
| 실제 가구의 형태와 관계 맺기 | 장면 재구성 지원 여부, mesh의 품질, 환경 조건 |
| 사람이 앞을 지날 때 가리기 | 사람 오클루전 지원, 깊이 정보, 설정 |
| 가구 뒤에 가상 캐릭터 숨기 | 환경 mesh·오클루전 전략, 실기기에서의 시각 검증 |

ARKit의 장면 재구성은 실제 환경의 모양을 추정한 polygon mesh를 제공합니다. 이는 현실을 완벽히 복제하는 보증이 아니라, 지원되는 하드웨어·조명·표면·세션 설정 아래 얻는 추정치입니다. 평면 탐지를 함께 쓰면 ARKit이 mesh 정보를 평면 정보로 다듬을 수 있습니다.

## 어떤 표시 뷰를 쓸까

| 플랫폼·상황 | 보통의 출발점 | 주의점 |
| --- | --- | --- |
| iOS/iPadOS에서 AR 카메라 경험 | `ARView` | AR 세션과 앵커를 구성하고 권한·기기 상태를 다룹니다. |
| visionOS의 SwiftUI 공간 경험 | `RealityView` | 창, 볼륨, immersive space 등 표시 맥락과 공간 권한을 함께 설계합니다. |
| 제작된 비-AR 3D 장면 | RealityKit Scene/Entity 구성 | 앵커가 실제 환경을 의미해야 하는지부터 판단합니다. |

현재 프로젝트의 Chapter 1은 `SCNView`를 SwiftUI에 감싼 SceneKit 단계입니다. Chapter 2 이후 어떤 RealityKit 뷰를 택할지는 대상 플랫폼과 실제 공간 인식 요구가 확정된 뒤에 결정해야 하며, 이 위키의 예시는 이를 미리 구현했다는 뜻이 아닙니다.

## 실기기 검증 체크리스트

1. AR 세션 권한과 tracking 상태가 원하는 수준인가?
2. 목표 평면이 충분히 발견됐는가? 작은·반사되는·어두운 표면은 결과를 바꿀 수 있습니다.
3. 앵커 아래 Entity의 scale과 원점이 실제 크기에 맞는가?
4. raycast와 hit-test가 가상 Entity 대상인지 실제 표면 대상인지 구분했는가?
5. 장면 재구성·오클루전에 필요한 기기 지원을 확인했는가?
6. 녹화나 실제 관찰로 전경·배경·그림자의 시각적 관계를 검토했는가?

## 다음 읽기

[비교와 마이그레이션](비교와-마이그레이션)에서 SceneKit의 노드·액션·물리 모델을 ECS와 앵커 관점으로 번역하는 순서를 살펴봅니다.

## 참고

- [Understanding the modular architecture of RealityKit](https://developer.apple.com/documentation/visionos/understanding-the-realitykit-modular-architecture)
- [Systems](https://developer.apple.com/documentation/realitykit/ecs-systems)
- [PhysicsBodyComponent](https://developer.apple.com/documentation/realitykit/physicsbodycomponent)
- [AnchorEntity](https://developer.apple.com/documentation/realitykit/anchorentity)
- [ARView](https://developer.apple.com/documentation/realitykit/arview)
- [ARKit scene reconstruction](https://developer.apple.com/documentation/arkit/arworldtrackingconfiguration/scenereconstruction)
