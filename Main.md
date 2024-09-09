# 안드로이드 스튜디오로 제작한 미니 게임 프로젝트
## 구성
* 미니 게임은 총 세 가지이고 **틱택토, 블랙잭, 보드 게임**으로 구성
* **틱택토 미니 게임**: 간단하지만 전략적인 보드 게임으로, 두 명의 플레이어가 번갈아 가며 X 또는 O를 3x3 격자에 표시하여 세 개의 기호를 가로, 세로, 또는 대각선으로 일렬로 나란히 배치하면 이기는 게임
* **블랙잭 미니 게임**: 이 게임은 주로 딜러와 플레이어 간의 대결로 진행되며, 목표는 카드를 이용해 손에 있는 카드의 합이 21에 최대한 가깝게 만드는 것임. 카드의 합이 21을 초과하면 플레이어는 "버스트(bust)" 되며, 즉시 패배.
* **보드 미니 게임**: 주사위를 굴려 플레이어와 컴퓨터가 번갈아가며 이동. 99번 타일에 먼저 도착하는 쪽이 승리.

***

## 틱택토 미니 게임<코드설명>
* **activity_tic_tac_toe.xml**: 이 레이아웃은 ScrollView 안에 LinearLayout이 포함된 구조. ScrollView는 사용자가 화면의 내용을 스크롤할 수 있게 해주며, 주로 많은 콘텐츠가 화면에 나타날 때 사용. LinearLayout은 세로 방향(vertical)으로 자식 요소들을 정렬.
* **TicTacToeActivity.java**: 
1. **클래스 및 멤버 변수**:
> buttons 배열은 9개의 버튼을 저장하는 배열. 각 버튼은 게임의 격자 칸을 나타냄. board는 3x3 문자열 배열로, 현재 게임 상태를 저장. 각 배열 요소는 "X", "O", 또는 null일 수 있음. currentPlayer는 현재 플레이어를 나타내며, "X" 또는 "O"임.
2. **onCreate 메서드**:
> onCreate는 액티비티가 생성될 때 호출. 여기서 레이아웃을 설정하고 UI 요소를 초기화.
> buttons 배열의 각 요소를 레이아웃의 버튼들과 연결.
> 각 버튼에 클릭 리스너를 설정하여 사용자가 버튼을 클릭했을 때 onGridButtonClick 메서드를 호출.
> switchToBlackjackButton과 switchToBoardGameButton 버튼에도 클릭 리스너를 설정하여 다른 액티비티로 전환할 수 있게 함.
3. **onGridButtonClick 메서드**:
> 사용자가 버튼을 클릭하면 호출. 클릭된 버튼의 인덱스에 따라 보드의 위치를 계산.
> 해당 칸이 비어 있으면 현재 플레이어의 기호("X" 또는 "O")를 설정하고, 버튼에 기호를 표시.
> 승리 조건을 검사하여 승리 시 알림을 표시하고 보드를 리셋.
> 보드가 가득 찼는지 검사하여 무승부 시 알림을 표시하고 보드를 리셋.
> 플레이어가 "O"일 때는 컴퓨터의 이동을 수행.
4. **switchPlayer 메서드**:
> 현재 플레이어를 "X"에서 "O"로 또는 그 반대로 변경.
5. **computerMove 메서드**: 
> 컴퓨터의 이동을 처리. 빈 칸을 찾을 때까지 무작위로 인덱스를 생성. 빈 칸에 컴퓨터의 기호를 설정하고, 해당 버튼에 기호를 표시. 승리 또는 무승부를 검사하고, 게임 결과에 따라 보드를 리셋. 마지막으로 플레이어를 전환.
6. **checkForWin 메서드**: 
> 현재 플레이어의 승리 조건을 검사. 행, 열, 대각선을 검사하여 승리를 확인.
7. **isBoardFull 메서드**: 
> 보드가 가득 찼는지 검사. 빈 칸이 있으면 false, 빈 칸이 없으면 true를 반환.
8. **resetBoard 메서드**: 
> 보드를 리셋하여 모든 버튼을 빈 상태로 돌리고, board 배열을 초기화하며, 현재 플레이어를 "X"로 설정.

***

