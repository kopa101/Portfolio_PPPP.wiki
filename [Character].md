# PPPPCharacter API 명세서

| Class | Function | Description | Input | Output | Network | Notes |
|-------|----------|-------------|-------|--------|---------|-------|
| `APPPPCharacter` | `ServerLeaveGame()` | 서버에 현재 플레이어의 게임 종료를 알림 | - | `void` | **Server (Reliable)** | 서버에서 `PPPPGameMode->PlayerLeftGame()` 호출. 게임 종료 시 점수/세션 정리. |
| `APPPPCharacter` | `Elim(bool bPlayerLeftGame)` | 플레이어 사망 처리 및 장비 제거 | `bPlayerLeftGame` – 자발적 종료 여부 | `void` | Local | `DropOrDestroyWeapons()` 실행 후 `MulticastElim()` 호출. |
| `APPPPCharacter` | `MulticastElim(bool bPlayerLeftGame)` | 모든 클라이언트에 사망 연출 동기화 | 동일 | `void` | **NetMulticast (Reliable)** | Dissolve 머티리얼 적용, ElimBotEffect & Sound 스폰. 사망 시 `bDisableGameplay = true`. |
| `APPPPCharacter` | `SetOverlappingWeapon(AWeapon* Weapon)` | 근처의 장착 가능 무기를 UI로 표시 | `Weapon` – 오버랩된 무기 | `void` | Local | `ShowPickupWidget(true/false)` 호출. 로컬 컨트롤러 전용 처리. |
| `APPPPCharacter` | `ServerEquipButtonPressed()` | 서버에 무기 장착/교체 요청 | - | `void` | **Server (Reliable)** | `Combat->EquipWeapon()` 또는 `SwapWeapons()` 실행. |
| `APPPPCharacter` | `ReloadButtonPressed()` | 재장전 입력 처리 | - | `void` | Local | `Combat->Reload()` 호출. `bHoldingTheFlag` 상태에서는 호출 불가. |
| `APPPPCharacter` | `FireButtonPressed()` / `FireButtonReleased()` | 발사 입력 시작/종료 처리 | - | `void` | Local | `Combat->FireButtonPressed(true/false)` 호출. |
| `APPPPCharacter` | `GrenadeButtonPressed()` | 수류탄 투척 입력 처리 | - | `void` | Local | `Combat->ThrowGrenade()` 호출. 깃발 소지 중 호출 불가. |
| `APPPPCharacter` | `ReceiveDamage(AActor* DamagedActor, float Damage, const UDamageType* DamageType, AController* InstigatorController, AActor* DamageCauser)` | 데미지 처리 및 체력/쉴드 갱신 | 여러 입력 파라미터 | `void` | Local | `PPPPGameMode->CalculateDamage()`로 데미지 계산 → 체력/쉴드 분리 소모 → `UpdateHUDHealth()` 및 `PlayHitReactMontage()` 호출. 체력 0 도달 시 `PlayerEliminated()`. |
| `APPPPCharacter` | `UpdateHUDHealth()` / `UpdateHUDShield()` / `UpdateHUDAmmo()` | HUD 상태 업데이트 | - | `void` | Local | `PPPPPlayerController`에 HUD 갱신 요청. |
| `APPPPCharacter` | `OnRep_Health(float LastHealth)` / `OnRep_Shield(float LastShield)` | 체력/쉴드 변경 시 클라이언트 동기화 | `LastHealth` / `LastShield` – 변경 전 수치 | `void` | Client | 값 감소 시 `PlayHitReactMontage()` 호출. |
| `APPPPCharacter` | `SpawDefaultWeapon()` | 기본 무기를 스폰 및 장착 | - | `void` | Server | `DefaultWeaponClass` 기반 스폰 후 `Combat->EquipWeapon()` 자동 호출. |
| `APPPPCharacter` | `SetTeamColor(ETeam Team)` | 팀 컬러 머티리얼 및 Dissolve 설정 | `Team` | `void` | Local | `ETeam` 값에 따라 스킨 변경. 팀 이동 시 주의. |
| `APPPPCharacter` | `MulticastGainedTheLead()` / `MulticastLostTheLead()` | 선두 플레이어 크라운 이펙트 활성/비활성 | - | `void` | **NetMulticast (Reliable)** | `NiagaraComponent` 기반 크라운 이펙트 생성 및 제거. |
| `APPPPCharacter` | `SetHoldingTheFlag(bool bHolding)` | 깃발 소지 상태 동기화 | `bHolding` | `void` | Local | 깃발 소지 시 점프/발사/재장전 등 일부 동작 제한. |
| `APPPPCharacter` | `Tick(float DeltaTime)` | 프레임별 캐릭터 상태 업데이트 | `DeltaTime` | `void` | Local | `RotateInPlace()`, `PollInit()` 실행. 로컬 컨트롤러 전용 처리 포함. |


