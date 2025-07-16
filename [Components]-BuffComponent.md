# BuffComponent API 명세서

| Class | Function | Description | Input | Output | Network | Notes |
|-------|----------|-------------|------------------|--------|---------|-------|
| `UBuffComponent` | `Heal(float HealAmount, float HealingTime)` | 일정 시간 동안 체력을 회복 | `float HealAmount` – 총 회복량<br>`float HealingTime` – 회복 소요 시간 | `void` | Local | 내부적으로 `HealRampUp()`으로 시간 기반 회복 처리 |
| `UBuffComponent` | `ReplenishShield(float ShieldAmount, float ReplenishTime)` | 일정 시간 동안 쉴드를 회복 | `float ShieldAmount` – 총 회복량<br>`float ReplenishTime` – 회복 소요 시간 | `void` | Local | 내부적으로 `ShieldRampUp()` 호출 |
| `UBuffComponent` | `BuffSpeed(float BuffBaseSpeed, float BuffCrouchSpeed, float BuffTime)` | 플레이어 이동 속도 및 앉기 속도를 일정 시간 동안 버프 | `float BuffBaseSpeed` – 버프 적용 기본 속도<br>`float BuffCrouchSpeed` – 버프 적용 앉기 속도<br>`float BuffTime` – 지속 시간 | `void` | **NetMulticast (Reliable)** | `MulticastSpeedBuff()`에서 클라이언트 동기화 후, `ResetSpeeds()`로 초기화 |
| `UBuffComponent` | `BuffJump(float BuffJumpVelocity, float BuffTime)` | 점프 속도를 일정 시간 동안 버프 | `float BuffJumpVelocity` – 버프 점프 속도<br>`float BuffTime` – 지속 시간 | `void` | **NetMulticast (Reliable)** | `MulticastJumpBuff()`로 클라이언트 동기화 후, `ResetJump()`로 초기화 |
| `UBuffComponent` | `SetInitialSpeeds(float BaseSpeed, float CrouchSpeed)` | 캐릭터 초기 이동 속도 설정 | `float BaseSpeed`, `float CrouchSpeed` | `void` | Local | 버프 초기화 시 기준값으로 사용 |
| `UBuffComponent` | `SetInitialJumpVelocity(float Velocity)` | 캐릭터 초기 점프 속도 설정 | `float Velocity` | `void` | Local | 버프 초기화 시 기준값으로 사용 |
| `UBuffComponent` | `TickComponent(float DeltaTime, ELevelTick TickType, FActorComponentTickFunction* ThisTickFunction)` | 매 프레임 버프 상태 업데이트 | `DeltaTime`, `TickType`, `ThisTickFunction` | `void` | Local | `HealRampUp()` 및 `ShieldRampUp()`에서 사용 |

# ㅁㄴㅇㅁㄴㅇ