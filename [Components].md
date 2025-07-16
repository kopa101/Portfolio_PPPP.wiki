# BuffComponent API 명세서

| Class | Function | Description | Input | Output | Network | Notes |
|-------|----------|-------------|-------|--------|---------|-------|
| `UBuffComponent` | `Heal(float HealAmount, float HealingTime)` | 일정 시간 동안 체력을 회복 | `float HealAmount` – 총 회복량<br>`float HealingTime` – 회복 소요 시간 | `void` | Local | `TickComponent()` → `HealRampUp()`를 통해 프레임마다 회복 처리. `Character->UpdateHUDHealth()` 호출로 UI 자동 갱신. |
| `UBuffComponent` | `ReplenishShield(float ShieldAmount, float ReplenishTime)` | 일정 시간 동안 쉴드를 회복 | `float ShieldAmount` – 총 회복량<br>`float ReplenishTime` – 회복 소요 시간 | `void` | Local | `TickComponent()` → `ShieldRampUp()`로 처리. `Character->UpdateHUDShield()` 호출 포함. 캐릭터가 사망 상태(`IsElimmed()`)면 중단됨. |
| `UBuffComponent` | `BuffSpeed(float BuffBaseSpeed, float BuffCrouchSpeed, float BuffTime)` | 일정 시간 동안 이동 속도 및 앉기 속도를 버프 | `float BuffBaseSpeed` – 버프 기본 속도<br>`float BuffCrouchSpeed` – 버프 앉기 속도<br>`float BuffTime` – 지속 시간 | `void` | **NetMulticast (Reliable)** | 서버에서 타이머(`SpeedBuffTimer`)를 설정해 BuffTime 후 `ResetSpeeds()` 호출. `MulticastSpeedBuff()`로 모든 클라이언트에 속도 변경 즉시 반영. |
| `UBuffComponent` | `BuffJump(float BuffJumpVelocity, float BuffTime)` | 일정 시간 동안 점프 속도를 버프 | `float BuffJumpVelocity` – 버프 점프 속도<br>`float BuffTime` – 지속 시간 | `void` | **NetMulticast (Reliable)** | 서버에서 타이머(`JumpBuffTimer`)를 설정해 BuffTime 후 `ResetJump()` 호출. `MulticastJumpBuff()`로 즉시 클라이언트 동기화. |
| `UBuffComponent` | `SetInitialSpeeds(float BaseSpeed, float CrouchSpeed)` | 캐릭터 초기 이동 속도 값 설정 | `float BaseSpeed`, `float CrouchSpeed` | `void` | Local | 초기화용. Buff 종료 후 `ResetSpeeds()`에서 참조됨. |
| `UBuffComponent` | `SetInitialJumpVelocity(float Velocity)` | 캐릭터 초기 점프 속도 설정 | `float Velocity` | `void` | Local | 초기화용. Buff 종료 후 `ResetJump()`에서 참조됨. |
| `UBuffComponent` | `TickComponent(float DeltaTime, ELevelTick TickType, FActorComponentTickFunction* ThisTickFunction)` | 매 프레임 버프 상태를 업데이트 | `DeltaTime`, `TickType`, `ThisTickFunction` | `void` | Local | `HealRampUp()`와 `ShieldRampUp()`를 자동 실행. 사망 상태 시 즉시 중단. |


# CombatComponent API 명세서

