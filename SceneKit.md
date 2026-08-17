# SceneKit — 노드 트리로 만드는 닫힌 세계

## 핵심 모델: 씬 그래프

SceneKit의 씬은 `SCNScene`이고, 그 내부는 `rootNode`에서 시작하는 `SCNNode` 트리입니다. `SCNNode`는 기본적으로 **좌표 변환(position, orientation, scale)을 가진 구조물**입니다. 노드만으로는 보이는 것이 없고, geometry·빛·카메라·물리처럼 필요한 내용을 노드에 붙여 씬을 만듭니다.

```text
SCNScene
└── rootNode
    └── Room
        ├── Floor
        ├── Wall_0 … Wall_3
        ├── FakeSofa
        └── Piggy
            ├── geometry / 자식 모델 노드
            ├── physicsBody
            └── action 실행 대상
```

이 계층은 단순한 폴더가 아닙니다. 부모의 이동·회전·크기가 자식에게 전달됩니다. 예를 들어 `Room`을 회전하면 벽·바닥·돼지도 함께 회전하고, `Piggy` 모델을 감싼 빈 컨테이너 노드를 움직이면 모델의 내부 구조를 몰라도 캐릭터 전체를 다룰 수 있습니다.

## 좌표를 읽는 법

### 로컬 변환과 월드 변환

`node.position`은 보통 **부모 기준**입니다. `Piggy.position = (0, 0.1, 0)`이라고 썼을 때 그 값은 씬 전체의 절대 위치가 아니라 Piggy의 부모 노드 안에서의 위치입니다. 깊은 트리에서는 부모의 회전·스케일까지 반영된 월드 좌표가 달라집니다.

| 작업 | 질문 | SceneKit 도구 |
| --- | --- | --- |
| 자식 배치 | “방 중심에서 돼지를 어디에 둘까?” | 부모 기준 `position` |
| 다른 계층과 비교 | “손가락이 가리킨 지점이 돼지 근처인가?” | `convertPosition(_:to:)`, `convertPosition(_:from:)` |
| 부모째 이동 | “방 전체를 옮기면 모든 가구도 옮겨야 하나?” | 공통 부모 노드를 이동 |
| 좌표 원점 선언 | “이 이야기의 방 중심을 어디로 둘까?” | 개발자가 `(0, 0, 0)`을 정함 |

Chapter 1에서 원점과 방의 폭·깊이를 코드로 선언하는 이유는 바로 이것입니다. 숫자는 실제 방을 측정한 결과가 아니라 개발자가 만든 세계의 규칙입니다.

## 노드에 붙는 것들

| 붙이는 것 | 역할 | 학습 포인트 |
| --- | --- | --- |
| `SCNGeometry` | 메시·형상 | geometry는 모양이고, 위치는 노드가 정합니다. 같은 geometry를 여러 노드가 공유할 수 있습니다. |
| `SCNMaterial` | 색, 텍스처, 조명 반응 | 형상과 표면 표현을 분리합니다. |
| `SCNCamera` | 렌더링 시점 | 카메라도 노드에 붙으므로, 카메라의 부모 관계가 시점을 바꿉니다. |
| `SCNLight` | 빛과 그림자 | 빛도 씬 안에 선언한 노드입니다. |
| `SCNPhysicsBody` | 질량, 중력, 충돌 등 물리 상태 | 물리 body는 노드에 연결돼야 물리 세계에 참여합니다. |
| `SCNAction` | 시간에 따른 이동·회전·페이드 등의 행동 | 액션은 만들고 `runAction`으로 특정 노드에서 실행합니다. |
| `SCNParticleSystem` | 불·비·반짝임 같은 효과 | 효과도 어느 노드의 공간에서 발생할지 정해야 합니다. |

“SceneKit은 하나의 `SCNNode`에 모든 것이 붙는다”는 표현은 학습을 위한 요약입니다. 실제로 geometry, physics body, action은 서로 다른 타입입니다. 중요한 점은 **이 타입들을 묶어 읽고 조작하는 중심이 노드와 그 트리**라는 사실입니다.

## 가장 작은 닫힌 방

다음 코드는 씬에 존재하는 것을 직접 선언하는 최소 예시입니다.

```swift
let scene = SCNScene()

let room = SCNNode()
room.name = "Room"
scene.rootNode.addChildNode(room)

let pig = SCNNode(geometry: SCNSphere(radius: 0.1))
pig.name = "Piggy"
pig.position = SCNVector3(0, 0.1, 0)
room.addChildNode(pig)
```

여기에는 실제 방의 테이블·소파·벽 높이에 관한 정보가 없습니다. 화면에 비칠 수는 있어도, 그 실물은 이 `SCNScene`의 노드가 아닙니다. SceneKit이 자동으로 카메라 영상을 가구별 `SCNNode`로 바꾸지 않기 때문에, `pig`가 실제 소파 뒤로 가려져야 한다는 규칙도 이 코드만으로는 생기지 않습니다.

