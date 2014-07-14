## EditText
### Compactar texto

Quanto houver necessidade de compactar um texto para aparecer reticências. Adicione a seguinte tag no .xml


<pre>
 

     <TextView
          android:id="@+id/textView"
          android:layout_width="fill_parent"
          android:layout_height="wrap_content"
          android:ellipsize="end"
          android:scrollHorizontally="true"
          android:singleLine="true"
          ......
          />
</pre>