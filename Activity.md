### Ocultar actionBar

<pre>
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
		
	this.requestWindowFeature(Window.FEATURE_NO_TITLE);
	setContentView(R.layout.yout_activity);
	...
}
</pre>