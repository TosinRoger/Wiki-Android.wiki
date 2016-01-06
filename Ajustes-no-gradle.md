## Duplicidade em libs

Caso adicione varias libs é possível que algumas delas implementem outras libs, com isso surgirá um problema de duplicidade de libs. Para resolver isso basta adicionar um exclude em uma lib que tenha essa duplicidade.

Exemplo:
Ao adicionar o parse e o facebook gera uma duplicidade entre a lib bolts-android que é implementado pelas duas libs, para corrigir isso foi excluido a duplicidade da lib do facebook.

<pre>
compile 'com.parse:parse-android:1.+'
compile ('com.facebook.android:facebook-android-sdk:4.8.2'){
        exclude module: 'bolts-android'
    }
</pre>

