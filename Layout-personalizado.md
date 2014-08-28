# Layout Personalizado

## Bordas arredondado

Uma técnica para tornar o layout mais bonito é colocar bordas arredondadas, para isso é necessário criar um _shape _com as configurações do layout na pasta _drawable_. Esse shape deve ser adicionado no layout desejado como background.

shape_background.xml

`<?xml version="1.0" encoding="utf-8"?>`
<shape xmlns:android="http://schemas.android.com/apk/res/android" >
   <pre> `<solid android:color="#ff363636" />`</pre>

    <stroke
        android:width="3dp"
        android:color="#363636" />

    <padding
        android:bottom="1dp"
        android:left="1dp"
        android:right="1dp"
        android:top="1dp" />

    <corners
        android:bottomLeftRadius="7dp"
        android:bottomRightRadius="7dp"
        android:topLeftRadius="7dp"
        android:topRightRadius="7dp" />
`</shape>`

