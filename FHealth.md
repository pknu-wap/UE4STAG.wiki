- [__FBFCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)
- [__FStatus__](https://github.com/pknu-wap/UE4STAG/wiki/FStatus)

```c++
#pragma once

#include "CoreMinimal.h"
#include "Engine.h"
#include "Math.h"
#include "Status.generated.h"
/**
 *
 */
USTRUCT(BlueprintType)
struct FHealth
{
	GENERATED_USTRUCT_BODY()
	int Health;
	int MaxHealth;

	float GetHealth()
	{
		return Health;
	}
	void SetHelath(float InHealth)
	{
		Health = InHealth;
		FMath::Clamp(Health, 0, MaxHealth);
	}
};
```