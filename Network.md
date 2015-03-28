## Internet

Para verificar se o adaptador da internet está ativo, requisite o gerenciador de conectividade _ConnectivityManager_. Após obter o ConnectivityManager é necessário requisitar a conexão com a internet, com isso terá-se o _NetworkInfo_.
O NetworkInfo traz consigo infomações sobre a conexão com a internet como está conectada, conectando ou desconectada, o nome da rede a qual está conectada.
Por último é feita uma verificação se o NetworkInfo é nulo significa que os adaptadores de internet estão desativados, se for diferente de nulo poderemos verificar se esta conectado à uma rede.

<pre>
	 private static boolean verificaConexao(Context contexto){      
        
	    ConnectivityManager cm = (ConnectivityManager) contexto.getSystemService(Context.CONNECTIVITY_SERVICE);      	          
	    NetworkInfo netInfo = cm.getActiveNetworkInfo();//Crio o objeto netInfo que recebe as informacoes da NEtwork      
	    
	    if ( (netInfo != null) && (netInfo.isConnectedOrConnecting()) && (netInfo.isAvailable()) ) //Se o objeto for nulo ou nao tem conectividade retorna false      
	        return true;      
	    else      
	        return false;       
	 }
</pre>

Lembrar que é necessário adicionar as seguintes permissõs:

<pre>

&lt;uses-permission android:name="android.permission.INTERNET" />
&lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
</pre>

### Referência/
* http://developer.android.com/reference/android/net/NetworkInfo.html, Acessado em 18/06/2014