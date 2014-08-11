## Get
Exemplo do método get para requisitar uma imagem

public Bitmap requestImage(String image_url){
	InputStream in;
	Bitmap bm = null;
	URL url;
	HttpURLConnection connection;
	
	try {
		url = new URL(image_url);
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

## Post
Exemplo de post para enviar informações à parti de dados genericos

<pre>
public void postMethod(String url, GenericData data){
	String urlBase = params[0]
	HttpClient httpClient = new DefaultHttpClient();
	HttpPost httpPost = new HttpPost(urlBase);

	
	try{
		// create a list to store HTTP variables and their values
		List<NameValuePair> nameValuePairs = new ArrayList<NameValuePair>();
		
		// add an HTTP variable and value pair
		for (Entry<String, Object> dados : data.entrySet()) {
			nameValuePairs.add(new BasicNameValuePair(dados.getKey(), (String) dados.getValue()));
		}
		
		httpPost.setEntity(new UrlEncodedFormEntity(nameValuePairs));
		
		// send the variable and value, in other words post, to the URL
		HttpResponse response = httpClient.execute(httpPost);
		
	}catch (ClientProtocolException e) {
		// process execption
	} catch (IOException e) {
		// process execption
	}
}
</pre>