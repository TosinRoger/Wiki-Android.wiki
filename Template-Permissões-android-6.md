Crie esta classe para setar as permissoes;
<pre>

import android.Manifest;
import android.app.Activity;
import android.content.pm.PackageManager;
import android.support.v4.app.ActivityCompat;
import android.support.v4.content.ContextCompat;

import java.util.ArrayList;
import java.util.List;

/**
 * Created by Roger on 02/12/2015.
 */
public class PermissionUtils {

    // lista de permissoes que o app irá utilizar
    // para seta-las, basta chamar o metodo validate quando for conveniente ou quanto o app for aberto

    public static String[] permissoes = new String[]{
            Manifest.permission.CAMERA,
            Manifest.permission.READ_CONTACTS,
            Manifest.permission.WRITE_EXTERNAL_STORAGE
    };


    public static boolean validate(Activity activity, int requestCode, String... permissions) {
        List<String> list = new ArrayList<String>();
        for (String permission : permissions) {
            // Valida permissão
            boolean ok = ContextCompat.checkSelfPermission(activity, permission) == PackageManager.PERMISSION_GRANTED;
            if (! ok ) {
                list.add(permission);
            }
        }
        if (list.isEmpty()) {
            // Tudo ok, retorna true
            return true;
        }

        // Lista de permissões que falta acesso.
        String[] newPermissions = new String[list.size()];
        list.toArray(newPermissions);

        // Solicita permissão
        ActivityCompat.requestPermissions(activity, newPermissions, 171);

        return false;
    }

    /**
     * Avisa usuario sobre a permissao negada
     * @param activity
     * @param msg
     */
    public static void showMessage(Activity activity, String msg) {
        AlertDialog.Builder builder = new AlertDialog.Builder(activity);
        builder.setTitle("Atenção");
        //                    builder.setIcon(R.drawable.alert_octagon);
        builder.setMessage(msg);
        builder.setPositiveButton("Ok", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {

            }
        });
        builder.create();
        builder.show();
    }

    /**
     * Verifica se uma permissao foi garantida
     * @param activity
     * @param permission Manifest.permission.CALL_PHONE
     * @return TRUE or FALSE
     */
    public static boolean checkSinglePermission(Activity activity, String permission) {
        return ContextCompat.checkSelfPermission(activity, permission) == PackageManager.PERMISSION_GRANTED;
    }

}
</pre>

Chame no código o seguinte comando:

<pre>
PermissionUtils.validate(getActivity(), 171, PermissionUtils.permissoes);
</pre>
ele irá retorna no metodo a seguir;

Implemente este retorno na activity ou fragmento que irá chamar as permissoes.

<pre>
    @Override
    public void onRequestPermissionsResult(int requestCode, String permissions[], int[] grantResults) {
        switch (requestCode) {
            case 171: {
                if (grantResults.length != 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED)      {
                    // Usuário aceitou a permissão!
                } else {
                    // Usuário negou a permissão.
                    // Não podemos utilizar esta funcionalidade.
                }
                return;
            }
        }
    }
</pre>