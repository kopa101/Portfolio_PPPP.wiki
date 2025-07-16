# PPPPGameState API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPGameState` | `GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const` | `TopScoringPlayers`, `RedTeamScore`, `BlueTeamScore`를 네트워크에서 복제 설정 | `OutLifetimeProps` – 복제 속성 배열 | `void` | Server/Client |
| `APPPPGameState` | `UpdateTopScore(APPPPPlayerState* ScoringPlayer)` | 최고 점수 플레이어 갱신. 동점자는 배열에 추가 | `ScoringPlayer` – 점수를 얻은 플레이어 | `void` | Server |
| `APPPPGameState` | `RedTeamScores()` | 레드 팀 점수 증가 및 HUD 업데이트 | - | `void` | Server |
| `APPPPGameState` | `BlueTeamScores()` | 블루 팀 점수 증가 및 HUD 업데이트 | - | `void` | Server |
| `APPPPGameState` | `OnRep_RedTeamScore()` | 레드 팀 점수 클라이언트 동기화 시 HUD 갱신 | - | `void` | Client |
| `APPPPGameState` | `OnRep_BlueTeamScore()` | 블루 팀 점수 클라이언트 동기화 시 HUD 갱신 | - | `void` | Client |

---

## **주요 변수**

| Variable | Type | Description |
|----------|------|-------------|
| `TopScoringPlayers` | `TArray<APPPPPlayerState*>` | 최고 점수 플레이어 목록 (동점 가능) |
| `RedTeam`, `BlueTeam` | `TArray<APPPPPlayerState*>` | 레드/블루 팀 소속 플레이어 목록 |
| `RedTeamScore`, `BlueTeamScore` | `float (ReplicatedUsing)` | 팀 점수. 복제 시 HUD 자동 업데이트 |
| `TopScore` | `float` | 현재 최고 점수 |
