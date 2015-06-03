# checkioの答え
非ユニークな要素を取り出す
return [x for x in data if data.count(x) > 1]
