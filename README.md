# React 기반 오브젝트 상태 관리 및 복원 포트폴리오

## 🔗 이 프로젝트의 위치

게임 클라이언트에서 백엔드로 옮기려고 2024년 6월부터 2025년 10월까지 백엔드와 프론트엔드를 독학하던 시기의 결과물입니다.

Unity 에디터의 인스펙터처럼 오브젝트에 컴포넌트를 붙이고, 값을 바꾸고, 그 상태를 저장했다가 그대로 되살리는 화면을 React 로 만들었습니다. 게임 클라이언트에서 늘 다루던 "상태가 어긋나는 문제"를 화면 상태 관리에서 다시 풀어 본 실험입니다.

전체 포트폴리오는 [overview](https://github.com/1985jwlee/overview) 에서 볼 수 있습니다.

---

## 📋 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [프로젝트 목적](#2-프로젝트-목적)
3. [기술 스택](#3-기술-스택)
4. [애플리케이션 구조 개요](#4-애플리케이션-구조-개요)
5. [핵심 구현 내용](#5-핵심-구현-내용)
6. [설계 관점에서의 핵심 판단](#6-설계-관점에서의-핵심-판단)
7. [의도적으로 하지 않은 것들](#7-의도적으로-하지-않은-것들)
8. [실행 방법](#8-실행-방법)
9. [한 줄 요약](#9-한-줄-요약)

---

## 1. 프로젝트 개요

본 프로젝트는 **React를 이용해 동적 오브젝트(Object)의 생성·삭제·설정 변경과 상태 저장/복원을 구현한 UI 실험 포트폴리오**이다.  
사용자는 화면 상에서 오브젝트를 추가하고 제거하며, 각 오브젝트의 설정값을 변경한 뒤  
해당 상태를 저장하고 다시 불러와 **동일한 상태의 화면을 복원**할 수 있다.

이 프로젝트의 목적은 UI 구현 자체가 아니라,

- 오브젝트 단위 상태 모델링
- 단일 상태 원천(Single Source of Truth)
- 상태 변경 → UI 재구성의 단방향 흐름
- 저장 가능한 형태의 상태 직렬화
- 복원 시 UI와 데이터 상태의 일관성 유지

를 **React 애플리케이션 구조 안에서 명확하게 보여주는 것**이다.

---

## 2. 프로젝트 목적

- React를 활용한 **동적 오브젝트 관리 UI 구성**
- 오브젝트별 설정값을 상태로 모델링하는 구조 설계
- 현재 상태를 저장 가능한 데이터(JSON) 형태로 변환
- 저장된 상태를 다시 불러와 **동일한 UI 상태로 복원**

본 프로젝트는 시각적 완성도나 복잡한 UX를 목표로 하지 않는다.  
**"UI를 하나의 상태 기반 시스템으로 다루는 사고 방식"**을 검증하기 위한 범위로 의도적으로 제한하였다.

---

## 3. 기술 스택

- **React 19**
- **TypeScript**
- **Zustand** (상태 관리)
- **Vite**
- **Tailwind CSS**

> Redux 등 대규모 상태 관리 도구는 사용하지 않았다.  
> 상태 규모와 문제의 크기에 맞춰 **가볍고 명확한 상태 관리 방식**을 선택했다.

---

## 4. 애플리케이션 구조 개요

본 프로젝트는 Inspector / Editor 패턴을 기반으로 구성되어 있다.

```
App
 ├─ InspectorActions        // 상태 저장/불러오기
 ├─ ComponentList           // 컴포넌트 목록 & 추가/삭제
 ├─ ComponentEditor         // 선택된 컴포넌트 설정값 편집
 ├─ ComponentPreview        // 현재 상태 시각화
 └─ SnapshotManager         // 스냅샷 관리
```

모든 상태는 전역 상태 스토어(Zustand)에 집중되어 있으며,  
각 컴포넌트는 상태를 직접 소유하지 않고 **표현과 입력 역할만 담당**한다.

## 📐 State Management Architecture

```mermaid
graph TB
    subgraph "User Interface"
        Actions[InspectorActions<br/>Add/Delete Objects]
        CompList[ComponentList<br/>Object List]
        CompEditor[ComponentEditor<br/>Settings Editor]
        CompPreview[ComponentPreview<br/>Visual Preview]
        SnapshotMgr[SnapshotManager<br/>Save/Load]
    end
    
    subgraph "State Management - Zustand"
        Store[Global State Store]
        
        subgraph "State Structure"
            Objects[Objects Array<br/>id, settings]
            Selected[Selected Object ID]
            Settings[Object Settings<br/>per object]
        end
    end
    
    subgraph "State Operations"
        AddObj[Add Object<br/>+ Generate ID]
        DelObj[Delete Object<br/>+ Clean State]
        UpdateSet[Update Settings<br/>+ Validate]
        Select[Select Object]
    end
    
    subgraph "Snapshot System"
        Serialize[Serialize State<br/>→ JSON]
        Deserialize[Deserialize JSON<br/>→ State]
        Storage[(JSON File<br/>Export / Import)]
    end
    
    Actions -->|Dispatch Action| AddObj
    Actions -->|Dispatch Action| DelObj
    
    CompList -->|Click| Select
    CompEditor -->|Change| UpdateSet
    
    AddObj --> Store
    DelObj --> Store
    UpdateSet --> Store
    Select --> Store
    
    Store --> Objects
    Store --> Selected
    Store --> Settings
    
    Objects -.->|Subscribe| CompList
    Selected -.->|Subscribe| CompEditor
    Settings -.->|Subscribe| CompEditor
    Objects -.->|Subscribe| CompPreview
    
    SnapshotMgr -->|Save| Serialize
    SnapshotMgr -->|Load| Deserialize
    
    Serialize --> Storage
    Storage --> Deserialize
    
    Deserialize --> Store
    
    style Store fill:#4a90e2
    style Serialize fill:#f39c12
    style CompEditor fill:#2ecc71
```

### 상태 흐름

- **Action** → **Store** → **View** (단방향)
- **Snapshot**: State ↔ JSON 직렬화
- **Subscribe**: 상태 변경 시 자동 렌더링



---

## 5. 핵심 구현 내용

### 5.1 컴포넌트 추가 / 삭제

- 사용자 액션에 따라 컴포넌트를 동적으로 생성 및 제거
- 각 컴포넌트는 고유 ID와 필드값을 보유
- 삭제 시 상태 불일치나 잔존 데이터가 발생하지 않도록 설계

<details>
<summary><b>구현 코드 보기</b></summary>
    
```typescript
// stores/inspectorStore.ts
addComponent: (type, fields) =>
  set((state) => ({
    gameObject: {
      ...state.gameObject,
      components: [
        ...state.gameObject.components,
        { id: uuidv4(), type, fields },
      ],
    },
  })),

removeComponent: (id) =>
  set((state) => ({
    gameObject: {
      ...state.gameObject,
      components: state.gameObject.components.filter((c) => c.id !== id),
    },
  })),
```

</details>

---

### 5.2 오브젝트 설정값 관리

- 선택된 컴포넌트의 필드값을 Editor UI에서 수정
- 설정 변경은 즉시 전역 상태에 반영
- UI는 항상 상태의 결과로만 렌더링됨

<details>
<summary><b>구현 코드 보기</b></summary>
    
```typescript
updateField: (componentId, fieldName, newValue) =>
  set((state) => ({
    gameObject: {
      ...state.gameObject,
      components: state.gameObject.components.map((c) =>
        c.id === componentId
          ? {
              ...c,
              fields: c.fields.map((f) =>
                f.name === fieldName ? { ...f, value: newValue } : f
              ),
            }
          : c
      ),
    },
  })),
```

</details>

---

### 5.3 상태 저장 (JSON Export)

- 현재 모든 컴포넌트 상태를 하나의 구조로 정리
- JSON 직렬화가 가능한 형태로 저장
- UI 상태가 아닌 **순수 데이터 상태만 저장**

<details>
<summary><b>구현 코드 보기</b></summary>
```typescript
const handleSave = () => {
  const json = JSON.stringify(gameObject, null, 2)
  const blob = new Blob([json], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'gameObject.json'
  a.click()
  URL.revokeObjectURL(url)
}
```

</details>

---

### 5.4 상태 불러오기 및 복원

- 저장된 데이터를 다시 상태 스토어에 주입
- 컴포넌트 목록, 필드값, 선택 상태가 모두 동일하게 복원
- 데이터 상태와 UI 상태의 불일치가 발생하지 않도록 구성

> 이 구조는 백엔드 시스템에서의 **스냅샷 복구 개념을 UI 상태 관리로 축소 적용한 예제**에 해당한다.

<details>
<summary><b>구현 코드 보기</b></summary>
```typescript
const handleLoad = (e: React.ChangeEvent<HTMLInputElement>) => {
  const file = e.target.files?.[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = (event) => {
    try {
      const parsed = JSON.parse(event.target?.result as string)
      setGameObject(parsed)
    } catch (err) {
      alert('잘못된 JSON 형식입니다.')
    }
  }
  reader.readAsText(file)
}
```

</details>

---

### 5.5 스냅샷 관리

- 여러 상태를 이름을 붙여 저장
- 저장된 스냅샷 목록에서 선택하여 즉시 복원

<details>
<summary><b>구현 코드 보기</b></summary>
    
```typescript
const saveSnapshot = () => {
  if (!snapshotName.trim()) return
  setSnapshots([...snapshots, {
    name: snapshotName.trim(),
    data: gameObject
  }])
  setSnapshotName('')
}

const loadSnapshot = (data: any) => {
  setGameObject(data)
}
```

</details>

---

## 6. 설계 관점에서의 핵심 판단

- **UI는 상태의 결과물이다**
- **컴포넌트 추가/삭제는 이벤트이며, 상태 변경으로만 표현한다**
- **모든 상태는 단일 원천에서 관리한다**
- **저장과 복원은 데이터 문제이지 UI 문제가 아니다**

이 프로젝트는 React를 화면 기술로 다루기보다는,  
**상태 기반 시스템을 표현하는 도구로 사용한 사례**이다.

---

## 7. 의도적으로 하지 않은 것들

- 복잡한 애니메이션 및 시각 효과 ❌
- 과도한 UI 프레임워크 도입 ❌
- 프론트엔드 단독 아키텍처 과시 ❌

본 프로젝트는 프론트엔드 전문성을 증명하기 위한 것이 아니라,  
**상태 모델링과 복원 문제를 UI 레벨에서 다룰 수 있음을 보여주는 보조 포트폴리오**다.

---

## 8. 실행 방법

```bash
npm install
npm run dev
```

브라우저에서 `http://localhost:5173` 접속

### 사용 흐름

1. **컴포넌트 추가**: 왼쪽 패널에서 "Add Component" 버튼 클릭
2. **필드 편집**: 가운데 패널에서 선택된 컴포넌트의 필드값 수정
3. **상태 확인**: 오른쪽 패널에서 현재 JSON 구조 확인
4. **저장**: "💾 저장" 버튼으로 JSON 파일로 내보내기
5. **불러오기**: "📥 불러오기"로 저장된 JSON 파일 복원
6. **스냅샷**: 이름을 붙여 여러 상태를 저장하고 전환

---

## 9. 한 줄 요약

> 이 프로젝트는 React로 만든 화면 예제가 아니라,  
> **오브젝트 상태를 추가·삭제·저장·복원하는 작은 상태 기반 시스템**이다.

---

## 📧 Contact

**Portfolio Overview**: [overview](https://github.com/1985jwlee/overview)  
**GitHub**: [@1985jwlee](https://github.com/1985jwlee)

---

**Last Updated**: 2026-12-18
