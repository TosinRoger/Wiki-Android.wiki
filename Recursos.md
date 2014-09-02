### MINE Types

MINE Types são utilizados para abrir intent especificos, por exemplo, se for abrir uma imagem basta utilizar o seguinte código.

<pre>
Intent intent = new Intent();
		intent.setAction(Intent.ACTION_VIEW);
		Uri uri = Uri.parse("caminho_da_imagem_arquivo_ou_url");
		intent.setDataAndType(uri, "image/*");
		startActivity(intent);
</pre>


Para cada tipo de extensão há um MINE Type especifico. Segue link para lista com os MINE Types: http://www.freeformatter.com/mime-types-list.html#mime-types-list

### Manter a tela sempre ativa

<pre>
public class MainActivity extends Activity {
  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    getWindow().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON);
  }
</pre>