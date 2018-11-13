
```c++
// 체력/최대 체력
FHealth Health;
// 공격력 계수
FIncrement AttackIncrement;
SpellController SpellCon;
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