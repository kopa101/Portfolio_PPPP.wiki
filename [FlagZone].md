# PPPPFlagZone API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPFlagZone` | `BeginPlay()` | 게임 시작 시 구체 콜리전 바인딩 설정 | - | `void` | Server |
| `APPPPFlagZone` | `OnSphereOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult)` | 구체 콜리전이 깃발과 겹쳤을 때 깃발을 점령 처리 | `OtherActor` – 겹친 액터(깃발)<br>`SweepResult` 등 | `void` | Server |
| `APPPPFlagZone` | `AFlagZone()` | 콜리전 컴포넌트 초기화. 루트로 설정 | - | 생성자 | Server |

