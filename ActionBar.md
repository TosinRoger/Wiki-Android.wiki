# ActionBar Android

## Custon ActionBar
Alguns exemplos para criar um ActionBar personalizado. No onCreate adicione um layout no actionBar e para colocar somente o layout personalizado adicione a tag ActionBar.DISPLAY_SHOW_CUSTOM no setDisplayOptions, se quiser adicionar tanto o display personalizado quando o standard display adicione a tag ActionBar.DISPLAY_SHOW_HOME. 


<pre>
	@Override
	protected void onCreate(Bundle savedInstanceState) {

		ActionBar actionBar = getActionBar();
		actionBar.setCustomView(R.layout.actionbar);
		...
		actionBar.setDisplayOptions(ActionBar.DISPLAY_SHOW_CUSTOM | ActionBar.DISPLAY_SHOW_CUSTOM);
</pre>


Outra forma de adicionar um custom layout e um standard layout é adicionando o método show;
<pre>
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		ActionBar actionBar = getActionBar();
		actionBar.show();
		...
	}
</pre>

### Custom background actionBar

Para alterar somente o background do actionbar basta criar um theme em "res/values/themes.xml"

<pre>
&lt;?xml version="1.0" encoding="utf-8"?>
&lt;resources>
    &lt;!-- the theme applied to the application or activity -->
    &lt;style name="CustomActionBarTheme"
           parent="@android:style/Theme.Holo.Light.DarkActionBar">
        &lt;item name="android:actionBarStyle">@style/MyActionBar</item>
    &lt;/style>

    &lt;!-- ActionBar styles -->
    &lt;style name="MyActionBar"
           &lt;parent="@android:style/Widget.Holo.Light.ActionBar.Solid.Inverse">
        &lt;item name="android:background">@drawable/actionbar_background</item>
    &lt;/style>
&lt;/resources>
</pre>
Em seguida é só adicionar o theme na applicação do manifest ou individualmente em cada activity
<pre>
&lt;application android:theme="@style/CustomActionBarTheme" ... />
</pre>

### ActionBar Translucido

Para tornar o actionbar translucido basta colocar os seguintes comandos na declaração da activity:

<pre>
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		// TODO Auto-generated method stub
		super.onCreate(savedInstanceState);
		getWindow().requestFeature(Window.FEATURE_ACTION_BAR_OVERLAY);
		setContentView(R.layout.activity);
		
		actionBar = getActionBar();	
		actionBar.setBackgroundDrawable(new ColorDrawable(Color.parseColor("#330000ff")));
		actionBar.setStackedBackgroundDrawable(new ColorDrawable(Color.parseColor("#55000000")));
		
		...
	}
</pre>

### Sobrepondo a activity

para sobrepor a activity basta adicionar a seguinte tag:

<pre>
&lt;item name="android:windowActionBarOverlay">true&lt;/item>
</pre>

como no exemplo

<pre>
&lt;?xml version="1.0" encoding="utf-8"?>
&lt;resources>
    &lt;!-- the theme applied to the application or activity -->
    &lt;style name="CustomActionBarTheme"
           parent="@android:style/Theme.Holo.Light.DarkActionBar">
        &lt;item name="android:actionBarStyle">@style/MyActionBar</item>
       &lt;item name="android:windowActionBarOverlay">true&lt;/item>
    &lt;/style>

    &lt;!-- ActionBar styles -->
    &lt;style name="MyActionBar"
           &lt;parent="@android:style/Widget.Holo.Light.ActionBar.Solid.Inverse">
        &lt;item name="android:background">@drawable/actionbar_background</item>
    &lt;/style>
&lt;/resources>
</pre>

Em seguida é só adicionar o theme na applicação do manifest ou individualmente em cada activity
<pre>
&lt;application android:theme="@style/CustomActionBarTheme" ... />
</pre>

## Ocultando o actionBar
Quando for necessário ocultar o actionBar utilize o comando  FEATURE_ACTION_BAR antes da do comando setContentView();

<pre>
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		requestWindowFeature(Window.FEATURE_NO_TITLE);
		setContentView(R.layout.activity_main);
		....
	}
</pre>

## Ativando o voltar do actionBar

Para ativar o voltar basta adicionar o seguinte código no inicio do onCreate:

<pre>
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		// TODO Auto-generated method stub
		super.onCreate(savedInstanceState);
		setContentView(R.layout.main_activity);
		
		getActionBar().setDisplayHomeAsUpEnabled(true);
		
		....
		
	}
</pre>

Para ativar o clique de voltar do actionBar é necessário implementar o seguinte método:

<pre>
	@Override
	public boolean onOptionsItemSelected(MenuItem item) {
	    // Handle action bar item clicks here. The action bar will
	    // automatically handle clicks on the Home/Up button, so long
	    // as you specify a parent activity in AndroidManifest.xml.
	    switch (item.getItemId()){
	        case android.R.id.home:
	            finish();
	            return true;
	        default:
	            return super.onOptionsItemSelected(item);
	    }
	}
</pre>
O método deve ser implementado na classe que conterá o botão de voltar. Lembrando que a classe deve extender de android.app.Activity