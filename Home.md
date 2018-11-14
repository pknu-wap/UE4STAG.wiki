생각 정리
1. FStatus -> Health와 Energy Shield는 비슷하지만 다르다. 따라서 각각의 구조체를 선언.
 Health 같은 경우에는 hp<=0 인 경우 Die()를 호출 한다거나 ...
 Character에서 Get,Set,Recovery,Die 등의 구조체 변수를 조작하는 함수 정의해서 사용하겠음
2. SpellController는 FMap<string, FBaseSpell>로 생성되는 과정에서 id와 Spell정보를... 어떻게 넣어줘야 하지 ?????
 Init 단계에서 InputKey와 Bind ? - 블루프린트도 아니고 그냥 클래스를 에디터에서 어떻게 만져줄 수 있는지 모르겠네
 스펠을 사용시 자원 소모값을 비교, CCController에서 Silent 상태일 경우 등을 판단하여 스킬 사용 on/off 관리
 대충 이런걸 정보를 넘겨주면 알아서 판단해서 하게끔
3. 계수도 Get Set 범위 정해주고 마찬가지로.. SpellController에다가 계수, 

[__HOME__](https://github.com/pknu-wap/UE4STAG/wiki) 
- [__FBFGameInstance__](https://github.com/pknu-wap/UE4STAG/wiki/FBFGameInstance) : GameInstance
  - [__언리얼 제공 커스텀__]
    - [_FBFPlayerController_](https://github.com/pknu-wap/UE4STAG/wiki/FBFPlayerController) : PlayerController 
    - [_FBFGameState_](https://github.com/pknu-wap/UE4STAG/wiki/FBFGameState) : GameState
    - [_FBFPlayerState_](https://github.com/pknu-wap/UE4STAG/wiki/FBFPlayerState) : PlayerState
    - [_FBFGameMode_](https://github.com/pknu-wap/UE4STAG/wiki/FBFGameMode) : GameModeBase
    - [_FBFSaveGame_](https://github.com/pknu-wap/UE4STAG/wiki/FBFSaveGAme) : SaveGame
  - [__추가 모듈__]
    - [_UIManager_](https://github.com/pknu-wap/UE4STAG/wiki/UIManager)
    - [_SoundManager_](https://github.com/pknu-wap/UE4STAG/wiki/SoundManager)
  - [__유닛__]
    - [_FBFCharacter_](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)  : [__ISaveable__](https://github.com/pknu-wap/UE4STAG/wiki/ISaveable) : ACharacter
      - [_FBFPlayableCharacter_](https://github.com/pknu-wap/UE4STAG/wiki/FBFPlayableCharacter) : [FBFCharacter](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)
      - [_FBFEnemyCharacer_](https://github.com/pknu-wap/UE4STAG/wiki/FBFEnemyCharacer) : [FBFCharacter](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)
  - [__유닛 컴포넌트__]
    - [_FStatus_](https://github.com/pknu-wap/UE4STAG/wiki/FStatus)
      - [FHealth](https://github.com/pknu-wap/UE4STAG/wiki/FHealth)
      - [FEnergy](https://github.com/pknu-wap/UE4STAG/wiki/FEnergy)
      - [FShield](https://github.com/pknu-wap/UE4STAG/wiki/FShield) 
    - [_FIncrement_](https://github.com/pknu-wap/UE4STAG/wiki/FIncrement)
    - [_FSpellController_](https://github.com/pknu-wap/UE4STAG/wiki/FSpellController)
      - [FBaseSpell](https://github.com/pknu-wap/UE4STAG/wiki/FBaseSpell)
    - [_FCCController_](https://github.com/pknu-wap/UE4STAG/wiki/FCCController)
      - [FBaseCC](https://github.com/pknu-wap/UE4STAG/wiki/FBaseCC)
        - [FStun](https://github.com/pknu-wap/UE4STAG/wiki/FStun) : [FBaseCC](https://github.com/pknu-wap/UE4STAG/wiki/FBaseCC)
        - [FSilent](https://github.com/pknu-wap/UE4STAG/wiki/FSilent) : [FBaseCC](https://github.com/pknu-wap/UE4STAG/wiki/FBaseCC)
        - [FSlow](https://github.com/pknu-wap/UE4STAG/wiki/FSlow) : [FBaseCC](https://github.com/pknu-wap/UE4STAG/wiki/FBaseCC)