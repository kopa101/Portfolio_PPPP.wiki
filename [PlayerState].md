# PPPPPlayerState API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPPlayerState` | `GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const` | `Defeats`, `Team` 복제 설정 | `OutLifetimeProps` | `void` | Server/Client |
| `APPPPPlayerState` | `OnRep_Score()` | 점수 변경 시 클라이언트 HUD 업데이트 | - | `void` | Client |
| `APPPPPlayerState` | `OnRep_Defeats()` | 사망 횟수 변경 시 클라이언트 HUD 업데이트 | - | `void` | Client |
| `APPPPPlayerState` | `AddToScore(float ScoreAmount)` | 점수 추가 및 HUD 업데이트 | `ScoreAmount` | `void` | Server |
| `APPPPPlayerState` | `AddToDefeats(int32 DefeatsAmount)` | 사망 횟수 추가 및 HUD 업데이트 | `DefeatsAmount` | `void` | Server |
| `APPPPPlayerState` | `SetTeam(ETeam TeamToSet)` | 팀 설정 및 캐릭터 팀 컬러 변경 | `TeamToSet` | `void` | Server |
| `APPPPPlayerState` | `OnRep_Team()` | 팀 변경 시 캐릭터 팀 컬러 갱신 | - | `void` | Client |
