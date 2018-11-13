- [__FBFCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)

```c++
struct FStatus
{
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
}
```