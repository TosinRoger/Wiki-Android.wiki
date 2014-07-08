### Adicionando um frameLayout in runtime

<pre>
View view = View.inflate(getApplicationContext(), R.layout.frame, null);
((FrameLayout) findViewById(R.id.frame1)).addView(view);
 
</pre>