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

## Ocultando o actionBar
Quando for necessário ocultar o actionBar utilize o comando  FEATURE_ACTION_BAR antes da do comando setContentView();

<pre>
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		requestWindowFeature(Window.FEATURE_NO_TITLE);
		setContentView(R.layout.activity_main);
		....
	}
</re>