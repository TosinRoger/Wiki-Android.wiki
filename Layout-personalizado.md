# Layout Personalizado

## Bordas arredondado

Uma técnica para tornar o layout mais bonito é colocar bordas arredondadas, para isso é necessário criar um _shape _com as configurações do layout na pasta _drawable_. Esse shape deve ser adicionado no layout desejado como background.

shape_background.xml

<pre>
&lt;?xml version="1.0" encoding="utf-8"?>
&lt;shape xmlns:android="http://schemas.android.com/apk/res/android" >
   &lt!;-- cor fundo -->
   &lt;solid android:color="#ff363636" />

    &lt!;-- cor borda -->
    &lt;stroke
        android:width="3dp"
        android:color="#363636" />

    &lt;padding
        android:bottom="1dp"
        android:left="1dp"
        android:right="1dp"
        android:top="1dp" />

    &lt;corners
        android:bottomLeftRadius="7dp"
        android:bottomRightRadius="7dp"
        android:topLeftRadius="7dp"
        android:topRightRadius="7dp" />
&lt;/shape>

</pre>