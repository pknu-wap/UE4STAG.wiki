[__FBFCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)의 챕터 파트

## <a name="FBFPlayableCharacter"></a> FBFPlayableCharacter
__FBFPlayableCharacter__

```c++
FEnergy Energy;

```
플레이어는
Skill 1~4 에
SpellController->Spells["SkillName1"]
뭐 이런식으로 각 스킬 가져와서
프래스 릴리스에 각각을 넣어줌
이 때 공격력 계수도 같이 넣어서 전달

플레이어 컨트롤러
각각의 위젯에 

2. SpellController는 FMap<string, FBaseSpell>로 생성되는 과정에서 id와 Spell정보를... 어떻게 넣어줘야 하지 ?????
 Init 단계에서 InputKey와 Bind ? - 블루프린트도 아니고 그냥 클래스를 에디터에서 어떻게 만져줄 수 있는지 모르겠네
 스펠을 사용시 자원 소모값을 비교, CCController에서 Silent 상태일 경우 등을 판단하여 스킬 사용 on/off 관리
 대충 이런걸 정보를 넘겨주면 알아서 판단해서 하게끔
3. 계수도 Get Set 범위 정해주고 마찬가지로.. SpellController에다가 계수 넘김
SpellController
버튼에다가 미리 이벤트 등록
