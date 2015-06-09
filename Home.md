# checkioの答え
非ユニークな要素を取り出す  
`return [x for x in data if data.count(x) > 1]`
* countの意味  
指定の値を持つ要素がいくつ含まれるかを取得する  
  
パスワードは長さが10文字以上。 少なくとも一つ以上の数字、一つ以上の大文字、一つの以上の小文字を含む。　　
`return len(data) >= 10 and all(re.search(pat, data) for pat
                                   in (r'[a-z]', r'[A-Z]', r'[0-9]'))`


最も求められている文字を検査している最中、大文字と小文字は区別しません。 つまり、検索の目的については"A" == "a"ということです。 記号、数字、空白は数えないことに注意してください。文字だけです　　
`    new_text = ""

    for c in text.lower():



        if c.isalpha():

            new_text += c

    return max(sorted(set(new_text)), key=new_text.count)

`  
入力した数値を英語に直す
`HUNDRED = [num + " hundred" for num in FIRST_TEN]

def checkio(number):

    words = []

    if number > 99:

        place, number = divmod(number, 100)

        words.append(HUNDRED[place-1])

    if number > 19:
  
リストから偶数番目とか出すときはスライスを有効に使おう

        place, number = divmod(number, 10)

        words.append(OTHER_TENS[place-2])

    if number > 9:

        words.append(SECOND_TEN[number-10])

        number = 0

    if number > 0:

        words.append(FIRST_TEN[number-1])

    return " ".join(words)

`

  
グラフ上でつながっているかどうかしらべる  
`

def check_connection(n, A, B):

    visited = set()

    toVisit = {A}

    while toVisit:

        current = toVisit.pop()

        visited |= {current}

        for l in n:

            a,b = l.split('-')

            if b == current: a,b = b,a

            if a == current and b not in visited:

                if b == B:

                    return True

                toVisit |= {b}

    return False

`

* リストから偶数番目とかを取り出すときはスライスを有効に使う  
* 簡単な文字列の検索はinでできる  

* 文字列が３つ以上つながっていたらTrueを返す　
　
`    succ = 0

    for word in words.split():

        succ = (succ + 1)*word.isalpha()

        if succ == 3: return True

    else: return False
`  

正規表現で置換subするときは置換文字列に関数を与えると複数のマッチにも対応できる