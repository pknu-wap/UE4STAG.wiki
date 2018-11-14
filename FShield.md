- [__FBFEnemyCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFEnemyCharacter)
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
struct FShield
{
 GENERATED_USTRUCT_BODY()
 int Shield;
 int MaxShield;
 int RecoveryShield;
 float CurrentRecoveryCycleTime; 
 float RecoveryCycleTime;

 float GetShield()
 {
     return Shield;
 }
 void SetShield(float InShield)
 {
     Shield= InShield;
     FMath::Clamp(Shield, 0, MaxShield);
 }
  // Tick 안의 DeltaTime을 매개변수로 받아옴
 void RecoverShield(float InDeltaTime)
 {   
   CurrentRecoveryCycleTime -= InDeltaTime;
   
   if(CurrentRecoveryCycleTime <= 0)
     {     
        Shield += RecoveryShield;
        CurrentRecoveryCycleTime = RecoveryCycleTime;
     }
 }
}
```