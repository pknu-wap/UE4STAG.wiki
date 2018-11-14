

#pragma once

#include "BaseSpell.generated.h"

UCLASS(abstract)
class TESTGAME_API UBaseSpell : public UObject
{
	GENERATED_UCLASS_BODY()
public:
	UFUNCTION()
		void SpellPressed();
	UFUNCTION()
		void SpellReleased();
	UPROPERTY()
		float chargeTime;
	UPROPERTY()
		int cost;
};