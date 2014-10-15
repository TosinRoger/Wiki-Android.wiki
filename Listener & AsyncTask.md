## AsyncTask

O asyncTask pemite fazer requisições na internet de forma assíncrona. O asyncTask recebe a view que receberá a atualização requisitada.
No exemplo é retornado uma imagem.

<pre>
class RequestTask extends AsyncTask &lt;String, Object, String>{
		
	    private ImageView imageView;
		
	    public RequestTask(ImageView imageView) {
		this.imageView = imageView;
		super();
	    }
	    @Override
	    protected Bitmap doInBackground(String... uri) {
	        //aqui vai a requisição pretendida, get, post, put, ...

		InputStream in;
		Bitmap bm = null;
		URL url;
		HttpURLConnection connection;
		
		try {
			url = new URL(uri[0]);
			connection = (HttpURLConnection) url.openConnection();
			connection.setDoInput(true);
			connection.connect();
			
			in = connection.getInputStream();
			bm = BitmapFactory.decodeStream(in);
			
			
		} catch (MalformedURLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

		return bm;
	    }

	    @Override
	    protected void onPostExecute(Bitmap result) {
	        super.onPostExecute(result);
	        //Aqui vai o código a ser executado quando a requisição terminar

	        imageView.setImageBitmap(result);
	    }
}
</pre>

O problema que surgue na utilização do AsyncTask é que sempre é necessário para o a view para ser atualilzado. 
Caso esteja utilizando um objetodo model e não seja necessário atualizar a view é necessário implementar um listener. E no onPostExecute chamar o listener.

<pre>
class RequestTask extends AsyncTask &lt;String, String, Bitmap> {
		
	//variáveis
	private asyncTaskLoaderListener listener;

	public RequestTask() {
		super();
	}

	public interface asyncTaskLoaderListener {
	    void onAsyncTaskDownloaded(Object object);
	}


	 @Override
	    protected String doInBackground(String... uri) {
	        //aqui vai a requisição pretendida, get, post, put, ...
	        return result;
	 }

	  @Override
	  protected void onPostExecute(String result) {
	        super.onPostExecute(result);
	        //Aqui vai o código a ser executado quando a requisição terminar


	        listener.onAsyncTaskDownloaded("OBJETO_A_SER_RETORNADO");
	  }
}
</pre>

Onde é feita a requisição do AsyncTask é implementado o listener.

<pre>
public class However{


	private void downloadImage(){
	....

	RequestTask request;
	request = new RequestTask(new RequestTask.asyncTaskLoaderListener() {

		@Override
		public void onAsyncTaskDownloaded(Object object) {
			//aqui vai o vai o código quando a requisição terminar
			imageView.setImageBitmap(result);
		}							
	}, isIcon, null);

	request.execute(url);
	....

	}

}
</pre>