## 블랙잭 미니 게임<코드설명>
* **activity_blackjack_game.xml**: ScrollView를 사용하여 내용이 화면보다 클 경우 스크롤 가능하도록 설정.
내부에는 LinearLayout이 있으며, 수직 방향으로 구성. 이 레이아웃 안에 게임 타이틀, 설명, 플레이어와 딜러의 카드 및 점수, 버튼 등이 포함.
* **strings.xml**: 앱에서 사용할 문자열 리소스를 정의. app_name은 앱의 이름을 설정하며, _21은 블랙잭 게임의 규칙을 설명하는 문자열을 포함.
* **BlackjackGameActivity.java**: 
주요 역할은 카드 게임의 로직을 처리하고, UI를 업데이트하며, 사용자 인터랙션을 관리하는 것임.
1. **변수 선언**:
* 1. > deck: 카드 덱을 저장하는 리스트.
* 2. > playerHand, dealerHand: 플레이어와 딜러의 손에 있는 카드들을 저장하는 리스트.
* 3. > playerScoreText, dealerScoreText, resultText, playerCardsText, dealerCardsText: UI 요소를 참조하는 TextView 객체들.
* 4. > playerScore, dealerScore: 플레이어와 딜러의 현재 점수를 저장하는 변수.
2. **onCreate 메서드**:
> onCreate는 액티비티가 처음 생성될 때 호출. setContentView를 사용하여 레이아웃을 설정.
3. **UI 요소 초기화**:
> UI 요소를 ID를 통해 찾고 변수에 할당.
4. **버튼 설정**:
> 게임의 버튼들을 참조.
5. **카드 덱 초기화**:
> 카드 덱과 손에 있는 카드 리스트를 초기화. initializeDeck() 메서드를 호출하여 카드 덱을 설정.
6. **버튼 클릭 리스너 설정**:
> 각 버튼에 클릭 리스너를 설정하여 클릭 시 startGame(), hit(), stand() 메서드를 호출.
7. **게임 전환 버튼 설정**:
> 틱택토 미니게임과 보드 미니게임으로 전환하는 버튼을 설정. Intent를 사용하여 다른 액티비티를 시작.
8. **메서드 설명**:
* 1. > initializeDeck() 메서드는 카드 덱을 초기화하고 섞음. 각 무늬와 값 조합으로 카드를 생성하여 deck 리스트에 추가.
* 2. > startGame() 메서드는 게임을 시작하는 메서드. 플레이어와 딜러의 손을 초기화하고, 각자 2장의 카드를 나눠줌. 점수와 카드 텍스트를 업데이트.
* 3. > hit() 메서드는 플레이어가 카드를 추가로 받는 메서드. 카드 추가 후 점수를 업데이트하고, 버스트(21 초과) 시 결과를 표시.
* 4. > stand() 메서드는 플레이어가 스탠드를 선택하면 딜러의 차례. 딜러가 17점 미만일 때까지 카드를 추가하고, 점수를 비교하여 결과를 결정.
* 5. > updateScores() 메서드는 플레이어와 딜러의 점수를 업데이트하고 UI에 반영.
* 6. > updateCardTexts() 메서드는 플레이어와 딜러의 카드 리스트를 텍스트로 변환하여 UI에 표시.
* 7. > getCardListText() 메서드는 카드 리스트를 문자열로 변환하여 카드 목록을 텍스트로 반환.
* 8. > getScore() 메서드는 카드 리스트를 기반으로 점수를 계산. 에이스(A)는 1 또는 11로 계산되며, 점수가 21을 초과하면 에이스의 값을 1로 조정.
* 9. > resetScores() 메서드는 점수를 0으로 초기화하고 UI를 업데이트.
* 10. > Card 클래스는 카드의 값과 무늬를 저장하는 클래스. toString() 메서드를 통해 카드 정보를 문자열로 반환.

***

