[__FBFCharacter__](https://github.com/pknu-wap/UE4STAG/wiki/FBFCharacter)의 챕터 파트

## <a name="FIncrement"></a> FIncrement
__FBFCharacter__
- [__FIncrement__](#FIncrement)

계수를 관리하기 위한 구조체

```C++
struct FIncrement
{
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
}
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