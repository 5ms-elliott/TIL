## タグに条件によって属性を追加する 
```<th key={column.key} {...(column.key === "id" && {onClick: changeOrder})}>{column.label}</th> ```  
column.keyがidの場合に、onClickイベントを追加する 

## 条件によって属性に値を追加する 
```
<p className={`item ${completed ? "completed" : ""}`}> 
   completed   
</p> 
```

## フォールバック (fallback) 
コンポーネントやデータの読み込み中に一時的に表示する代替UI。 
```
import React, { Suspense } from "react"; 

// 遅延読み込みコンポーネント 
const LazyComponent = React.lazy(() => import("./MyComponent")); 

export default function App() { 
  return ( 
    <Suspense fallback={<div>Loading...</div>}> 
      <LazyComponent /> 
    </Suspense> 
  ); 
} 
```
※fallback には 任意の React ノード（JSX）が指定可能。  
　読み込み中は fallback が表示され、読み込み完了後に本来のコンポーネントが表示されます。 
