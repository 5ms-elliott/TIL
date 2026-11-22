## Object.entries() 
引数に渡したオブジェクトの各プロパティを[key, value]のペアの配列で返す。 
（例： 
```
const obj = { 
  key01: 'value01', 
  key02: 'value02', 
};

const arr = Object.entries(obj); 
console.log(arr);
```
```
// [ 
//   ['key01', 'value01'], 
//   ['key02', 'value02'], 
// ]
```
