# PPPPPlayerController API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPPlayerController` | `BeginPlay()` | 초기 HUD 참조 설정 및 서버 매치 상태 동기화 요청 | - | `void` | Local/Server |
| `APPPPPlayerController` | `Tick(float DeltaTime)` | 매 프레임 HUD, 시간 동기화, 핑 체크 업데이트 | `DeltaTime` | `void` | Local |
| `APPPPPlayerController` | `OnPossess(APawn* InPawn)` | 캐릭터 소유 시 초기 HUD 값 설정 | `InPawn` | `void` | Local |
| `APPPPPlayerController` | `SetHUDHealth(float Health, float MaxHealth)` | HUD 체력 게이지 및 텍스트 갱신 | `Health`, `MaxHealth` | `void` | Local |
| `APPPPPlayerController` | `SetHUDShield(float Shield, float MaxShield)` | HUD 쉴드 게이지 및 텍스트 갱신 | `Shield`, `MaxShield` | `void` | Local |
| `APPPPPlayerController` | `SetHUDScore(float Score)` | HUD 점수 표시 갱신 | `Score` | `void` | Local |
| `APPPPPlayerController` | `SetHUDDefeats(int32 Defeats)` | HUD 사망 횟수 표시 갱신 | `Defeats` | `void` | Local |
| `APPPPPlayerController` | `SetHUDWeaponAmmo(int32 Ammo)` | 현재 무기의 탄약 수 갱신 | `Ammo` | `void` | Local |
| `APPPPPlayerController` | `SetHUDCarriedAmmo(int32 Ammo)` | 소지 탄약 수 갱신 | `Ammo` | `void` | Local |
| `APPPPPlayerController` | `SetHUDMatchCountdown(float CountdownTime)` | 경기 진행 중 남은 시간 표시 | `CountdownTime` | `void` | Local |
| `APPPPPlayerController` | `SetHUDAnnouncementCountdown(float CountdownTime)` | 경기 시작 전/종료 후 카운트다운 표시 | `CountdownTime` | `void` | Local |
| `APPPPPlayerController` | `SetHUDGrenades(int32 Grenades)` | 보유 수류탄 수 갱신 | `Grenades` | `void` | Local |
| `APPPPPlayerController` | `HideTeamScores()` | 팀 점수 표시 제거 | - | `void` | Local |
| `APPPPPlayerController` | `InitTeamScores()` | HUD에 팀 점수 초기화(0점) | - | `void` | Local |
| `APPPPPlayerController` | `SetHUDRedTeamScore(int32 RedScore)` | 레드 팀 점수 HUD 갱신 | `RedScore` | `void` | Local |
| `APPPPPlayerController` | `SetHUDBlueTeamScore(int32 BlueScore)` | 블루 팀 점수 HUD 갱신 | `BlueScore` | `void` | Local |
| `APPPPPlayerController` | `BroadcastElim(APlayerState* Attacker, APlayerState* Victim)` | 모든 클라이언트에 킬 알림 브로드캐스트 | `Attacker`, `Victim` | `void` | **Server → Client** |
| `APPPPPlayerController` | `ClientElimAnnouncement(APlayerState* Attacker, APlayerState* Victim)` | 클라이언트 HUD에 킬 알림 추가 | 동일 | `void` | **Client (Reliable)** |
| `APPPPPlayerController` | `OnMatchStateSet(FName State, bool bTeamsMatch)` | 경기 상태 변경 시 HUD와 점수판 갱신 | `State`, `bTeamsMatch` | `void` | Local |
| `APPPPPlayerController` | `HandleMatchHasStarted(bool bTeamsMatch)` | HUD 초기화 및 팀 점수판 표시 여부 결정 | `bTeamsMatch` | `void` | Local |
| `APPPPPlayerController` | `HandleCooldown()` | 경기 종료 후 HUD 초기화 및 결과 알림 표시 | - | `void` | Local |
| `APPPPPlayerController` | `ServerRequestServerTime(float TimeOfClientRequest)` | 서버 시간 동기화를 위한 요청 전송 | `TimeOfClientRequest` | `void` | **Server (Reliable)** |
| `APPPPPlayerController` | `ClientReportServerTime(float TimeOfClientRequest, float TimeServerReceivedClientRequest)` | 클라이언트에서 서버와 시간 차이 계산 | `TimeOfClientRequest`, `TimeServerReceivedClientRequest` | `void` | **Client (Reliable)** |
| `APPPPPlayerController` | `ServerCheckMatchState()` | 현재 서버 매치 상태 요청 및 초기화 | - | `void` | **Server (Reliable)** |
| `APPPPPlayerController` | `ClientJoinMidgame(FName StateOfMatch, float Warmup, float Match, float Cooldown, float StartingTime)` | 중간 접속 플레이어에게 현재 경기 상태와 시간 정보 전달 | `StateOfMatch`, `Warmup`, `Match`, `Cooldown`, `StartingTime` | `void` | **Client (Reliable)** |
| `APPPPPlayerController` | `CheckPing(float DeltaTime)` | 핑 상태 모니터링 및 서버에 보고 | `DeltaTime` | `void` | Local |
| `APPPPPlayerController` | `HighPingWarning()` | HUD에 높은 핑 경고 표시 | - | `void` | Local |
| `APPPPPlayerController` | `StopHighPingWarning()` | 높은 핑 경고 종료 | - | `void` | Local |
| `APPPPPlayerController` | `ServerReportPingStatus(bool bHighPing)` | 높은 핑 여부를 서버에 보고 | `bHighPing` | `void` | **Server (Reliable)** |
| `APPPPPlayerController` | `ShowReturnToMainMenu()` | 메인 메뉴 위젯 열기/닫기 토글 | - | `void` | Local |
| `APPPPPlayerController` | `PollInit()` | HUD 초기화가 지연될 경우 값 재설정 | - | `void` | Local |
| `APPPPPlayerController` | `SetupInputComponent()` | 입력 바인딩 설정(메뉴 열기 등) | - | `void` | Local |
| `APPPPPlayerController` | `GetServerTime()` | 서버 시간 반환(클라이언트는 보정된 시간 사용) | - | `float` | Local |