## 모양, 물리, 행동을 한 번에 읽기

```swift
let pig = SCNNode(geometry: SCNSphere(radius: 0.1))
pig.physicsBody = SCNPhysicsBody(type: .dynamic, shape: nil)

let sofaSpot = SCNVector3(1.5, 0.1, -2.0)
pig.runAction(.move(to: sofaSpot, duration: 0.5))
```

이 세 줄은 각각 다른 질문에 답합니다.

1. **어떻게 보이는가?** `SCNSphere`와 material이 답합니다.
2. **물리 법칙에 참여하는가?** `SCNPhysicsBody`가 답합니다.
3. **언제 어디로 이동하는가?** `SCNAction`이 답합니다.

`move(to:)`는 목표 위치를 숫자로 받습니다. `sofaSpot`이 실제 소파를 뜻하려면, 앱이 그 위치를 알 방법을 별도로 제공해야 합니다. Chapter 1의 가짜 소파는 의도적으로 이 숫자와 연결된 노드일 뿐입니다.

### 액션과 물리를 섞을 때의 주의점

`SCNAction`은 노드 속성을 시간에 따라 바꾸는 간단하고 재사용 가능한 애니메이션 도구입니다. `SCNPhysicsBody`는 중력·힘·충돌을 계산합니다. 한 노드에 둘 다 사용할 수 있지만 “힘으로 움직일 것인가, 액션으로 위치를 직접 정할 것인가”는 설계 선택입니다. 물리 시뮬레이션 중인 동적 body의 위치를 액션으로 계속 덮어쓰면 기대한 충돌 결과와 다를 수 있습니다. 물리 반응이 핵심이면 force·impulse를, 연출된 이동이 핵심이면 action을 먼저 고려합니다.

## 에셋을 노드로 가져오는 과정

프로젝트 설계는 `Piggy.usdc`, `Ground_Color.usdc`, `Wood_Color.usdc`를 재사용하고, 없을 때는 단순한 박스로 대체하는 로더 패턴을 사용합니다. 이 패턴은 두 가지를 가르칩니다.

1. **포맷과 좌표계**: USD 계열(`.usdz`, `.usdc`, `.usda`)은 자산의 축 정보를 가질 수 있습니다. OBJ처럼 정보가 부족한 파일은 Y-up 변환이나 법선 생성이 필요할 수 있습니다.
2. **실패를 숨기지 않는 폴백**: 모델이 없다고 앱 전체가 중단되지는 않게 할 수 있습니다. 다만 교육용 앱에서는 실제 모델이 조용히 핑크 박스로 바뀌면 학습 결과를 왜곡할 수 있으므로, 폴백 여부를 테스트·로그·시각 표현으로 확인해야 합니다.

로드한 `SCNScene`의 여러 자식 노드를 하나의 빈 컨테이너 `SCNNode` 아래에 clone해 담으면, 이후 배치·회전·정규화를 컨테이너 하나에서 다룰 수 있습니다. 컨테이너 노드는 보이지 않는 앵커라는 점에서, “빈 노드도 씬 설계에서 중요한가?”라는 질문의 좋은 답입니다.

## SwiftUI 안에서 SceneKit을 사용하는 구조

현재 Chapter 1 설계는 `SCNView`를 SwiftUI의 `UIViewRepresentable`로 감싸는 방식을 채택합니다.

```swift
struct ClosedWorldSceneView: UIViewRepresentable {
    func makeUIView(context: Context) -> SCNView {
        let view = SCNView()
        view.scene = makeClosedWorldScene()
        return view
    }

    func updateUIView(_ view: SCNView, context: Context) {}
}
```

| 경계 | 책임 |
| --- | --- |
| SwiftUI 화면 | 텍스트, 버튼, 앱 상태 표현 |
| `UIViewRepresentable` | UIKit의 `SCNView`를 SwiftUI 수명 주기에 연결 |
| `Coordinator` | 탭 같은 UIKit 제스처 콜백과 SceneKit 상호작용을 중개 |
| 순수 빌더 | 방·돼지·가짜 소파·액션을 만들고 테스트 가능하게 유지 |

탭 위치에서 무엇을 눌렀는지 알아내려면 `SCNView.hitTest`로 화면의 2D 점을 씬 안으로 쏴 결과 노드를 찾습니다. 반대로 3D 좌표를 화면 오버레이에 표시하려면 월드·뷰 좌표 변환을 명시적으로 처리해야 합니다. 이 경계를 분리하면 Chapter 1의 씬 그래프 학습이 뷰 이벤트 코드에 묻히지 않습니다.

## Chapter 1 실습 체크포인트

