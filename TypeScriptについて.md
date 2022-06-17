# 学習して共有したいことは以下に記載していく。

* TSDocの記述
<br>　　・ 変数、関数には /** */ で説明のコメントを記載すること。コメントしておくと変数、関数の参照元でマウスホバーした時に型や引数の情報が見れる。
<br> 例）
```javascript
type User = {
  /** ユーザーのID */
  id : number;
  /** ユーザー名 */
  name : string;
}
//@paramは引数という意味。ここでは関数コンポーネントのPropsにあたる
/**
*@param id - ユーザーのID
*@param name - ユーザー名
*/
export const User = ({
id,
name
}:User):JSX.Element{
/**
*@returns ユーザー情報の文字列(returnsは関数の戻り値）
*/ 
const getUser = () => {
  return `id: ${id} name: ${name} `;
}
 
return {
  <p>
    {}
  </p>
}
}
```
<br> TSDocの基礎的なものはこんな感じ