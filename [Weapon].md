# PPPPWeapon API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPWeapon` | `BeginPlay()` | 초기화. AreaSphere 충돌 설정 및 PickupWidget 숨김 | - | `void` | Server |
| `APPPPWeapon` | `Tick(float DeltaTime)` | 프레임별 업데이트 (비활성화 기본값) | `DeltaTime` | `void` | Local |
| `APPPPWeapon` | `GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const` | `WeaponState`, `bUseServerSideRewind` 복제 설정 | `OutLifetimeProps` | `void` | Server/Client |
| `APPPPWeapon` | `OnSphereOverlap(...)` | 플레이어가 무기 범위에 진입 시 호출. 장착 가능 여부 판단 후 OverlappingWeapon 설정 | `OverlappedComponent`, `OtherActor` 등 | `void` | Server |
| `APPPPWeapon` | `OnSphereEndOverlap(...)` | 플레이어가 무기 범위에서 벗어나면 OverlappingWeapon 해제 | 동일 | `void` | Server |
| `APPPPWeapon` | `SetHUDAmmo()` | HUD 탄약 수 갱신 | - | `void` | Local |
| `APPPPWeapon` | `SpendRound()` | 탄약 1발 소모 및 HUD 갱신. 서버는 `ClientUpdateAmmo()` 호출 | - | `void` | Server/Client |
| `APPPPWeapon` | `ClientUpdateAmmo(int32 ServerAmmo)` | 서버 탄약 수를 클라이언트와 동기화 | `ServerAmmo` | `void` | **Client (Reliable)** |
| `APPPPWeapon` | `AddAmmo(int32 AmmoToAdd)` | 탄약 추가 및 HUD 갱신. 클라이언트는 `ClientAddAmmo()` 호출 | `AmmoToAdd` | `void` | Server/Client |
| `APPPPWeapon` | `ClientAddAmmo(int32 AmmoToAdd)` | 클라이언트 탄약 추가. 샷건은 자동 `JumpToShotgunEnd()` 호출 | `AmmoToAdd` | `void` | **Client (Reliable)** |
| `APPPPWeapon` | `OnRep_Owner()` | 소유자 변경 시 HUD와 내부 참조 갱신 | - | `void` | Server/Client |
| `APPPPWeapon` | `SetWeaponState(EWeaponState State)` | 무기 상태 변경 및 해당 상태 처리 함수 호출 | `State` | `void` | Local |
| `APPPPWeapon` | `OnWeaponStateSet()` | 상태 변경 후 적절한 처리 함수 실행 | - | `void` | Local |
| `APPPPWeapon` | `OnEquipped()` | 무기 장착 처리. PickupWidget 숨김, Physics 비활성 | - | `void` | Local |
| `APPPPWeapon` | `OnDropped()` | 무기 버림 처리. Physics 활성화, HighPingDelegate 제거 | - | `void` | Local |
| `APPPPWeapon` | `OnEquippedSecondary()` | 보조 무기 장착 처리. Physics 비활성 및 CustomDepth 변경 | - | `void` | Local |
| `APPPPWeapon` | `OnPingTooHigh(bool bPingTooHigh)` | 핑이 높으면 SSR 비활성화 | `bPingTooHigh` | `void` | Local |
| `APPPPWeapon` | `OnRep_WeaponState()` | 복제된 무기 상태 변경 시 `OnWeaponStateSet()` 실행 | - | `void` | Client |
| `APPPPWeapon` | `ShowPickupWidget(bool bShowWidget)` | PickupWidget 표시/숨김 | `bShowWidget` | `void` | Local |
| `APPPPWeapon` | `Fire(const FVector& HitTarget)` | 발사 애니메이션 및 탄피 생성 후 탄약 소모 | `HitTarget` | `void` | Local |
| `APPPPWeapon` | `Dropped()` | 무기를 드롭하여 월드에 떨어뜨림. 소유자 초기화 | - | `void` | Server |
| `APPPPWeapon` | `IsEmpty()` | 탄약이 비었는지 여부 확인 | - | `bool` | Local |
| `APPPPWeapon` | `IsFull()` | 탄약이 가득 찼는지 여부 확인 | - | `bool` | Local |
| `APPPPWeapon` | `TraceEndWithScatter(const FVector& HitTarget)` | 산탄 효과가 적용된 최종 트레이스 지점 계산 | `HitTarget` | `FVector` | Local |

