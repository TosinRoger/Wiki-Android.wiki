## Handler

Onde se deve fazer as atualização de algo adiciona-se a declaração do handler;

<pre>
private Handler handler = new Handler(){
		public void handleMessage(Message msg) {
			//aqui vai todo o código
		};
	};
</pre>

Deve-se passar o handler por parametro e quando finalizar o processo deve-se executar o seguinte código;

<pre>
	Message msg = new Message();
	msg.arg1 = 123;
	msg.arg2 = 456;
	msg.obj = new Pessoa();
	handler.sendMessage(msg);
</pre>