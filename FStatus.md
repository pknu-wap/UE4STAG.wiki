- [__FBFCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)

- 가독성만 괜찮다면 Health, Energy, Shield 를 이것으로 통합해도 괜찮음...
```c++
#pragma once

#include "CoreMinimal.h"
#include "Engine.h"
#include "Math.h"
#include "Status.generated.h"

USTRUCT()
struct FStatus
{
 GENERATED_USTRUCT_BODY()
 int Point;
 int MaxPoint;
 int RecoveryPoint;
 float CurrentRecoveryCycleTime; 
 float RecoveryCycleTime;

 float GetPoint()
  {
     return Point;
  }
  void SetPoint(float InPoint)
  {
     Point = InPoint;
     FMath::Clamp(Point, 0, MaxPoint);
  }
  // Tick 안의 DeltaTime을 매개변수로 받아옴
  void RecoverPoint(float InDeltaTime)
  {   
     CurrentRecoveryCycleTime -= InDeltaTime;
     
     if(CurrentRecoveryCycleTime <= 0)
       {     
          Point += RecoveryEnergy;
          CurrentRecoveryCycleTime = RecoveryCycleTime;
       }
  }
};
```