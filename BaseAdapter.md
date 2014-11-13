# BaseAdapter

O base adapter serve para listar view na activity, essa instancia geralmente é utilizada para view personalizadas. A priori é feita a construção do método BaseAdapter e passando como referencia no construtor o contexto da activity que requisita o base adapter. Posteriormente é feita a adição do array de dados, utilizando um setter, por fim o base adapter é adicionado na ListView.

<pre>
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity);

		...

		ListView listView = (ListView) findViewById(R.id.listView);
		AdapterShow adapter = new AdapterShow(this);
		listView.setList(list);
		listView.setAdapter(adapter);

		....
	}
</pre>
## BaseAdapter com List utilizando ViewHolder

O novo padrão para baseAdapter é utilizar o ViewHolder.

<pre>
	@Override
	public View getView(int position, View convertView, ViewGroup parent) {
		ViewHolder viewHolder = new ViewHolder();
		
		//se o convertView estiver vazio seta com a view dejesa
		if(convertView == null){
			//o context é passado pelo construtor da classe
			LayoutInflater inflater = ((Activity) context).getLayoutInflater();
			convertView = inflater.inflate(R.layout.item_menu, parent, false);

			// salva o holder como uma view
			convertView.setTag(viewHolder);
		}
		//senão retorna a view
		else{
			viewHolder = (ViewHolder)convertView.getTag();
		}
		//recupera a informação a ser adicionada na view
		String text = list[position];
		if(text != null ){
			//adiciona os itens da view no viewHolder
			viewHolder.text = (TextView) convertView.findViewById(R.id.textView);
			//adiciona as informações nos campos do viewHolder
			viewHolder.text.setText(text);
			//adiciona o viewHolder na view que será retornada utilizando o convertView.setTag()
			convertView.setTag(viewHolder);
		}
		return convertView;
	}
	//classe que receberá todos os componentes da view 
	static class ViewHolder {
		TextView text;
		ImageView icon;
	}
</pre>



## BaseAdapter com List

Na classe que estende o BaseAdapter é necessário adicionar um atributo ArrayList e seu respectivo setter, além de implementar o método getView com a view que deseja listar.

<pre>
public class AdapterCustomVIew extends BaseAdapter{

	private List<YourObject> list;
	private LayoutInflater layout;

	public AdapterCustomVIew(Context context){
		this.layout = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
	}

	public void setEvent(List<Event> list){
		this.list = list;
	}

	@Override
	public int getCount() {
		// TODO Auto-generated method stub
		return list.size();
	}
	@Override
	public Event getItem(int position) {
		// TODO Auto-generated method stub
		return list.get(position);
	}

	@Override
	public long getItemId(int position) {
		// TODO Auto-generated method stub
		return 0;
	}
	@Override
	public View getView(int position, View convertView, ViewGroup parent) {
		View view;
		view = layout.inflate(R.layout.item_list, null);
		
		ImageView image;
		TextView text;
		
		image = (ImageView) view.findViewById(R.id.imageView);
		text  = (TextView)  view.findViewById(R.id.textView);
		YourObject yourObject = getItem(position);
		
		//inicialize suas variáveis e adicione-as os layout
		.....
		return view;
	}

}
</pre>

## BaseAdapter com HashMap

Na classe que estende o BaseAdapter é necessário adicionar um atributo HashMap e seu respectivo setter, e também é necessário adicionar um array de string para percorrer o hashMap, além de implementar o método getView com a view que deseja listar.

<pre>
public class AdapterCustomVIew extends BaseAdapter{

	private HashMap<YourKey,YourObject> hashMap;
	private LayoutInflater layout;
	private String[] keys;

	public AdapterCustomVIew(Context context){
		this.layout = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
	}

	public void setEvent(HashMap<YourKey,YourObject> hashMap){
		this.hashMap = hashMap;
		keys = hashMap.keySet().toArray(new String[hashMap.size()]);
	}

	@Override
	public int getCount() {
		// TODO Auto-generated method stub
		return hashMap.length;
	}
	@Override
	public Event getItem(int position) {
		// TODO Auto-generated method stub
		return hashMap.get(keys[position]);
	}

	@Override
	public long getItemId(int position) {
		// TODO Auto-generated method stub
		return 0;
	}
	@Override
	public View getView(int position, View convertView, ViewGroup parent) {
		View view;
		view = layout.inflate(R.layout.item_list, null);
		
		ImageView image;
		TextView text;
		
		image = (ImageView) view.findViewById(R.id.imageView);
		text  = (TextView)  view.findViewById(R.id.textView);
		YourObject yourObject = getItem(position);
		
		//inicialize suas variáveis e adicione-as os layout
		.....
		return view;
	}

}
</pre>