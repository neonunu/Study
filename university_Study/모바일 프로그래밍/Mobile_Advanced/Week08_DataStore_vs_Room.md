# Week08 DataStore와 Room

- **이어지는 수업 노트**: [Week12 Room 데이터베이스](../Week12_Room_Database.md), [Week13 ViewModel과 StateFlow](../Week13_ViewModel_StateFlow.md), [Advanced Week05 Compose 상태 관리](Week05_Compose_State.md)
- **예제 언어**: Kotlin (Android, Jetpack DataStore)
- **표기 규칙**: 결과는 모두 `예상 결과 (실행 전)`, 라이브러리 버전은 예시이므로 최신 버전 확인

---

## 1. 한눈에 보는 내용

| 구분 | DataStore (Preferences) | Room |
|---|---|---|
| 저장 형태 | 키-값 쌍 | 테이블 (행과 열) |
| 데이터 양 | 작음 (설정 몇 개) | 많음 (목록, 기록) |
| 조회 | 키로 하나씩 | SQL (`WHERE`, `ORDER BY`, 검색) |
| 읽기 | `Flow` | `Flow` 또는 `suspend` |
| 쓰기 | `suspend edit { }` | `suspend` DAO 함수 |
| 예 | 다크 모드, 정렬 기준, 마지막 로그인 아이디 | 학생 목록, 메모, 주문 내역 |

---

## 2. 저장 위치 고르기

> **쉬운 정의:** 값이 얼마나 오래 살아야 하는지, 얼마나 많고 복잡한지에 따라 저장 장소를 고름

| 저장소 | 리컴포지션 | 화면 회전 | 앱 종료 후 재시작 | 쓰임 |
|---|---|---|---|---|
| `remember` | 유지 | 사라짐 | 사라짐 | 펼침 여부 |
| `rememberSaveable` | 유지 | 유지 | 사라짐 | 입력 중인 글자 |
| ViewModel | 유지 | 유지 | 사라짐 | 화면 데이터 상태 (Week13 카운터) |
| DataStore | 유지 | 유지 | **유지** | 설정 값 |
| Room | 유지 | 유지 | **유지** | 여러 건의 구조화된 데이터 (Week12 학생) |

- DataStore·Room도 앱 삭제나 "저장공간 → 데이터 삭제" 시에는 사라짐
- **SharedPreferences**: DataStore 이전의 키-값 저장소, 메인 스레드에서 디스크를 읽을 수 있어 새 코드는 DataStore 권장

---

## 3. DataStore 사용법

### 3.1 설정

```kotlin
// build.gradle.kts (app) — 버전은 최신 확인
dependencies {
    implementation("androidx.datastore:datastore-preferences:1.1.1")
}
```

### 3.2 DataStore와 키 만들기

```kotlin
// 파일 최상단: 앱 전체에서 하나의 DataStore 인스턴스 (확장 프로퍼티 + 위임)
val Context.settingsDataStore: DataStore<Preferences> by preferencesDataStore(name = "settings")

object SettingsKeys {
    val DARK_MODE = booleanPreferencesKey("dark_mode")
    val SORT_ORDER = stringPreferencesKey("sort_order")
}
```