| Class | Function | Description | Input | Output | Network | Notes |
|-------|----------|-------------|-------|--------|---------|-------|
| `UCombatComponent` | `EquipWeapon(AWeapon* WeaponToEquip)` | 무기를 장착. 기존 무기는 기본 슬롯(Primary/Secondary)에 따라 교체됨 | `AWeapon* WeaponToEquip` – 장착할 무기 | `void` | Local | `ECombatState::ECS_Unoccupied` 상태에서만 호출 가능. 깃발(`EWT_Flag`) 장착 시 자동 `Crouch()` 처리 |
| `UCombatComponent` | `SwapWeapons()` | 주무기와 보조무기를 교체 | - | `void` | Local | 서버 권한(`HasAuthority()`) 필요. 교체 중(`ECS_SwappingWeapons`)으로 CombatState 변경 후 `FinishSwap()`에서 복귀 |
| `UCombatComponent` | `Reload()` | 장착 중인 무기의 탄약 재장전 | - | `void` | **Server (Reliable)** | `CarriedAmmo`가 0 이상이어야 하고, `ECS_Unoccupied` 상태여야 호출 가능. Shotgun은 부분 장전 지원(`UpdateShotgunAmmoValues()`) |
| `UCombatComponent` | `FinishReloading()` | 재장전 완료 후 상태 초기화 | - | `void` | Local | `ServerReload()` 호출 후 서버에서 탄약 수치 동기화(`UpdateAmmoValues()`) |
| `UCombatComponent` | `FireButtonPressed(bool bPressed)` | 발사 입력 처리 | `bool bPressed` – 발사 버튼 상태 | `void` | Local | 내부적으로 `Fire()`를 호출. 연사 무기는 `FireTimer`로 자동 반복 |
| `UCombatComponent` | `ServerFire(const FVector_NetQuantize& TraceHitTarget, float FireDelay)` | 일반 무기 발사를 서버에 요청 | `TraceHitTarget` – 명중 지점<br>`FireDelay` – 발사 간격 검증용 | `void` | **Server (Reliable, WithValidation)** | 서버에서 `MulticastFire()` 호출. `FireDelay` 값 검증(`IsNearlyEqual`) |
| `UCombatComponent` | `MulticastFire(const FVector_NetQuantize& TraceHitTarget)` | 모든 클라이언트에 발사 연출 동기화 | `TraceHitTarget` | `void` | **NetMulticast (Reliable)** | 로컬 컨트롤러 + 서버 권한이 아닌 경우 `LocalFire()` 실행하지 않음 |
| `UCombatComponent` | `ServerShotgunFire(const TArray<FVector_NetQuantize>& TraceHitTargets, float FireDelay)` | 샷건 발사를 서버에 요청 | `TraceHitTargets` – 여러 산탄 명중 지점<br>`FireDelay` | `void` | **Server (Reliable, WithValidation)** | 서버에서 `MulticastShotgunFire()` 호출 |
| `UCombatComponent` | `MulticastShotgunFire(const TArray<FVector_NetQuantize>& TraceHitTargets)` | 모든 클라이언트에 샷건 연출 동기화 | `TraceHitTargets` | `void` | **NetMulticast (Reliable)** | 로컬 컨트롤러 + 서버 권한이 아닌 경우 `ShotgunLocalFire()` 실행하지 않음 |
| `UCombatComponent` | `LaunchGrenade()` | 수류탄 투척 시작. 서버에 RPC 요청 | - | `void` | **Server (Reliable)** | `ThrowGrenade()` 호출 후 `ServerLaunchGrenade()`에서 수류탄 스폰 처리 |
| `UCombatComponent` | `PickupAmmo(EWeaponType WeaponType, int32 AmmoAmount)` | 바닥에서 탄약을 획득 | `WeaponType` – 무기 타입<br>`AmmoAmount` – 획득량 | `void` | Local | 탄약이 0인 장착 무기라면 자동 `Reload()` 호출 |
| `UCombatComponent` | `SetAiming(bool bIsAiming)` | 조준 상태 전환 | `bIsAiming` – true 시 조준 시작 | `void` | **Server (Reliable)** | 서버에서 `ServerSetAiming()` 동기화. 스나이퍼라이플(`EWT_SniperRifle`)은 스코프 위젯 활성화 |
| `UCombatComponent` | `ThrowGrenade()` | 수류탄 투척 준비. 애니메이션 실행 및 HUD 동기화 | - | `void` | **Server (Reliable)** | `Grenades`가 0 이상, `ECS_Unoccupied` 상태여야 호출 가능. `ServerThrowGrenade()`와 동기화 |
| `UCombatComponent` | `TickComponent(float DeltaTime, ELevelTick TickType, FActorComponentTickFunction* ThisTickFunction)` | 매 프레임 HUD 및 크로스헤어 업데이트 | `DeltaTime`, `TickType`, `ThisTickFunction` | `void` | Local | `TraceUnderCrosshairs()` → `HUDPackage` 값 변경 후 `BlasterHUD` 업데이트 |

# LagCompensationComponent API 명세서

