- [__FBFCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)

C++로 작성할 예정이였으나
구조체로 만들기엔 변수가 몇 가지 없고 UI 변수가 많아서 통합
FStatus -> S_Status 구조체

int CurrentValue;
int MaxValue;
bool bHasRegen;
리잰 속도
StatusBar 업데이트 시간
StatusBar Lerp
등등

체력, 방어력, 기력 모두
같은 구조체에 같은 Widget 사용할 예정