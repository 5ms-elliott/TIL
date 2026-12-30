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

## filter 
特定の条件を指定することによって、配列の中から該当するデータだけを抽出する。 
```
const sampleArray = [1, 2, 3, 4, 5]; 
const resultArray = sampleArray.filter(num => num % 2 === 0); 
console.log(resultArray); 
```

## reduce 
配列内の要素を１つの値にまとめる際に使用する。  
隣り合う要素に対して同時に関数を実行し、その演算結果を単一の値として取得する。 
```
const sampleArray = [1, 2, 3]; 
const result = sampleArray.reduce(function(num1, num2) { 
    console.log("num1：" + num1); 
    console.log("num2：" + num2); 
    return num1 + num2; 
}); 

console.log("合計：" + result) 
```
コールバック関数に指定可能な引数  
第1引数 … 処理中の要素の１つ前の要素か、１つ前のループで実行された関数結果、もしくは指定の初期値のいずれか  
第2引数 … 処理中の要素  
第3引数 … インデックス  
第4引数 … メソッドで処理している配列 

## Mapオブジェクト 
キーと値を１つのペアとして格納し、それぞれのペアを配列のようにまとめて管理するデータ構造。 
主に連想配列や辞書などと呼ばれるものと同じ構造で、データを管理する。 
```
const samlpeMap = new Map();　　　　　　　　　　　インスタンス生成 
samlpeMap.set("apple", 10);　　　　　　　　　　　　　setメソッドで要素を格納 

const samlpeMap = new Map([["apple", 10], ["orange", 15]]);　インスタンス生成時に初期値を指定する場合 

console.log("apple：" + samlpeMap.get("apple") + “個”);　　　　　getメソッドで格納した要素を取得 

console.log("orange：" + samlpeMap.get("orange") + “個”); 

console.log(samlpeMap.has("apple"));　　　　　　　対象のキーが存在するか事前に確認  

samlpeMap.delete("apple");　　　　　　　　　　　　　　　格納済みの要素を削除 
```

【ループ処理】 
・キーを取得する場合 
```
// keysメソッドを使用 
for (let key of map.keys()) { 
    // 処理内容 
} 
```

・値を取得する場合 
```
// valuesメソッドを使用 
for (let value of map.values()) { 
    // 処理内容 
} 
```

・どちらも取得する場合 
```
// オブジェクトの分割代入を使用 
for (let [key, value] of map) { 
    // 処理内容 
} 
```
