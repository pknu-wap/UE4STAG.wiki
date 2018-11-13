- 저장할 수 있는 모든 오브젝트에 사용
- OnSave에 각자의 저장 요소들을 구현하고
- 최종적으로 UI버튼을 누르면 모든 ISaveable을 구현하는 객체의 OnSave()를 실행
```c++
OnSave(SaveGame InSaveGameInstance)
```