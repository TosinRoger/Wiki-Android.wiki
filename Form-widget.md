# ProgressBar

O progressBar horizontal pode ser personalizado, pode ter cores de fundo em gradiente e cores solidas, o barra também pode ter as mesmas caracteristicas, para isso adiciona-se um _layer-list_ na pasta drawable.
Para customizar o progressBar adiciona-se o custom_progress_bar.xml no style do progressBar do layout que desejar customizar. 

custom_progress_bar.xml
<pre>
&lt;?xml version="1.0" encoding="utf-8"?>

&lt;layer-list xmlns:android="http://schemas.android.com/apk/res/android" >

    &lt;!-- Define the background properties like color etc -->

    &lt;item android:id="@android:id/background">
    &lt;shape>
        &lt;corners android:radius="5dip" />
        &lt;gradient
                android:startColor="#9C9C9C"
                android:centerY="1.0"
                android:endColor="#9C9C9C"
                android:angle="/>
    &lt;/shape>
   &lt;/item>
&lt;!-- Define the progress properties like start color, end color etc -->
  &lt;item android:id="@android:id/progress">
    &lt;clip>
        &lt;shape>
            &lt;corners android:radius="5dip" />
            &lt;gradient
                android:startColor="#7AB42B"
                android:centerY="1.0"
                android:endColor="#7AB42B"
                android:angle="0"
            />
        &lt;/shape>

    &lt;/clip>

  &lt;/item>

 &lt;/layer-list>
</pre>
 