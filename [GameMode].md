# PPPPGameMode API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPGameMode` | `Tick(float DeltaTime)` | 매 프레임 경기 상태와 카운트다운 업데이트 | `DeltaTime` | `void` | Server |
| `APPPPGameMode` | `PlayerEliminated(APPPPCharacter* ElimmedCharacter, PPPPPlayerController* VictimController, PPPPPlayerController* AttackerController)` | 플레이어 사망 처리, 점수 및 리더 상태 갱신 | `ElimmedCharacter` – 사망 캐릭터<br>`VictimController` – 희생자 컨트롤러<br>`AttackerController` – 공격자 컨트롤러 | `void` | Server |
| `APPPPGameMode` | `RequestRespawn(ACharacter* ElimmedCharacter, AController* ElimmedController)` | 플레이어 리스폰 처리. 랜덤 `PlayerStart`에서 재시작 | `ElimmedCharacter`, `ElimmedController` | `void` | Server |
| `APPPPGameMode` | `PlayerLeftGame(APPPPPlayerState* PlayerLeaving)` | 게임 도중 이탈 플레이어 처리 | `PlayerLeaving` – 떠난 플레이어 상태 | `void` | Server |
| `APPPPGameMode` | `CalculateDamage(AController* Attacker, AController* Victim, float BaseDamage)` | 공격자와 피해자 관계에 따른 데미지 계산 | `Attacker`, `Victim`, `BaseDamage` | `float` – 최종 데미지 | Server |
| `APPPPGameMode` | `BeginPlay()` | 게임 시작 시 초기화. 레벨 시작 시간 기록 | - | `void` | Server |
| `APPPPGameMode` | `OnMatchStateSet()` | 매치 상태 변경 시 모든 컨트롤러에 알림 | - | `void` | Server |
| `APPPPGameMode` | `GetCountdownTime()` | 현재 카운트다운 시간 반환 | - | `float` | Local |

---

## **주요 변수**

| Variable | Type | Description |
|----------|------|-------------|
| `WarmupTime` | `float` | 경기 시작 전 대기 시간(기본 10초) |
| `MatchTime` | `float` | 경기 진행 시간(기본 120초) |
| `CooldownTime` | `float` | 경기 종료 후 쿨다운 시간(기본 10초) |
| `LevelStartingTime` | `float` | 레벨 시작 시각 |
| `bTeamsMatch` | `bool` | 팀전 여부 |
| `CountdownTime` | `float` | 현재 남은 카운트다운 시간 |
| `MatchState::Cooldown` | `FName` | 쿨다운 상태 식별자 |


---

# PPPPCaptureTheFlagGameMode API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPCaptureTheFlagGameMode` | `PlayerEliminated(APPPPCharacter* ElimmedCharacter, PPPPPlayerController* VictimController, PPPPPlayerController* AttackerController)` | 플레이어 사망 처리. 기본 `PPPPGameMode` 사망 로직 호출 | `ElimmedCharacter`, `VictimController`, `AttackerController` | `void` | Server |
| `APPPPCaptureTheFlagGameMode` | `FlagCaptured(AFlag* Flag, AFlagZone* Zone)` | 깃발이 점령 구역에 전달되었을 때 팀 점수 반영 | `Flag` – 전달된 깃발<br>`Zone` – 점령 구역 | `void` | Server |

---

# PPPPLobbyGameMode API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPLobbyGameMode` | `PostLogin(APlayerController* NewPlayer)` | 새 플레이어가 로비에 접속할 때 호출. 플레이어 수가 원하는 수에 도달하면 Seamless Travel을 통해 해당 매치 맵으로 전환 | `NewPlayer` – 새로 접속한 플레이어 컨트롤러 | `void` | Server |

---



# PPPPTeamsGameMode API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPTeamsGameMode` | `PostLogin(APlayerController* NewPlayer)` | 새 플레이어가 접속 시 팀을 자동 배정. Red와 Blue 팀 인원수를 균형 맞춤 | `NewPlayer` – 새로 접속한 컨트롤러 | `void` | Server |
| `APPPPTeamsGameMode` | `Logout(AController* Exiting)` | 나간 플레이어의 팀에서 해당 PlayerState 제거 | `Exiting` – 나가는 컨트롤러 | `void` | Server |
| `APPPPTeamsGameMode` | `HandleMatchHasStarted()` | 경기 시작 시 팀이 없는 플레이어를 자동으로 Red 또는 Blue 팀에 배정 | - | `void` | Server |
| `APPPPTeamsGameMode` | `CalculateDamage(AController* Attacker, AController* Victim, float BaseDamage)` | 팀킬 방지를 위한 데미지 계산. 같은 팀 공격 시 0으로 처리 | `Attacker`, `Victim`, `BaseDamage` | `float` – 최종 데미지 | Server |
| `APPPPTeamsGameMode` | `PlayerEliminated(APPPPCharacter* ElimmedCharacter, PPPPPlayerController* VictimController, PPPPPlayerController* AttackerController)` | 플레이어 사망 처리 후 팀 점수 반영 | `ElimmedCharacter`, `VictimController`, `AttackerController` | `void` | Server |


