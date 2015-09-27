# Ocultando a barra de notificação

Esses métodos fazem com que a tela fique em fullscreem, ocultando a barra de notificações e a barra inferior. 
* mDecorView serve par refenrênciar a activity como um todo, afim de saber o estado view no app;
* O GestureDetector fazer com que quando deslizado para baixo o menu apareça;
* O controlsView é uma referencia do Layout, quando esse layout é pressionado a barra de notificações alterna entre oculto e visível;
* O INITIAL_HIDE_DELAY é o tempo que deseja que o menu fique visível;

NOTA:
Alternando entre View.SYSTEM_UI_FLAG_IMMERSIVE e View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY no método hideSystemUI() será possível apresentar a barra de 2 maneiras:
View.SYSTEM_UI_FLAG_IMMERSIVE - mostra a barra por completo, como se não houvesse o modo fullscreen
View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY - monstra barra translucida em cima da aplicação.

Na activity adicione o seguinte código:

<pre>
	private View mDecorView;
	 
	private static final int INITIAL_HIDE_DELAY = 300;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ...
        mDecorView = getWindow().getDecorView();
        
        if(Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT)
        	this.confFullScreen();
        ...
    }
  @Override
  public void onWindowFocusChanged(boolean hasFocus) {
      super.onWindowFocusChanged(hasFocus);

      // When the window loses focus (e.g. the action overflow is shown),
      // cancel any pending hide action. When the window gains focus,
      // hide the system UI.
      if(Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT){
	        if (hasFocus) {
	            delayedHide(INITIAL_HIDE_DELAY);
	        } else {
	            mHideHandler.removeMessages(0);
	        }
      }
  }

	private void confFullScreen(){
		 // aqui vai o id do layout base da activity que terá o immersive (geralmente um linear)
		 final View controlsView = findViewById(R.id.MainActivityFullscreen_content_controls);
	        
	        controlsView.setClickable(true);
	        final GestureDetector clickDetector = new GestureDetector(this,
	                new GestureDetector.SimpleOnGestureListener() {
	                    @Override
	                    public boolean onSingleTapUp(MotionEvent e) {
	                        boolean visible = (mDecorView.getSystemUiVisibility()
	                                & View.SYSTEM_UI_FLAG_HIDE_NAVIGATION) == 0;
	                        if (visible) {
	                            hideSystemUI();
	                        } else {
	                            showSystemUI();
	                        }
	                        return true;
	                    }
	                });
	        
	        controlsView.setOnTouchListener(new View.OnTouchListener() {
	            @Override
	            public boolean onTouch(View view, MotionEvent motionEvent) {
	                return clickDetector.onTouchEvent(motionEvent);
	            }
	        });
	        
	        showSystemUI();
	}
	
	// This snippet hides the system bars.
	private void hideSystemUI() {
	    // Set the IMMERSIVE flag.
	    // Set the content to appear under the system bars so that the content
	    // doesn't resize when the system bars hide and show.
	    mDecorView.setSystemUiVisibility(
	            View.SYSTEM_UI_FLAG_LAYOUT_STABLE
	            | View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
	            | View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
	            | View.SYSTEM_UI_FLAG_HIDE_NAVIGATION // hide nav bar
	            | View.SYSTEM_UI_FLAG_FULLSCREEN // hide status bar
	            | View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY);
	}

	// This snippet shows the system bars. It does this by removing all the flags
	// except for the ones that make the content appear under the system bars.
	private void showSystemUI() {
	    mDecorView.setSystemUiVisibility(
	            View.SYSTEM_UI_FLAG_LAYOUT_STABLE
	            | View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
	            | View.SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN);
	}
	
	private final Handler mHideHandler = new Handler() {
        @Override
        public void handleMessage(Message msg) {
            hideSystemUI();
        }
    };

    private void delayedHide(int delayMillis) {
        mHideHandler.removeMessages(0);
        mHideHandler.sendEmptyMessageDelayed(0, delayMillis);
    }

</pre>