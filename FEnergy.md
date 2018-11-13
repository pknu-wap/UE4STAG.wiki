- [__FBFCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)
- [__FStatus__](https://github.com/pknu-wap/UE4STAG/wiki/FStatus)

```c++
struct FEnergy
{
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
  void RecoverEnergy(float DeltaTime)
  {   
     CurrentRecoveryCycleTime -= DeltaTime;
     
     if(CurrentRecoveryCycleTime <= 0)
       {     
          Energy += RecoveryEnergy;
          CurrentRecoveryCycleTime = RecoveryCycleTime;
       }
  }
}
```