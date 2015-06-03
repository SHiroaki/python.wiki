# checkioの答え
非ユニークな要素を取り出す  
`return [x for x in data if data.count(x) > 1]`
* countの意味  
指定の値を持つ要素がいくつ含まれるかを取得する  
  
## StephanとSophiaはセキュリティを忘れて何にでも単純なパスワードを使います。 パスワードのセキュリティ検査モジュールを開発してNikolaを助けます。 十分強いと考えられるパスワードは長さが10文字以上です。 少なくとも一つ以上の数字、一つ以上の大文字、一つの以上の小文字を含みます。 パスワードはASCIIの英文字または数字のみを含んでいます。  

return len(data) >= 10 and all(re.search(pat, data) for pat
                                   in (r'[a-z]', r'[A-Z]', r'[0-9]'))


