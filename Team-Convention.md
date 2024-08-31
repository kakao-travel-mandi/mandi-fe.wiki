

# 🛠️ 팀 컨벤션

## 1. 코드 스타일

### 1.1 프리티어, ESLint 적용
- 프로젝트에 **Prettier**와 **ESLint**를 적용하여 코드 스타일을 통일합니다.

### 1.2 함수명, 변수명, 폴더명
- **함수명 및 변수명**: 카멜케이스(`camelCase`)를 사용합니다.
- **폴더 및 파일명**: 케밥케이스(`kebab-case`)를 사용합니다.
  - 예시: 
    ```tsx
    // page
    /user-profile
        /page.tsx
        /_component
            UserProfileList.tsx
            UserProfileList.module.scss
    ```

### 1.3 코드 구조
- **export 및 함수 선언**
  - 컴포넌트 선언 예시:
    ```tsx
     const Component = () => {
       }
      
     export default Component;
    ```
  - 함수 선언 예시:
    ```tsx
    export const handleInput = () => { 
        // 함수 내용
    }
    ```

- **파일 및 폴더 구조**
  - 기본적인 구조는 다음과 같습니다:
    ```
    page
    components
    utils
    hooks
    queries
    apis
    stores
    types
    constants
    styles
    public
    ```

- **컴포넌트 파일 내 변수명 및 순서**
  - `props`, `params` → `react hook` → `custom hook` → `react query` 순서로 정리합니다.
  - 함수 내 데이터 변형은 함수 끝에 배치합니다.
  - `useEffect`는 마지막에 배치하고, `return`문은 그 아래에 둡니다.
    ```tsx
    const Page = () => {
        props, params
        react hook
        custom hook
        react query

        const getMarginTop = (x) => {
            // 계산 로직
            return y
        }

        const handleCheckError = () => {
            if(
            // 에러 처리 로직
        }

        const handleToggle = () => { 
            // 데이터 변형 
        }

        useEffect(() => {
            // 효과 로직
        }, [])

        return <Child onClick={handleClick} />
    }
    ```

### 1.4 CSS 및 Sass
- **CSS 및 Sass** 파일은 컴포넌트와 같은 위치에 `.module.scss` 형식으로 배치합니다.
- CSS className은 [BEM 규칙](https://getbem.com/) 기반으로 작성합니다.

### 1.5 import 순서
- `import` 순서는 ESLint 규칙에 맞추어 정렬합니다.

### 1.6 API 함수명
- API 함수는 변수 어미에 API를 붙입니다. 
 - 예시: `getUsersAPI`

### 1.7 TypeScript
- **API Response**: `interface`를 사용합니다.
- **Component Props**: `interface`를 사용합니다.
- **기타 타입**: `type`을 사용합니다.

## 2. 브랜치 전략

- **prod**: 최종 릴리스 브랜치
- **dev**: 개발 중인 브랜치
- **feature 브랜치**: `feature/[기능명]` 형식으로 브랜치를 생성합니다. 
  - 예시: `feature/home`, `feature/my`

## 3. 커밋 컨벤션

- **커밋 메시지 스타일**:
  - 기능 추가: `feat: 새로운 기능 설명`
  - 버그 수정: `fix: 수정한 버그 설명`
  - 리팩토링: `refactor: 리팩토링 내용 설명`
  - 문서: `docs: 문서 설명`
  - 스타일: `style: 스타일 설명`

- **머지 기준**:
  - 최소 2명 이상의 리뷰어가 승인해야 머지 가능합니다.

## 4. 팀 작업 시간

- **정기 모임**: 매주 월, 수, 금 7시 30분
- **머지 시간**: 정기 모임 후에 진행합니다.
