Notificação padrão para erros de conexão HTTP


<pre>
package utils;

import org.json.JSONException;
import org.json.JSONObject;

import java.io.IOException;

import okhttp3.ResponseBody;

/**
 * Created by tosin on 15/08/16.
 */
public class DefineMessageError {

    public static String getMessage(Throwable t) {
        String message = "";

        // TODO: 15/08/16 verificar todos os erros
        message = "Verifique a conexão com a internet.";

        return message;
    }

    public static String getMessage(int code, ResponseBody responseBody) {
        String message = "";

        // 1xx Informational
        if (code >= 100 && code < 200) {
            message = "Servidor em teste.";
        }
        // 2xx Success
        else if (code >= 200 && code < 300 ) {
            message = "Mensagem recebida.";
        }
        // 3xx Redirection
        else if (code >= 300 && code < 400 ) {
            message = "O servidor foi movido, por favor baixar a versão mais recente do app.";
        }
        // 4xx Client Error
        else if (code >= 400 && code < 500 ) {
            message = "Problemas na requisição. Verifique os dados digitados.";
            if (responseBody != null) {
                try {
                    JSONObject error = new JSONObject(responseBody.string());
                    if(error.has("erro") && error.get("error").equals("invalid_clientId"))
                            message = "Usuário ou senha inválidos";
                } catch (JSONException e) {
                    e.printStackTrace();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
        // 5xx Server Error
        else if (code >= 500 && code < 600 ) {
            message = "Problemas com o servidor. Tente novamente em alguns minutos.";
        }

        return message;
    }
}
</pre>