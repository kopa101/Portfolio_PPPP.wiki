# PPPPHUD API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `APPPPHUD` | `BeginPlay()` | HUD 초기화 | - | `void` | Local |
| `APPPPHUD` | `DrawHUD()` | 매 프레임 조준선(Crosshair)과 HUD 요소를 그리기 | - | `void` | Local |
| `APPPPHUD` | `DrawCrosshair(UTexture2D* Texture, FVector2D ViewportCenter, FVector2D Spread, FLinearColor CrosshairColor)` | 단일 조준선을 화면에 그리기 | `Texture` – 이미지<br>`ViewportCenter` – 화면 중앙 좌표<br>`Spread` – 퍼짐 거리<br>`CrosshairColor` – 색상 | `void` | Local |
| `APPPPHUD` | `AddCharacterOverlay()` | 체력, 쉴드 등 캐릭터 상태를 표시하는 오버레이 추가 | - | `void` | Local |
| `APPPPHUD` | `AddAnnouncement()` | 경기 시작/종료 알림 위젯 추가 | - | `void` | Local |
| `APPPPHUD` | `AddElimAnnouncement(FString Attacker, FString Victim)` | 킬 알림 위젯 추가 및 기존 메시지 위치 재정렬 | `Attacker` – 공격자 이름<br>`Victim` – 희생자 이름 | `void` | Local |
| `APPPPHUD` | `ElimAnnouncementTimerFinished(UElimAnnouncement* MsgToRemove)` | 일정 시간 후 킬 알림 제거 | `MsgToRemove` – 제거할 위젯 | `void` | Local |

---

# PPPPAnnouncement API 명세서

| Class | Widget | Description | Type |
|-------|--------|-------------|------|
| `UPPPPAnnouncement` | `WarmupTime` | 경기 시작 전 남은 준비 시간을 표시 | `UTextBlock*` |
| `UPPPPAnnouncement` | `AnnouncementText` | 경기 시작, 종료 등 주요 알림 문구 표시 | `UTextBlock*` |
| `UPPPPAnnouncement` | `InfoText` | 추가 정보(팀 점수, 승리 조건 등) 표시 | `UTextBlock*` |

---

# PPPPCharacterOverlay API 명세서

| Class | Widget | Description | Type |
|-------|--------|-------------|------|
| `UPPPPCharacterOverlay` | `HealthBar` | 플레이어 체력 게이지 | `UProgressBar*` |
| `UPPPPCharacterOverlay` | `HealthText` | 체력 수치를 숫자로 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `ShieldBar` | 쉴드 게이지 | `UProgressBar*` |
| `UPPPPCharacterOverlay` | `ShieldText` | 쉴드 수치를 숫자로 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `ScoreAmount` | 현재 점수 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `RedTeamScore` | 레드 팀 점수 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `BlueTeamScore` | 블루 팀 점수 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `ScoreSpacerText` | 점수 구분자(팀전일 때 사용) | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `DefeatsAmount` | 사망 횟수 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `WeaponAmmoAmount` | 현재 장착 무기의 탄약 수 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `CarriedAmmoAmount` | 소지한 탄약 수 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `MatchCountdownText` | 경기 남은 시간 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `GrenadesText` | 보유 수류탄 수 표시 | `UTextBlock*` |
| `UPPPPCharacterOverlay` | `HighPingImage` | 높은 핑 경고 아이콘 | `UImage*` |
| `UPPPPCharacterOverlay` | `HighPingAnimation` | 높은 핑 경고 애니메이션 | `UWidgetAnimation*` |


---

# PPPPElimAnnouncement API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `UPPPPElimAnnouncement` | `SetElimAnnouncementText(FString AttackerName, FString VictimName)` | 킬 알림 텍스트를 설정. 공격자와 희생자의 이름을 UI에 표시 | `AttackerName` – 공격자 이름<br>`VictimName` – 희생자 이름 | `void` | Local |

---


# PPPPOverheadWidget API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `UPPPPOverheadWidget` | `SetDisplayText(FString TextToDisplay)` | 오버헤드 UI에 표시할 텍스트를 설정 | `TextToDisplay` – 출력할 문자열 | `void` | Local |
| `UPPPPOverheadWidget` | `ShowPlayerNetRole(APawn* InPawn)` | 대상 Pawn의 네트워크 역할(Authority, Proxy 등)을 오버헤드 UI에 표시 | `InPawn` – 네트워크 역할을 가져올 Pawn | `void` | Local |
| `UPPPPOverheadWidget` | `OnLevelRemovedFromWorld(ULevel* InLevel, UWorld* InWorld)` | 레벨 전환 시 위젯을 제거 | `InLevel`, `InWorld` | `void` | Local |

---

# PPPPReturnToMainMenu API 명세서

| Class | Function | Description | Input | Output | Network |
|-------|----------|-------------|-------|--------|---------|
| `UPPPPReturnToMainMenu` | `MenuSetup()` | 메인 메뉴 위젯 초기화 및 입력 모드 설정. 세션 종료 이벤트 바인딩 | - | `void` | Local |
| `UPPPPReturnToMainMenu` | `MenuTearDown()` | 메인 메뉴 위젯 제거 및 입력 모드 복구. 세션 이벤트 언바인딩 | - | `void` | Local |
| `UPPPPReturnToMainMenu` | `Initialize()` | 위젯 초기화(Override). | - | `bool` – 성공 여부 | Local |
| `UPPPPReturnToMainMenu` | `ReturnButtonClicked()` | “Return” 버튼 클릭 시 호출. 게임 종료 요청 및 세션 파괴 | - | `void` | Local |
| `UPPPPReturnToMainMenu` | `OnDestroySession(bool bWasSuccessful)` | 세션 종료 완료 후 메인 메뉴로 복귀 | `bWasSuccessful` – 세션 종료 성공 여부 | `void` | Local/Server |
| `UPPPPReturnToMainMenu` | `OnPlayerLeftGame()` | 서버에 게임 종료 알림 후 세션 종료 요청 | - | `void` | Local |



