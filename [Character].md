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
