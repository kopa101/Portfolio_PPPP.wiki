# PPPPPickup API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPPickup` | `BeginPlay()` | 게임 시작 시 구체 오버랩 타이머 설정. 일정 시간 후 오버랩 이벤트 바인딩 | - | `void` | Server |
| `APPPPPickup` | `OnSphereOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult)` | 플레이어가 픽업 범위에 들어오면 호출. (구현은 자식 클래스에서 Override) | `OverlappedComponent`, `OtherActor`, `OtherComp`, `OtherBodyIndex`, `bFromSweep`, `SweepResult` | `void` | Server |
| `APPPPPickup` | `BindOverlapTimerFinished()` | 일정 시간 후 오버랩 이벤트를 활성화 | - | `void` | Server |
| `APPPPPickup` | `Tick(float DeltaTime)` | 매 프레임 픽업 메시 회전 | `DeltaTime` | `void` | Local |
| `APPPPPickup` | `Destroyed()` | 픽업 파괴 시 사운드 및 이펙트 재생 | - | `void` | Local |

---

# PPPPPickupSpawnPoint API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPPickupSpawnPoint` | `BeginPlay()` | 게임 시작 시 스폰 타이머를 시작 | - | `void` | Server |
| `APPPPPickupSpawnPoint` | `SpawnPickup()` | 랜덤한 픽업 클래스를 선택하여 스폰. 파괴 시 재스폰 타이머 등록 | - | `void` | Server |
| `APPPPPickupSpawnPoint` | `SpawnPickupTimerFinished()` | 타이머가 끝난 후 새 픽업 스폰 | - | `void` | Server |
| `APPPPPickupSpawnPoint` | `StartSpawnPickupTimer(AActor* DestroyedActor)` | 지정된 시간 후 픽업 스폰 타이머 시작 | `DestroyedActor` – 파괴된 픽업 액터(없을 수도 있음) | `void` | Server |
| `APPPPPickupSpawnPoint` | `Tick(float DeltaTime)` | 프레임별 업데이트 (기본 비활성화 상태) | `DeltaTime` | `void` | Local |