1. **방**: 바닥, 네 벽, 원점이 코드 또는 번들 에셋으로 선언됐는가?
2. **돼지**: 모델 또는 명시적인 폴백 노드가 하드코딩한 시작 좌표에 있는가?
3. **가짜 소파**: 실제 사물이 아닌, 씬 안의 별도 노드·좌표라는 점이 보이는가?
4. **숨기 액션**: 탭 후 돼지가 가짜 소파 좌표로 이동하는가?
5. **트리 읽기**: `Room → Piggy` 같은 부모·자식 관계와 각 노드의 역할을 설명할 수 있는가?
6. **검증**: RoomBuilder, PigPlacement, FakeSofa, HideAction처럼 뷰와 분리된 로직을 렌더링 없이 단위 테스트할 수 있는가?

## Chapter 1의 코드 단위를 학습 목표로 읽기

| 코드 단위 | 만드는 것 | 배워야 할 구조적 사실 | 테스트로 확인할 수 있는 것 |
| --- | --- | --- | --- |
| `AssetLoader` | USD 계열 자산 또는 폴백 노드 | 에셋 로드는 외부 파일·축·번들 상태에 의존합니다. | 실제 자산 로드 성공, 누락 시 명시적 폴백 |
| `RoomBuilder` | `Room → Floor + Wall_0…3` | 벽·바닥·원점은 선언한 값입니다. | 노드 이름, 벽 개수·geometry, 원점 |
| `PigPlacement` | 표준 높이의 Piggy 노드 | 모델의 내부 크기와 바닥 위치는 배치 전에 정규화할 수 있습니다. | 이름, 시작 위치, geometry 존재 |
| `FakeSofa` | 가짜 소파 노드 | 숨는 대상은 실제 사물이 아니라 방 안 숫자 좌표입니다. | 방 경계 안의 하드코딩 좌표 |
| `NodeInspector` | 노드의 geometry·physics·action 설명 | 한 노드에 붙은 여러 관심사를 관찰할 수 있습니다. | 동일 노드에서 세 측면이 발견되는지 |
| `HideAction` | 가짜 소파까지의 이동 action | action은 환경을 인식하지 않고 정의된 목표만 따릅니다. | 렌더링 시간 진행 후 목표 좌표 도달 |

### NodeInspector가 중요한 이유

`NodeInspector`는 성능 도구가 아니라 학습용 관찰 장치입니다. 예를 들어 geometry, dynamic physics body, `demo.move` action을 하나의 `SCNNode`에 의도적으로 붙이고, 검사 결과가 세 가지 모두를 보고하는지 테스트합니다. “SceneKit은 노드 중심으로 읽힌다”는 문장을 말로만 받아들이지 않고, 실행 가능한 관찰로 바꾸는 방식입니다.

`SCNAction`의 완료 handler를 단위 테스트할 때는 한 가지 함정도 배웁니다. action은 시간에 따라 렌더러가 갱신할 때 진행되므로, 노드만 만들고 기다린다고 항상 완료 callback이 실행되는 것은 아닙니다. 테스트에서는 node를 scene/`SCNRenderer`에 연결하고 `renderer.render(atTime:)`로 render loop를 구동해야 할 수 있습니다. 이 차이는 순수한 노드 구성 테스트와 프레임 기반 애니메이션 테스트를 분리해야 하는 이유입니다.

## 자주 생기는 오해와 디버깅 질문

| 증상 또는 생각 | 먼저 확인할 것 |
| --- | --- |
| “노드가 있으니 화면에 보여야 한다.” | geometry 또는 자식 geometry, material, camera, 조명이 있는지 확인합니다. |
| “좌표가 맞는데 물체가 엉뚱한 곳에 있다.” | 부모의 transform, 에셋의 up-axis, 모델 컨테이너의 회전·스케일을 확인합니다. |
| “물리 body를 붙였는데 반응하지 않는다.” | body type, collision shape, physics world, 액션이 위치를 직접 덮어쓰는지 확인합니다. |
| “탭한 물체가 다른 노드로 나온다.” | hit-test 결과가 모델의 자식인지, 이름을 부모까지 거슬러 올라가 확인해야 하는지 봅니다. |
| “실제 소파를 향해 이동시켰는데 안 맞는다.” | 숫자 좌표가 어디서 왔는지 묻습니다. SceneKit만으로는 카메라 속 실제 소파의 위치를 알 수 없습니다. |

## 다음 읽기

SceneKit의 트리를 이해했다면 [RealityKit](RealityKit)에서 Entity 계층은 유지하되, 기능과 반복 행동을 Component·System으로 나누는 이유를 살펴봅니다.

## 참고

- [SCNNode](https://developer.apple.com/documentation/scenekit/scnnode)
- [SCNGeometry](https://developer.apple.com/documentation/scenekit/scngeometry)
- [SCNAction](https://developer.apple.com/documentation/scenekit/scnaction)
- [SCNPhysicsBody](https://developer.apple.com/documentation/scenekit/scnphysicsbody)
