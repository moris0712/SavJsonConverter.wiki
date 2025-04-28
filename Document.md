# SavJsonConverter 기술 문서
#### ⚠️ 기술문서이므로 실제 코드와는 약간의 차이가 있음

## ✨ 프로젝트 개요
**UE Save 데이터와 JSON 파일 간의 직렬화 및 역직렬화 지원**

## 📚 사용 API
- Unreal Engine 모듈: `Json`, `JsonUtilities`

## 🛠 개발 배경
- 언리얼 엔진의 `.sav` 파일은 바이너리 형식으로 저장되어 있어 직접 수정하거나 디버깅하기 어려움
- 개발 및 QA 과정에서 세이브 파일을 쉽게 수정, 복원, 생성할 수 있는 기능 필요
- 이를 위해 Save ↔ JSON 변환 기능을 제공하는 플러그인 필요

## 🎯 개발 목적
- SaveGame 데이터를 직관적으로 확인 및 수정할 수 있도록 지원
- 런타임 `UObject` 인스턴스의 내부 데이터를 가시화하고, 구조를 이해하기 쉽게 표현
- 다양한 SaveGame 클래스를 유연하게 지원하는 범용 플러그인 구현

## 🔥 기술 핵심

### 1. FObjectAndNameAsStringProxyArchive
- `UObject` 인스턴스 데이터를 FName 기반으로 직렬화할 수 있도록 지원하는 구조체
- 내부적으로 `FArchive& operator<<` 오버라이드하여 `UObject::Serialize` 함수에서 사용



### 2. 직렬화 대상