- **키 함수**: `booleanPreferencesKey`, `intPreferencesKey`, `stringPreferencesKey` 등 타입별로 따로
- `Context.settingsDataStore`는 [Advanced Week01](Week01_Kotlin_Lambda_Scope_Functions.md#4-확장-함수)의 확장 프로퍼티 문법

### 3.3 Repository

```kotlin
class SettingsRepository(private val context: Context) {

    // 읽기: 값이 바뀔 때마다 새 값을 emit하는 Flow
    val darkMode: Flow<Boolean> = context.settingsDataStore.data
        .map { prefs -> prefs[SettingsKeys.DARK_MODE] ?: false }   // 저장된 값이 없으면 false

    // 쓰기: suspend, 백그라운드에서 파일에 저장
    suspend fun setDarkMode(enabled: Boolean) {
        context.settingsDataStore.edit { prefs ->
            prefs[SettingsKeys.DARK_MODE] = enabled
        }
    }
}
```

### 3.4 ViewModel

```kotlin
class SettingsViewModel(private val repository: SettingsRepository) : ViewModel() {

    // Flow → StateFlow 변환 (Week14 init { collect } 방식의 짧은 형태)
    val darkMode: StateFlow<Boolean> = repository.darkMode
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), false)

    fun toggle(enabled: Boolean) {
        viewModelScope.launch { repository.setDarkMode(enabled) }
    }
}
```

- **`stateIn(스코프, 시작 방식, 초기값)`**: 차가운 `Flow`를 최신 값 하나를 기억하는 `StateFlow`로 바꿈
- **`WhileSubscribed(5000)`**: 화면이 수집을 멈춘 뒤 5초 동안은 유지 → 회전처럼 잠깐 끊기는 경우 다시 읽지 않음

**예상 결과 (실행 전)**

| 동작 | `darkMode` 값 | 이유 |
|---|---|---|
| 첫 실행 | `false` | 저장된 키가 없어 `?: false` |
| 스위치 켬 → `toggle(true)` | `true` | `edit` 완료 후 `data` Flow가 새 값 emit |
| 화면 회전 | `true` | ViewModel 유지 |
| 앱 완전 종료 후 재실행 | `true` | 파일(`settings.preferences_pb`)에 저장됨 |

---

## 4. Room과 비교한 코드 모양

| 단계 | DataStore | Room (Week12) |
|---|---|---|
| 정의 | `preferencesDataStore(name)` + 키 | `@Entity`, `@Dao`, `@Database` |
| 싱글턴 | 최상단 위임 프로퍼티 | `companion object` + `synchronized` |
| 읽기 | `dataStore.data.map { it[KEY] }` | `@Query("SELECT ...") fun getAll(): Flow<List<T>>` |
| 쓰기 | `dataStore.edit { it[KEY] = v }` | `@Insert suspend fun insert(t: T)` |

- 둘 다 읽기는 `Flow`, 쓰기는 `suspend` → ViewModel·Compose 연결 방식이 같음

---

## 5. 주의점

- **같은 파일에 DataStore 두 개 금지**: 같은 `name`으로 인스턴스를 여러 번 만들면 `IllegalStateException` → 파일 최상단 위임 프로퍼티 하나만 사용
- **큰 목록을 DataStore에 넣지 않기**: 키-값 하나를 바꿔도 파일 전체를 다시 씀, 검색·정렬 불가 → Room
- **비밀번호·토큰**: DataStore는 암호화하지 않음 → 민감한 값은 별도 암호화 고려
- **`edit`는 `suspend`**: 버튼 클릭에서 바로 호출 불가, `viewModelScope.launch` 안에서 호출

---

## 6. 핵심 정리

| 주제 | 기억할 것 |
|---|---|
| DataStore | 작은 키-값 설정, `Flow`로 읽고 `suspend edit`으로 씀 |
| Room | 여러 건의 구조화된 데이터, SQL 조회 |
| `stateIn` | Flow → StateFlow, `WhileSubscribed(5000)` |
| 수명 | `remember` < `rememberSaveable` < ViewModel(회전) < DataStore·Room(재시작) |
| SharedPreferences | 예전 방식, 새 코드는 DataStore |

---

## 확인 질문

다음 값은 각각 어디에 저장하는 것이 알맞을까?

1. 다크 모드 켜짐/꺼짐
2. 학생 500명 목록과 이름 검색
3. 입력창에 쓰는 중인 글자 (회전해도 유지)
4. 마지막으로 고른 정렬 기준 (앱을 다시 켜도 유지)

<details>
<summary>정답 보기</summary>

1. DataStore → 작은 설정 값, 재시작 후에도 유지
2. Room → 데이터가 많고 `WHERE name LIKE ...` 검색 필요
3. `rememberSaveable` → 화면 안의 임시 UI 상태
4. DataStore → 키 하나(`sort_order`)로 충분

</details>

---

- **이전**: [Week07 · Retrofit과 네트워크](Week07_Retrofit_Network.md)
- **전체 정리**: [모바일 프로그래밍 Week02~14 통합 정리](../Week02~14.md)
