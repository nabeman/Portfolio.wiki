以下のように定義したオブジェクトに対して  
link:{  
                github:"https://github.com/nabeman",  
                twitter:"https://twitter.com/takumicoins20"  
            }  
link_name=githubとして  
this.link.link_nameのようにするとundefinedになってしまう。  
原因はドット演算子でキー値の変数を使ったからだった。本来はブラケット演算子を使用しなければならない。  
これはthis.link[link_name]とするとundefinedにならない。

Object = {
  key : "value"
}  
key_val = "key"  
Object.key -> value  
Object.key_val -> undefined  
Object[key_val] -> value  
Object["key"] -> value  