# ProgressBar

O progressBar horizontal pode ser personalizado, pode ter cores de fundo em gradiente e cores solidas, o barra também pode ter as mesmas caracteristicas, para isso adiciona-se um _layer-list_ na pasta drawable.
Para customizar o progressBar adiciona-se o custom_progress_bar.xml no style do progressBar do layout que desejar customizar. 

custom_progress_bar.xml

`<?xml version="1.0" encoding="utf-8"?>`

`<layer-list xmlns:android="http://schemas.android.com/apk/res/android" >`

    `<!-- Define the background properties like color etc -->`

    <item android:id="@android:id/background">
    <shape>
        <corners android:radius="5dip" />
        <gradient
                android:startColor="#9C9C9C"
                android:centerY="1.0"
                android:endColor="#9C9C9C"
                android:angle="/>
    </shape>
   </item>
<!-- Define the progress properties like start color, end color etc -->
  <item android:id="@android:id/progress">
    <clip>
        <shape>
            <corners android:radius="5dip" />
            <gradient
                android:startColor="#7AB42B"
                android:centerY="1.0"
                android:endColor="#7AB42B"
                android:angle="0"
            />
        </shape>

    </clip>

  </item>

 `</layer-list>`
 