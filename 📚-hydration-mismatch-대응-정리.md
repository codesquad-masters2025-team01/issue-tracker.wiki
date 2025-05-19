### **🤔 고민 상황**

- Next.js App Router에서 layout.tsx에 `"use client"`를 설정했지만, SSR과 CSR 간에 hydration mismatch 에러가 발생함.

```ts
// src/app/layout.tsx
"use client";
export default function RootLayout({ children }) {
  return (
    <html lang="ko">
      <body>
        {children}
      </body>
    </html>
  );
}
```

---

### 📌 문제 원인 분석

에러메세지

```
Error: A tree hydrated but some attributes of the server rendered HTML didn't match the client properties...
...
<body
   cz-shortcut-listen="true"
   style={{}}
>
```

- 브라우저 확장 프로그램인 ColorZilla가 `<body>` 태그에 `cz-shortcut-listen="true"` 속성을 동적으로 추가  
- Emotion 또는 DevOverlay가 클라이언트에서 빈 `style={{}}`을 삽입  
- 이들 속성 차이로 인해 서버에서 넘어온 HTML과 클라이언트가 계산한 DOM이 일치하지 않음  

---

### 📦 에러 해결과 관련된 유용한 개념

- **Hydration**: SSR로 생성된 HTML을 React가 클라이언트에서 React 트리로 변환하는 과정  
- **SSR vs CSR 차이**: 서버 컴포넌트는 Node.js에서 순수 HTML, 클라이언트 컴포넌트는 브라우저에서 JS 기반 렌더링  
- **Dynamic 속성**: 브라우저 확장이나 런타임 모듈이 클라이언트에서만 삽입하는 속성  

---

### ✅ 해결 방법: 

- **ColorZilla 확장 기능 사용 중지**  
  1. 브라우저 확장 관리자에서 ColorZilla를 비활성화  
  2. 페이지 새로고침 후 `<body>`에 더 이상 `cz-shortcut-listen="true"` 속성이 붙지 않는지 확인  
  3. hydration mismatch 경고가 사라지면서 해결 완료  

<br/>
