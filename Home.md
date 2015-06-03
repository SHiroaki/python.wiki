# checkioの答え
非ユニークな要素を取り出す  
`return [x for x in data if data.count(x) > 1]`
* countの意味  
指定の値を持つ要素がいくつ含まれるかを取得する  
  
パスワードは長さが10文字以上。 少なくとも一つ以上の数字、一つ以上の大文字、一つの以上の小文字を含む。　　
`return len(data) >= 10 and all(re.search(pat, data) for pat
                                   in (r'[a-z]', r'[A-Z]', r'[0-9]'))`