# PPPPAnimInstance API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `UPPPPAnimInstance` | `NativeInitializeAnimation()` | 애니메이션 인스턴스 초기화. PawnOwner를 `APPPPCharacter`로 캐스팅 | - | `void` | Local |
| `UPPPPAnimInstance` | `NativeUpdateAnimation(float DeltaTime)` | 매 프레임 애니메이션 관련 변수 갱신 | `DeltaTime` – 프레임 간 경과 시간 | `void` | Local |

---

## **주요 애니메이션 변수 (Public BlueprintReadOnly)**

| Variable | Type | Description |
|----------|------|-------------|
| `Speed` | `float` | 현재 수평 속도 (`Velocity.Size()`) |
| `bIsInAir` | `bool` | 점프/공중 상태 여부 (`CharacterMovement->IsFalling()`) |
| `bIsAccelerating` | `bool` | 가속 중 여부 |
| `bWeaponEquipped` | `bool` | 무기 장착 여부 |
| `bIsCrouched` | `bool` | 앉기 상태 여부 |
| `bAiming` | `bool` | 조준 상태 여부 |
| `TurningInPlace` | `ETurningInPlace` | 제자리 회전 상태 |
| `YawOffset` | `float` | 좌우 이동 시 Yaw 보정값 |
| `Lean` | `float` | 캐릭터 Lean 값 (좌우 기울기) |
| `AO_Yaw`, `AO_Pitch` | `float` | Aim Offset 값 |
| `LeftHandTransform` | `FTransform` | 왼손 소켓 위치 (FABRIK 적용) |
| `RightHandRotation` | `FRotator` | 오른손 LookAt 회전 (로컬 전용) |
| `bLocallyControlled` | `bool` | 로컬 컨트롤러 여부 |
| `bRotateRootBone` | `bool` | 루트본 회전 활성화 여부 |
| `bElimmed` | `bool` | 사망 상태 여부 |
| `bUseFABRIK` | `bool` | FABRIK IK 사용 여부 (재장전·수류탄 중 비활성) |
| `bUseAimOffsets` | `bool` | Aim Offset 사용 여부 |
| `bTransformRightHand` | `bool` | 오른손 위치 변환 여부 |
| `bHoldingTheFlag` | `bool` | 깃발 소지 상태 |

---

## **업데이트 로직 요약 (NativeUpdateAnimation)**

- **기본 상태 갱신**: `Speed`, `bIsInAir`, `bIsAccelerating` 등은 `CharacterMovement`에서 가져옴.  
- **무기 및 손 위치 처리**:  
  - 무기 장착 시 `LeftHandTransform`을 **FABRIK**으로 보정.  
  - 로컬 컨트롤러는 `RightHandRotation`을 `FindLookAtRotation`으로 실시간 조정.  
- **FABRIK & Aim Offset 제약**:  
  - `CombatState == ECS_Unoccupied`에서만 활성화.  
  - 수류탄 투척, 재장전 시 자동 비활성.

