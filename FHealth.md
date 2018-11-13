- [__FBFCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)
- [__FStatus__](https://github.com/pknu-wap/UE4STAG/wiki/FStatus)

```c++
struct FHealth
{
 int Hp;
 int MaxHp;

 float GetHealth()
  {
     return Point;
  }
  void SetHelath(float InHealth)
  {
     Point = InPoint;
     FMath::Clamp(Point, 0, MaxPoint);
  }
}
```