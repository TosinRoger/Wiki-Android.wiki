## Parse dos dados das requisições da método asyncTask

### Bitmap
<pre>
InputStream in;
Bitmap bm = null;
try {
	in = connection.getInputStream();
	bm = BitmapFactory.decodeStream(in);
} catch (IOException e1) {
	// TODO Auto-generated catch block
	e1.printStackTrace();
}
</pre>

### String
<pre>
InputStream in;
String result = "";
try {
	in = connection.getInputStream();
	BufferedReader buffer = new BufferedReader(new InputStreamReader(in));
	String line = "";

	while ((line = buffer.readLine()) != null) {
		esult += line;
	}
} catch (IOException e) {
		// TODO Auto-generated catch block
		e.printStackTrace();
}
</pre>
