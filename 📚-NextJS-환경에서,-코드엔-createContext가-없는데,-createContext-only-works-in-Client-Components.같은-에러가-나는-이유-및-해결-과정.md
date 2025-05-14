## 📚 제목

### **🤔 고민 상황**

- 초기 세팅을 얼추 마무리하고 앱을 돌려봤는데, createContext only works in Client Components.같은 에러가 난다.

- "use client" 명시자를 달라고 하는데, 근데 내 코드엔 createContext가 없는데..?

---

### 📌 문제 원인 분석

에러메세지

  ```ts
  TypeError: createContext only works in Client Components. Add the "use client" directive at the top of the file to use it. Read more: 
  https://nextjs.org/docs/messages/context-in-server-component
      at eval (webpack-internal:///(rsc)/./node_modules/@emotion/react/dist/emotion-element-782f682d.development.esm.js:36:77)
      at <unknown> (rsc)/./node_modules/@emotion/react/dist/emotion-element-782f682d.development.esm.js 
  (/Users/sangyoonlee1231/Desktop/codeSquad/groupProject/issueTracker/issue-tracker-main/frontend/.next/server/vendor-chunks/@emotion.js:70:1)
      at ... (이하 생략)
  ```

- <strong>@emotion/react 내부 컴포넌트(예: \<Global\>, \<ThemeProvider\>)는 React.createContext를 사용한다고 한다.</strong>  
  그런데 이를 app/layout.tsx(Server Component) 안에서 바로 import해서 사용하면 서버 렌더링 단계에서 createContext가 실행돼 버리고,   
  Next JS가 “createContext는 클라이언트 컴포넌트에서만 됩니다”라며 에러를 터뜨린다.

-  “코드에 createContext가 없는데?” → 직접 호출한 적이 없어도  
  `import { Global } from '@emotion/react'` 같은 코드가 있으면    
  → @emotion/react 내부에서 createContext를 쓴다고 한다.

- 즉, NextJS와 Emotion을 같이 사용했을 때 발생할 수 있는 에러

<br/>

---

### 📦 에러 해결과 관련된 유용한 개념

## Emotion 렌더링 플로우 정리

> **목적**   
> *Emotion 사용 중 “createContext only works in Client Components” 오류가 왜 발생했는지* — 그리고 어떻게 해결·예방할 수 있는지를 이해하기 위한 심화 정리 문서입니다.

<br/>

### 0. TL;DR (3 줄 요약)

1. **스타일 선언 → 직렬화 → 해시 생성** 순으로 클래스명을 만든다.  
2. 실행 환경이 브라우저면 `insertRule`로 스타일을 DOM에 주입, SSR이면 서버에서 추출한 `<style data‑emotion>`을 HTML에 직접 실어 하이드레이션 시 재사용한다.  
3. `@emotion/react` 내부는 `createContext`를 사용하므로 **Server Component 안에서 직접 import 하면 오류**가 난다. → Provider 분리 또는 `'use client'` 지시어로 해결.

<br/>

### 1. 코드 작성 단계 (Compile Time)

| 순서 | 동작 | 설명 |
|----|----|----|
| 1‑a | **`styled` / `css` 호출** | JSX나 TSX에서 템플릿 리터럴·객체 리터럴로 스타일 선언 |
| 1‑b | **Babel Plugin (선택)** |  `@emotion/babel-plugin` 이 있으면 정적 스타일을 미리 계산하고, 개발 모드에서 `label` 을 붙여 디버깅 편의 ↑ |

```tsx
/** JS 입력 */
const Box = styled.div`color: red;`;

/** Babel 출력 (의미만) */
const Box = styled('div', { target:'css-1a2b3c' })({ name:'Box', styles:'color:red;' });
```

<br/>

### 2. 런타임 직렬화 – 클래스명 해시 생성

1. `serializeStyles()`가 **스타일 객체 → 문자열**로 직렬화  
2. MD5 기반 해시로 `css‑xxxx` 클래스명 생성  
3. 동일 스타일은 `weak map cache`에 저장 → 중복 직렬화 방지

> **주의:** 렌더 함수 내부에서 새 스타일 객체를 만들면 매 렌더마다 해시가 새로 계산→ 성능 저하

<br/>

### 3. 클라이언트 스타일 삽입 (CSR)

| 모드 | API | 특징 |
|------|-----|------|
| dev | `style.appendChild(textNode)` | Source map 주입, 핫리로드 용이 |
| prod (Speedy) | `CSSStyleSheet.insertRule` | DOM Reflow 최소화, 성능 ↑ |

브라우저 로드 순서  
1. Emotion 캐시 초기화 → 이미 존재하는 `<style data‑emotion>` 스캔  
2. 새 스타일 필요시 위 API로 주입  
3. 컴포넌트 언마운트 시 스타일은 그대로 남아 재사용

<br/>

### 4. SSR 흐름

```txt
React Node (Render) ─▶ serializeStyles() ─▶ insertRule() (가상 sheet)
                                            │
                                     extractCriticalToChunks()
                                            ▼
        <style data‑emotion>  ← HTML 스트림에 inline
```

#### 4‑1. Server‑side 단계

* `@emotion/server/create-instance` 내 `extractCriticalToChunks(html)`  
  → HTML에서 참조된 클래스만 모아 critical CSS 추출  
* Next App Router는 **RSC 스트림** 중간에 자동으로 `<style data-emotion>`을 flush

#### 4‑2. 클라이언트 하이드레이션

1. HTML에 실린 `<style data-emotion>`을 첫 로드 캐시로 사용  
2. 동일 해시 발견 시 style 재삽입 스킵 → FOUT (깜빡임) 방지

<br/>

### 5. 캐시 재활용 패턴

```ts
import createCache from '@emotion/cache';
export const createEmotionCache = () => createCache({ key:'css', prepend:true });
```

* `<CacheProvider value={cache}>` 로 앱 최상단에서 한 번만 생성·공유  
* 서버/클라이언트 양쪽에서 **동일 `key`** 를 쓰면 해시 충돌 없는 무중단 하이드레이션

<br/>

### 6. “createContext only works in Client Components” 오류 해부

| 발생 원리 | 대응 패턴 |
|-----------|-----------|
| Server Component 안에서 `@emotion/react` 를 import → 내부 `createContext()` 실행되어 에러 | **Provider 분리 패턴** :<br>`StyledApp.tsx` 에 `'use client'` 선언 후 `ThemeProvider`, `GlobalStyles`, `CacheProvider` 를 묶고, `app/layout.tsx`(Server)에서 `<StyledApp>` 한 번만 감싼다. |

```tsx
// app/providers/StyledApp.tsx
'use client'
…
```

<br/>

### 7. CSR 성능 최적화 팁 요약

1. 정적 스타일은 컴포넌트 밖으로 빼라.  
2. `@emotion/babel-plugin` 으로 컴파일 타임 최적화.  
3. Provider 하나로 클라이언트 경계를 좁혀라.  
4. 동적/무거운 위젯은 `dynamic(()=>import…, {ssr:false})`.

<br/>

### 8. 참고 링크

* Emotion 공식 문서 <https://emotion.sh/docs/introduction>  
* Next.js App Router + Emotion 가이드 <https://nextjs.org/docs/app/building-your-application/styling/css-in-js#emotion>  
* 본 문서 내 코드는 2025‑05‑14 기준 Emotion v11, Next 14 환경에 맞춰 작성

<br/>

---

### ✅ 해결 방법 

GlobalStyle를 Client Component로 지정해주면 된다.

- `src/styles/global-styles.tsx` 파일의 맨 위에 'use client' 추가


<br/>


