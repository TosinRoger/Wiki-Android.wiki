Dialog notification

<pre>
import android.app.Activity;
import android.app.AlertDialog;
import android.content.Context;
import android.content.DialogInterface;

public class DialogError extends Activity {
	
	// ===============================================================
	// CONSTRUTOR
	//================================================================
		

	public DialogError(Context context, String title){
		AlertDialog.Builder builder = new AlertDialog.Builder(context);
		builder.setMessage(title);
		builder.setPositiveButton("OK", new DialogInterface.OnClickListener() {
			
			@Override
			public void onClick(DialogInterface dialog, int which) {
				// TODO Auto-generated method stub
				dialog.dismiss();
			}
		});
		builder.create().show();
	}
		

}
</pre>