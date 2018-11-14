[__FBFCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)의 챕터 파트

## <a name="FIncrement"></a> FIncrement
__FBFCharacter__
- [__FIncrement__](#FIncrement)

계수를 관리하기 위한 구조체

```C++
#pragma once

#include "CoreMinimal.h"
#include "Math.h"
#include "Increment.generated.h"
USTRUCT()
struct FIncrement
{
  GENERATED_USTRUCT_BODY()
  float Point;
  float MaxPoint;

  float GetPoint()
  {
     return (100+Point)/100;
  }
  void SetPoint(float InPoint)
  {
     Point = InPoint;
     FMath::Clamp(Point, 0, MaxPoint);
  }
};
```