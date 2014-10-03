## EditText
### Compactar texto

Quanto houver necessidade de compactar um texto para aparecer reticências. Adicione a seguinte tag no .xml
<pre>
     &lt;TextView
          android:id="@+id/textView"
          android:layout_width="fill_parent"
          android:layout_height="wrap_content"
          android:ellipsize="end"
          android:scrollHorizontally="true"
          android:singleLine="true"
          ......
          />
</pre>

### Ocultar o teclado do editText

Para ocultar o teclado de qualquer elemento da activity basta adicionar a seguinte tag no AndroidManifest.xml da activity

<pre>
android:windowSoftInputMode="stateHidden" 
</pre>