| Class | Function | Description | Input | Output | Network | Notes |
|-------|----------|-------------|-------|--------|---------|-------|
| `ULagCompensationComponent` | `ServerScoreRequest(ABlasterCharacter* HitCharacter, const FVector_NetQuantize& TraceStart, const FVector_NetQuantize& HitLocation, float HitTime)` | 히트스캔 SSR 기반 서버 점수 요청. 서버에서 타격 판정 및 데미지 적용 | `HitCharacter` – 대상 캐릭터<br>`TraceStart` – 트레이스 시작 위치<br>`HitLocation` – 명중 지점<br>`HitTime` – 발사 당시 서버 시간 | `void` | **Server (Reliable)** | `ServerSideRewind()` 호출 후 `ConfirmHit()`으로 판정. 헤드샷 여부에 따라 `ApplyDamage()`의 데미지가 달라짐 |
| `ULagCompensationComponent` | `ProjectileServerScoreRequest(ABlasterCharacter* HitCharacter, const FVector_NetQuantize& TraceStart, const FVector_NetQuantize100& InitialVelocity, float HitTime)` | 투사체 SSR 기반 서버 점수 요청 | `HitCharacter`, `TraceStart`, `InitialVelocity` – 초기 속도<br>`HitTime` | `void` | **Server (Reliable)** | `ProjectileServerSideRewind()` → `ProjectileConfirmHit()` 실행. `PredictProjectilePath()`로 궤적 추적 |
| `ULagCompensationComponent` | `ShotgunServerScoreRequest(const TArray<ABlasterCharacter*>& HitCharacters, const FVector_NetQuantize& TraceStart, const TArray<FVector_NetQuantize>& HitLocations, float HitTime)` | 샷건 SSR 기반 서버 점수 요청. 헤드샷/바디샷 개별 판정 | `HitCharacters` – 대상 배열<br>`TraceStart`, `HitLocations` – 산탄 명중 지점 배열<br>`HitTime` | `void` | **Server (Reliable)** | `ShotgunServerSideRewind()` → `ShotgunConfirmHit()` 실행 후 HeadShots/BodyShots 별로 `ApplyDamage()` 분리 |
| `ULagCompensationComponent` | `ServerSideRewind(ABlasterCharacter* HitCharacter, const FVector_NetQuantize& TraceStart, const FVector_NetQuantize& HitLocation, float HitTime)` | SSR 판정용 프레임 데이터 재현. 히트스캔 전용 | `HitCharacter`, `TraceStart`, `HitLocation`, `HitTime` | `FServerSideRewindResult` (bHitConfirmed, bHeadShot) | Local | 내부적으로 `GetFrameToCheck()`로 과거 프레임 획득 → `ConfirmHit()` 호출 |
| `ULagCompensationComponent` | `ProjectileServerSideRewind(ABlasterCharacter* HitCharacter, const FVector_NetQuantize& TraceStart, const FVector_NetQuantize100& InitialVelocity, float HitTime)` | SSR 판정용 프레임 데이터 재현. 투사체 전용 | 동일 | `FServerSideRewindResult` | Local | `ProjectileConfirmHit()`에서 `PredictProjectilePath()` 활용 |
| `ULagCompensationComponent` | `ShotgunServerSideRewind(const TArray<ABlasterCharacter*>& HitCharacters, const FVector_NetQuantize& TraceStart, const TArray<FVector_NetQuantize>& HitLocations, float HitTime)` | SSR 판정용 프레임 데이터 재현. 샷건 전용 | 동일 | `FShotgunServerSideRewindResult` (HeadShots, BodyShots) | Local | `ShotgunConfirmHit()`에서 Head/Body 분리 판정 |
| `ULagCompensationComponent` | `TickComponent(float DeltaTime, ELevelTick TickType, FActorComponentTickFunction* ThisTickFunction)` | SSR용 프레임 히스토리 저장 | `DeltaTime`, `TickType`, `ThisTickFunction` | `void` | Local | `SaveFramePackage()`를 주기적으로 호출. `MaxRecordTime` 초 동안 히스토리 유지 |
| `ULagCompensationComponent` | `ShowFramePackage(const FFramePackage& Package, const FColor& Color)` | 특정 프레임의 히트박스를 디버그 표시 | `Package`, `Color` | `void` | Local | `DrawDebugBox()`로 히트박스 시각화. 디버깅 전용 |

---

## ✅ **주요 Notes 정리**

### **1. SSR 핵심 동작 흐름**  
- Client → Server RPC (`ServerScoreRequest` 등) → 과거 프레임 조회 (`GetFrameToCheck`) → `ConfirmHit` 계열 함수로 판정 → `ApplyDamage`

### **2. 판정 정확도를 위한 처리**
- `InterpBetweenFrames()`로 **Older/Younger 프레임 사이 보간**  
- HeadBox는 항상 **우선 판정 후** BodyShot 판정  
- `PredictProjectilePath()`로 투사체 궤적 예측

### **3. 예외 처리**
- `HitCharacter == nullptr`이거나, `FrameHistory`가 부족하면 SSR 수행하지 않고 실패 반환  
- 오래된 히스토리(`OldestHistoryTime > HitTime`)는 **Too Laggy → SSR 불가**

### **4. 협업 시 주의사항**
- **MaxRecordTime**(4초 기본) 변경 시 서버-클라이언트 모두 동기화 필요  
- SSR 로직은 **서버 전용**으로 설계. 클라이언트에서 호출하면 안 됨.