## 보드 미니 게임<코드설명>
* **activity_board_game.xml**: LinearLayout을 사용하여 수직으로 요소들을 배치하고, TextView와 Button을 포함하여 제목, 설명, 게임 보드, 버튼을 배치. 각 UI 요소는 사용자가 상호작용할 수 있도록 설정되어 있으며, 버튼 클릭 시 다른 액티비티로 전환할 수 있음. GridLayout은 보드 게임의 보드 영역을 정의하는데 사용.
* **BoardGameActivity.java**: 
1. **클래스 및 멤버 변수**:
* 1. > BOARD_SIZE: 보드의 크기를 정의하는 상수. 이 경우 10x10 보드.
* 2. > SPECIAL_TILE_COUNT: 보너스 타일의 개수.
* 3. > OBSTACLE_TILE_COUNT: 장애물 타일의 개수.
* 4. > POWER_UP_TILE_COUNT: 파워업 타일의 개수.
* 5. > TELEPORT_TILE_COUNT: 텔레포트 타일의 개수.
* 6. > WIN_TILE: 골인 타일의 인덱스.
* 7. > gridLayout: 보드를 구성하는 GridLayout.
* 8. > rollDiceButton: 주사위를 굴리는 버튼.
* 9. > winnerMessageTextView: 승리 메시지를 표시하는 TextView.
* 10. > playerPosition: 플레이어의 현재 위치를 저장하는 변수.
* 11. > computerPosition: 컴퓨터의 현재 위치를 저장하는 변수.
* 12. > playerPower: 플레이어의 파워 상태를 저장하는 변수. 기본값은 1.
* 13. > computerPower: 컴퓨터의 파워 상태를 저장하는 변수. 기본값은 1.
* 14. > tiles: 보드의 타일을 나타내는 Button 배열.
* 15. > playerTurn: 현재 차례가 플레이어인지 여부를 나타내는 변수.
* 16. > tileTypes: 각 타일의 타입을 저장하는 배열.
2. **onCreate**:
* 1. > onCreate(Bundle savedInstanceState): 액티비티가 생성될 때 호출. UI를 설정하고, 게임 보드를 초기화.
* 2. > setContentView(R.layout.activity_board_game): 레이아웃 파일을 설정.
* 3. > findViewById(...): UI 요소를 찾음.
* 4. > setupBoard(): 보드를 설정하고 타일을 초기화.
* 5. > rollDiceButton.setOnClickListener(...): 주사위를 굴릴 때 호출되는 리스너를 설정.
* 6. > Button switchToBlackjackGameButton 및 Button switchToTicTacToeButton: 다른 게임으로 전환하는 버튼을 설정.
3. **setupBoard**:
* 1. > setupBoard(): 게임 보드를 설정하고, 타일을 배치.
* 2. > gridLayout.setRowCount(BOARD_SIZE) 및 gridLayout.setColumnCount(BOARD_SIZE): 보드의 행과 열 수를 설정.
* 3. > tiles 및 tileTypes 배열을 초기화.
* 4. > tileIndices 리스트를 생성하고 무작위로 섞음.
* 5. > 특별 타일의 위치를 설정하고, 기본 타일로 나머지 타일을 설정.
* 6. > 각 타일을 GridLayout에 추가하고 배경 및 텍스트를 설정.
4. **setTileAppearance**:
* 1. > setTileAppearance(Button cell, int index, int tileType): 각 타일의 외관을 설정.
* 2. > tileType에 따라 타일의 배경 색상과 텍스트를 설정.
* 3. > 보너스, 장애물, 파워업, 텔레포트 타일의 색상과 라벨을 설정.
5. **rollDice**:
* 1. > rollDice(): 플레이어가 주사위를 굴리는 메소드.
* 2. > 주사위 결과를 생성하고, 플레이어의 위치를 업데이트.
* 3. > 플레이어가 보드의 끝에 도달하면 게임을 종료하고 승리를 알림.
* 4. > 그렇지 않으면 특별 타일을 확인하고, 턴을 컴퓨터로 전환.
6. **computerTurn**:
* 1. > computerTurn(): 컴퓨터가 주사위를 굴리는 메소드.
* 2. > 주사위 결과를 생성하고, 컴퓨터의 위치를 업데이트.
* 3. > 컴퓨터가 보드의 끝에 도달하면 게임을 종료하고 승리를 알림.
* 4. > 그렇지 않으면 특별 타일을 확인하고, 턴을 플레이어로 전환.
7. **updatePlayerPositions**:
* 1. > updatePlayerPositions(): 보드의 플레이어와 컴퓨터 위치를 업데이트.
* 2. > 플레이어와 컴퓨터의 현재 위치를 타일에 표시.
* 3. > 타일의 색상과 텍스트를 업데이트.
8. **checkSpecialTiles**:
* 1. > checkSpecialTiles(boolean isPlayer): 현재 위치의 타일 유형에 따라 이벤트를 처리.
* 2. > 장애물 타일에서는 위치를 3칸 뒤로 이동.
* 3. > 파워업 타일에서는 이동 거리를 두 배로 증가.
* 4. > 텔레포트 타일에서는 랜덤 위치로 이동.
* 5. > 보너스 타일에서는 다시 주사위를 굴림.
9. **endGame**:
* 1. > endGame(int winner): 게임을 종료하고 승리 메시지를 표시.
* 2. > 승리 메시지를 winnerMessageTextView에 설정하고, 2초 후 게임 상태를 초기화.
* 3. > 플레이어와 컴퓨터의 위치와 파워 상태를 초기화하고, 보드를 업데이트.