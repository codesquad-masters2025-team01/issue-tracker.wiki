@emotion/react 내부 컴포넌트(예: <Global>, <ThemeProvider>)는 React.createContext를 사용합니다.
그런데 이를 app/layout.tsx(Server Component) 안에서 바로 import‧사용하면 서버 렌더링 단계에서 createContext가 실행돼 버리고, Next JS가
“createContext는 클라이언트 컴포넌트에서만 됩니다”
라며 터뜨립니다.

	2.	“코드에 createContext가 없는데?”
직접 호출한 적이 없어도
import { Global } from '@emotion/react' 같은 코드가 있으면
→ @emotion/react 내부에서 createContext를 씁니다