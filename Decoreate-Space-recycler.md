<pre>
public class SpacesItemDecoration extends RecyclerView.ItemDecoration  {
    private int spaceHorizontal;
    private int spaceVertical;
    private boolean isGrid;

    public SpacesItemDecoration (int spaceHorizontal, int spaceVertical, boolean isGrid)  {
        this.spaceHorizontal = spaceHorizontal;
        this.spaceVertical = spaceVertical;
        this.isGrid = isGrid;
    }

    @Override
    public void getItemOffsets (Rect outRect, View view, RecyclerView parent, RecyclerView.State state)  {

        if (isGrid) {
            outRect.left = spaceHorizontal;
            outRect.right = spaceHorizontal;
            outRect.bottom = spaceVertical;
            outRect.top = spaceVertical;
        }
        else {
            outRect.bottom = spaceVertical;
            outRect.top = spaceVertical;
        }
//        outRect.left = space;
//        outRect.right = space;
//        outRect.bottom = space;
//        outRect.top = space;

//        // Add top margin only for the first item to avoid double space between items
//        if(parent.getChildAdapterPosition(view) == 0)
//            outRect.top = space;
    }

    public void setIsGrid (boolean isGrid)  {
        this.isGrid = isGrid;
    }
}
</pre>