## GroupRadio

Para utilizar o groupRadio implemente o seguinte xml;

<pre>
 &lt;RadioGroup
        android:id="@+id/radioGroup1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:gravity="center_horizontal"
        android:orientation="horizontal" >

        &lt;RadioButton
            android:id="@+id/radioResistor3Color"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:checked="true"
            android:text="3 cores" />

       &lt;RadioButton
            android:id="@+id/radioResistor4Color"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="4 cores" />
    &lt;/RadioGroup>
</pre>

Na classe implemente a seguinte método

<pre>
public class Whatever {

	private RadioGroup radioGroup1;
	
	@Override
	protected void onCreate(Bundle savedInstanceState) implements OnCheckedChangeListener {
		
		radioGroup1 = (RadioGroup) view.findViewById(R.id.radioGroup1);
		
		radioGroup1.setOnCheckedChangeListener(this);
		
	}
	
	@Override
	public void onCheckedChanged(RadioGroup group, int checkedId) {
		// TODO Auto-generated method stub
		if(group == radioGroup1){
			if(checkedId == R.id.radio0){
				//faz algo
			}
			if(checkedId == R.id.radio1){
				//faz algo
			}
		}
	}
}
</pre>