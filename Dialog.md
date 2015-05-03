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

Loading 

<pre>
import android.app.Activity;
import android.app.Dialog;
import android.content.Context;
import br.com.bmssi.voycliente.R;

public class DialogLoading extends Activity {

	// ===============================================================
	// ATTRIBUTES
	//================================================================
	
	private Dialog oCustomDialog;
	
	// ===============================================================
	// CONSTRUTOR
	//================================================================
	
	/**
	 * Mostra um spinner de loading enquanto um processo esta em execução;
	 * @param context
	 */
	public DialogLoading(Context context, String title){
		oCustomDialog = new Dialog(context);
		oCustomDialog.setContentView(R.layout.dialog_loading);
		oCustomDialog.setTitle(title);
		oCustomDialog.setCancelable(false);
		
		oCustomDialog.show();
	}
	
	// ===============================================================
	// OTHER METHODS
	//================================================================
	
	public void close(){
		oCustomDialog.dismiss();
	}
}
</pre>

Confirmação

<pre>
import android.app.Activity;
import android.app.AlertDialog;
import android.content.Context;
import android.content.DialogInterface;
import android.os.Handler;

public class DialogConfirmation extends Activity {

	// ===============================================================
	// ATTRIBUTES
	//================================================================
	
	private Handler handler;
	
	// ===============================================================
	// CONSTRUTOR
	//================================================================
	
	public DialogConfirmation (final Context context, final Object OBJECTO_A_SER_ANALISADO){
		
		AlertDialog.Builder builder = new AlertDialog.Builder(context);
		builder.setMessage("Deseja remover este ingresso?");
		builder.setPositiveButton("SIM", new DialogInterface.OnClickListener() {
			
			@Override
			public void onClick(DialogInterface dialog, int which) {
				// TODO Auto-generated method stub
				// ...  
			}
		});
		builder.setNegativeButton("NÃO", new DialogInterface.OnClickListener() {
			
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