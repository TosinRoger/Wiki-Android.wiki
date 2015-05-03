Para trocar a imagem de um icon personalizado ao clica-lo. Será necessário criar 2 ou 3 imagens, uma será a imagem parada, outra será o ícone quando clicado e a terceira será da imagem quando selecionada.
Na pasta drawable adicione o seguinte código, exemplo chame-o de selector_image_button:

<pre>
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_pressed="true" android:drawable="@drawable/IMAGEM_PRECIONADA"/>
    <item android:state_pressed="false" android:drawable="@drawable/IMAGEM_NO_FOCO_OU_ORIGINAL"/>
    <item android:drawable="@drawable/IMAGEM_ORIGINAL"/>
</selector>
</pre>

Subistitua as imagem onde encontra-se IMAGEM_PRECIONADA, IMAGEM_NO_FOCO_OU_ORIGINAL e IMAGEM_ORIGINAL.

Onde deseja adicionar as imagens selecionáveis adicione uma referência ao selector.

<pre>
  <ImageButton
      android:layout_width="match_parent"
      android:layout_height="match_parent"
      android:id="@+id/imageButton"
      android:src="@drawable/remove_player"
      android:scaleType="fitCenter"
      android:background="#000000FF" />
</pre>