# Types Reference (TurningInPlace, CombatState, Team, Announcement)

## 1. TurningInPlace

| Name | DisplayName | Description |
|------|-------------|-------------|
| `ETIP_Left` | Turning Left | 캐릭터가 왼쪽으로 회전 중 |
| `ETIP_Right` | Turning Right | 캐릭터가 오른쪽으로 회전 중 |
| `ETIP_NotTurning` | Not Turning | 회전하지 않는 상태 |
| `ETIP_MAX` | DefaultMAX | 기본값(사용하지 않음) |

---

## 2. CombatState

| Name | DisplayName | Description |
|------|-------------|-------------|
| `ECS_Unoccupied` | Unoccupied | 기본 상태. 모든 전투 관련 동작 가능 |
| `ECS_Reloading` | Reloading | 재장전 중 |
| `ECS_ThrowingGrenade` | Throwing Grenade | 수류탄 투척 중 |
| `ECS_SwappingWeapons` | Swapping Weapons | 무기 교체 중 |
| `ECS_MAX` | DefaultMAX | 기본값(사용하지 않음) |

---

## 3. Team

| Name | DisplayName | Description |
|------|-------------|-------------|
| `ET_RedTeam` | RedTeam | 레드 팀 소속 |
| `ET_BlueTeam` | BlueTeam | 블루 팀 소속 |
| `ET_NoTeam` | NoTeam | 팀 없음 |
| `ET_MAX` | DefaultMAX | 기본값(사용하지 않음) |

---

## 4. Announcement

| Key | Value |
|-----|-------|
| `NewMatchStartsIn` | "New match starts in:" |
| `ThereIsNoWinner` | "There is no winner." |
| `YouAreTheWinner` | "You are the winner!" |
| `PlayersTiedForTheWin` | "Players tied for the win:" |
| `TeamsTiedForTheWin` | "Teams tied for the win:" |
| `RedTeam` | "Red team" |
| `BlueTeam` | "Blue team" |
| `RedTeamWins` | "Red team wins!" |
| `BlueTeamWins` | "Blue team wins!" |

---

## ✅ **특징 및 사용 시 주의사항**

1. **TurningInPlace & CombatState**  
   - 주로 캐릭터 애니메이션 상태 전환(`AnimInstance`) 및 전투 상태 로직(`CombatComponent`)에서 사용됩니다.  
   - `MAX` 값은 **엔진 내부용**이며 실제 로직에서 사용하지 않습니다.

2. **Team**  
   - `GameMode`, `GameState`에서 점수 동기화 시 팀 구분용으로 사용됩니다.

3. **Announcement**  
   - `HUD` 및 `BlasterPlayerController`에서 매치 시작/종료 안내문 출력용으로 사용됩니다.