---

# PPPPProjectileWeapon API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPProjectileWeapon` | `Fire(const FVector& HitTarget)` | 투사체 발사. SSR(Server-Side Rewind) 여부와 클라이언트/서버 권한에 따라 다른 Projectile 클래스를 스폰 | `HitTarget` – 명중 목표 지점 | `void` | Server/Client |

---


# PPPPHitScanWeapon API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPHitScanWeapon` | `Fire(const FVector& HitTarget)` | 히트스캔 무기 발사. 서버 권한 및 SSR 여부에 따라 데미지 적용 또는 SSR 요청 | `HitTarget` – 명중 목표 지점 | `void` | Server/Client |
| `APPPPHitScanWeapon` | `WeaponTraceHit(const FVector& TraceStart, const FVector& HitTarget, FHitResult& OutHit)` | 라인트레이스로 명중 지점을 계산하고 이펙트/사운드 재생 | `TraceStart`, `HitTarget`, `OutHit` – 트레이스 시작, 목표, 결과 | `void` | Local |

---

# PPPPProjectile API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPProjectile` | `BeginPlay()` | 초기화. 트레이서 이펙트 스폰 및 서버에서 충돌 이벤트 바인딩 | - | `void` | Server/Client |
| `APPPPProjectile` | `Tick(float DeltaTime)` | 매 프레임 투사체 상태 업데이트 | `DeltaTime` | `void` | Local |
| `APPPPProjectile` | `OnHit(UPrimitiveComponent* HitComp, AActor* OtherActor, UPrimitiveComponent* OtherComp, FVector NormalImpulse, const FHitResult& Hit)` | 충돌 시 호출. 기본적으로 투사체를 파괴 | `HitComp`, `OtherActor`, `OtherComp`, `NormalImpulse`, `Hit` | `void` | Server |
| `APPPPProjectile` | `SpawnTrailSystem()` | 비행 중 트레일 나이아가라 이펙트 생성 | - | `void` | Local |
| `APPPPProjectile` | `ExplodeDamage()` | 충돌 지점 기준으로 반경 데미지 적용(서버 전용) | - | `void` | Server |
| `APPPPProjectile` | `StartDestroyTimer()` | 일정 시간 후 투사체 자동 파괴 타이머 시작 | - | `void` | Local |
| `APPPPProjectile` | `DestroyTimerFinished()` | 타이머 완료 후 투사체 제거 | - | `void` | Local |
| `APPPPProjectile` | `Destroyed()` | 파괴 시 이펙트 및 사운드 재생 | - | `void` | Local |

---

# PPPPWeaponTypes API 명세서

## 1. EWeaponType (Enum)

| Name | DisplayName | Description |
|------|-------------|-------------|
| `EWT_AssaultRifle` | Assault Rifle | 돌격소총 |
| `EWT_RocketLauncher` | Rocket Launcher | 로켓런처 |
| `EWT_Pistol` | Pistol | 권총 |
| `EWT_SubmachineGun` | Submachine Gun | 기관단총 |
| `EWT_Shotgun` | Shotgun | 샷건 |
| `EWT_SniperRifle` | Sniper Rifle | 저격소총 |
| `EWT_GrenadeLauncher` | Grenade Launcher | 유탄발사기 |
| `EWT_Flag` | Flag | 깃발 (Capture the Flag 모드용) |
| `EWT_MAX` | DefaultMAX | 기본값(사용하지 않음) |

---

## 2. 상수

| Name | Value | Description |
|------|-------|-------------|
| `TRACE_LENGTH` | `80000.f` | 무기 라인트레이스 최대 길이 |
| `CUSTOM_DEPTH_PURPLE` | `250` | 보라색 CustomDepth 스텐실 값 |
| `CUSTOM_DEPTH_BLUE` | `251` | 파란색 CustomDepth 스텐실 값 |
| `CUSTOM_DEPTH_TAN` | `252` | 갈색 CustomDepth 스텐실 값 |