| UObject 기반 클래스 Serialize 오버라이드 | Struct 기반 구조체 Operator<< 연산자 정의 |
|:---|:---|
| ![UObject](https://github.com/user-attachments/assets/4c2564fb-7149-4646-a04c-ea069503371b) | ![image](https://github.com/user-attachments/assets/98ba1650-6d18-4362-a56e-dacc48f484b2) |
| 런타임 시 메타데이터와 멤버변수 직렬화 | 컴파일 타임에 고정되는 타입으로, 멤버변수들만 직렬화 |

- `UObject::Serialize`는 기본적으로 메타데이터(ObjectFlags, ObjectName, Outer)만 기록하기 때문에, 추가 멤버변수를 저장하려면 별도 구현이 필요함.


## 💾 UObject 데이터 저장 방식
```cpp
// Object Serialize Struct
USTRUCT()
struct FObjectRecord
{
    GENERATED_BODY()

    UPROPERTY()
    UClass* ObjectClass;

    UPROPERTY()
    FString ObjectName;

    UPROPERTY()
    TArray<uint8> ObjectData;
};
```
1. `FObjectRecord` 구조체를 생성하여 `UObject`의 클래스 이름과 멤버 변수 데이터를 기록
2. `FMemoryWriter`를 사용해 `TArray<uint8>` 형식으로 바이트 데이터를 저장

### 🔄 UObject 직렬화 예시
```cpp
FObjectRecord UConvertToolsPropertyRuleBPLibrary::SerializeObjectRecord(UObject* Element)
{
    FObjectRecord ObjectRecord;
    ObjectRecord.ObjectClass = Element->GetClass();
    ObjectRecord.ObjectName = Element->GetName();

    FMemoryWriter MemoryWriter{ ObjectRecord.ObjectData, true };

    FConvertToolsGameArchive Ar{ MemoryWriter };
	Element->Serialize(Ar);
    
    return ObjectRecord;
}
```

| 멤버 변수 | 10진수 값 | 16진수 값 | 저장된 바이트 (리틀 엔디안) |
|:---|:---|:---|:---|
| `ItemCmsId` | 104000001 | 0x0632EA01 | [1, 234, 50, 6] |
| `ItemDBId` | 4673 | 0x1241 | [65, 18, 0, 0, 0, 0, 0, 0] |
| `ItemCount` | 99 | 0x63 | [99, 0, 0, 0] |
<img src="https://github.com/user-attachments/assets/4c10a82a-ac1f-4d24-83eb-e8dba097ea90" width="350" />
<img src="https://github.com/user-attachments/assets/57a62dff-794f-434b-9020-d91a77740bd1" width="350" />

> ※ `<<` 연산자를 통해 순차적으로 저장되므로, 멤버 변수 선언 순서나 `Serialize` 코드 순서를 바꾸면 저장되는 바이트 순서도 달라질 수 있음

### 🔙 UObject 역직렬화 예시
```cpp
UObject* UConvertToolsPropertyRuleBPLibrary::DeSerializeObjectRecord(const FObjectRecord& ObjectRecord)
{
    TArray<uint8> ObjectData = ObjectRecord.ObjectData;

    FMemoryReader MemReader{ ObjectData };
    UObject* CreatedObject = NewObject<UObject>(GetTransientPackage(), ObjectRecord.ObjectClass, FName(*ObjectRecord.ObjectName));

    FConvertToolsGameArchive Ar{ MemReader };
    CreatedObject->Serialize(Ar);

    return CreatedObject;
}
```

1. `ObjectClass` 정보를 통해 인스턴스를 생성
2. `FMemoryReader`를 사용하여 `ObjectData`에 저장된 바이트를 읽어 멤버 변수에 대입

> ※ 직렬화 시의 순서를 유지해야 하며, 순서가 변경되거나 구조가 달라지면 복원에 실패할 수 있다.

## 🔁 Sav ↔ JSON 변환 과정

### 1. Sav → JSON 변환
```cpp
TSharedPtr<FJsonObject> SConvertToolsEditorWindowMenu::ConvertSavToJson(USaveGame* SaveGame)
{
    const TSharedPtr<FJsonObject> JsonObject = MakeShareable(new FJsonObject());
    JsonObject->SetStringField(SaveGameClassField, SaveGame->GetClass()->GetName());

    const UClass* SaveGameClass = SaveGame->GetClass();
    for (TFieldIterator<FProperty> It(SaveGameClass); It; ++It)
    {
        FProperty* Property = *It;
        void* ValuePtr = Property->ContainerPtrToValuePtr<void>(SaveGame);

        TSharedPtr<FJsonValue> JsonValue = FJsonObjectConverter::UPropertyToJsonValue(Property, ValuePtr);
        JsonObject->SetField(Property->GetName(), JsonValue);
    }
    return JsonObject;
}
```
- `SaveGameClass` 필드를 JSON에 기록해 변환할 클래스를 지정
- `SaveGame` 인스턴스 `UPROPERTY`를 순회하여 해당 `Property`(필드) 와 `ValuePtr`(메모리 주소)에 저장된 값을 바탕으로 JSON 에 기록한다.
- 구조체 `FObjectRecord` 의 경우 `DeSerialize`로 실제 인스턴스를 생성한 뒤에 `JsonObject`로 기록한다. (예외처리)


### 2. JSON → SAV 변환
```cpp
USaveGame* SConvertToolsEditorWindowMenu::ConvertJsonToSav(const TSharedPtr<FJsonObject>& JsonObject)
{
    FString SaveGameClassName;
    if (!JsonObject->TryGetStringField(SaveGameClassField, SaveGameClassName)) return nullptr;
        
    // SaveGameClass 검증
    const UClass* SaveGameClass = FindObject<UClass>(ANY_PACKAGE, *SaveGameClassName);
    if (!SaveGameClass || !SaveGameClass->IsChildOf(USaveGame::StaticClass())) return nullptr;

    // SaveGame 객체 생성
    USaveGame* SaveGame = NewObject<USaveGame>(GetTransientPackage(), SaveGameClass);
    if (!SaveGame) return nullptr;
        
    // SaveGameClass 필드를 제외하고 나머지 필드 채우기
    for (const TTuple<FString, TSharedPtr<FJsonValue>>& Entry : JsonObject->Values)
    {
        if (Entry.Key == SaveGameClassField) continue;

        FProperty* Property = SaveGame->GetClass()->FindPropertyByName(FName(*Entry.Key));
        void* ValuePtr = Property->ContainerPtrToValuePtr<void>(SaveGame);

        if (!FJsonObjectConverter::JsonValueToUProperty(Entry.Value, Property, ValuePtr))
        {
            // 변환 실패
            return nullptr;
        }
    }
    return SaveGame;
}
```
- `SaveGameClass` 필드를 가져와 해당 `SaveGameClass` 인스턴스 생성
- 생성된 `SaveGame` 인스턴스의 각 `UPROPERTY` 를 순회하여 `Json - Key` 에 맞는 해당 `Property`(필드) 와 `ValuePtr`(메모리 주소) 를 구한다.
- 해당 `ValuePtr` 메모리 주소에 직렬화한 `Json - Value` 를 채워넣는다.
- 마찬가지로 구조체 `FObjectRecord` 에 대해서 예외처리 필요

## ✅ 테스트 결과
- 기본 타입, 컨테이너, 구조체, `TArray<FObjectRecord>` 모두 정상 변환 확인

## ⚠️ 개선해야 할 점
- `UObject::Serialize` 함수 내부에 인스턴스 클래스를 기록하는 기능 구현 실패
- `SaveGameClass` 마다 필요한 데이터만 필터링하는 기능 부족
