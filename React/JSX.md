## タグに条件によって属性を追加する 
```<th key={column.key} {...(column.key === "id" && {onClick: changeOrder})}>{column.label}</th> ```  
column.keyがidの場合に、onClickイベントを追加する 

## 条件によって属性に値を追加する 
```
<p className={`item ${completed ? "completed" : ""}`}> 
   completed   
</p> 
```
