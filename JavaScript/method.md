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

## array.forEach(コールバック関数, オブジェクト) 
第２引数を指定することで、任意のオブジェクトをコールバック関数内の「this」として設定することが可能。  
（例： 
```
var priceLists = { 
    'バナナ': 100, 
    'リンゴ': 200, 
    'メロン': 400, 
    'ブドウ': 250 
} 

var lists = [ 'バナナ', 'ブドウ' ]; 
lists.forEach( function( value ) { 
    console.log( value + 'の価格は' + this[value] + '円です' ); 
}, priceLists )
```
