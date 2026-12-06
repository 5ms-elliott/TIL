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

## map 
配列の各要素に対して指定した処理を実行し、その結果を新しい配列として返す。元の配列は変更されない。  
```const newArray = array.map(callback);```  
*callbackは配列の各要素に対して実行される関数で、以下の３つの引数をとることが可能。  
第１引数： value / 現在の要素  
第２引数： index / 現在の要素のインデックス  
第３引数： array / 元の配列 
