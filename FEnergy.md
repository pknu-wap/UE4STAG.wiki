- [__FBFPlayableCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFPlayableCharacter)
- [__FStatus__](https://github.com/pknu-wap/UE4STAG/wiki/FStatus)

```c++
#include "CoreMinimal.h"
#include "Engine.h"
#include "Math.h"
#include "Status.generated.h"
/**
 *
 */
USTRUCT()
struct FEnergy
{
 GENERATED_USTRUCT_BODY()
 int Energy;
 int MaxEnergy;
 int RecoveryEnergy;
 float CurrentRecoveryCycleTime; 
 float RecoveryCycleTime;

 float GetEnergy()
  {
     return Energy;
  }
  void SetEnergy(float InEnergy)
  {
     Energy = InEnergy;
     FMath::Clamp(Energy, 0, MaxEnergy);
  }
  // Tick 안의 DeltaTime을 매개변수로 받아옴
  void RecoverEnergy(float InDeltaTime)
  {   
     CurrentRecoveryCycleTime -= InDeltaTime;
     
     if(CurrentRecoveryCycleTime <= 0)
       {     
          Energy += RecoveryEnergy;
          CurrentRecoveryCycleTime = RecoveryCycleTime;
       }
  }
};
```