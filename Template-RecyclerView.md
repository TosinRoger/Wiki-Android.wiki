<pre>
public class MyAdapter_Adapter  extends RecyclerView.Adapter<RecyclerView.ViewHolder> {

    public MyAdapter_Adapter () {
    }

    @Override
    public RecyclerView.ViewHolder onCreateViewHolder (ViewGroup parent, int viewType) {
        LayoutInflater inflater = LayoutInflater.from(parent.getContext());
        View itemView = inflater.inflate(R.layout.item_adater, parent, false);

        return new MyViewHolder(itemView);
    }

    @Override
    public void onBindViewHolder (RecyclerView.ViewHolder holder, int position) {
        MyViewHolder myViewHolder = (MyViewHolder) holder;
		
    }

    @Override
    public int getItemCount () {
        return 0;
    }

    public void add(int position, Object object) {
        //list.add(object);
        notifyItemInserted(position);
    }

    public void clear() {
    }

    public static class MyViewHolder extends RecyclerView.ViewHolder implements View.OnClickListener {

        public MyViewHolder (View itemView) {
            super(itemView);

        }

        @Override
        public void onClick (View v) {
        }

    }
}
</pre>