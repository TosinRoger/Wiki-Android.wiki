# Conectividade
## Bluetooth

1. [Bluetooth]()
2. [Network](https://github.com/TosinRoger/Wiki-Android/wiki/Network)

Primeiramente para acessar o bluetooth do celular é necessário adicionar algumas permissões no AndroidManifest.xml.

`<uses-permission android:name="android.permission.BLUETOOTH" />`

Antes da aplicação se comunicar com o bluetooth é preciso verificar se o suporte ao bluetooth está ativado. 

O BluetoothAdapter é necessário para toda e qualquer Bluetooth activity. Para obter o BluetoothAdapter, chame  o método estático getDefaultAdapter() . Isso retorna uma BluetoothAdapter que representa o próprio adaptador Bluetooth do dispositivo (o rádio Bluetooth). Há um adaptador Bluetooth para todo o sistema, e sua aplicação pode interagir com ele usando este objeto. Se getDefaultAdapter() retorna nulo, então o dispositivo não suporta Bluetooth e sua história termina aqui. Por exemplo:
<pre>
BluetoothAdapter mBluetoothAdapter = BluetoothAdapter.getDefaultAdapter();
if (mBluetoothAdapter == null) {
    // Device does not support Bluetooth
}
</pre>

Em seguida, você precisa se certificar de que o Bluetooth está ativado. Chame isEnabled() para verificar se o Bluetooth está habilitado. Se esse método retornar false, então Bluetooth está desativado. Para solicitar que o Bluetooth esteja ativado, chame startActivityForResult() com a ação de intenção ACTION_REQUEST_ENABLE. Isso irá emitir um pedido para ativar o Bluetooth através das configurações do sistema (sem parar a sua aplicação). Por exemplo:

<pre>
if (!mBluetoothAdapter.isEnabled()) {
    Intent enableBtIntent = new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
    startActivityForResult(enableBtIntent, REQUEST_ENABLE_BT);
}
</pre>


Antes de realizar a descoberta de dispositivos, vale a pena consultar o conjunto de dispositivos emparelhados para ver se o dispositivo desejado já é conhecido. Para fazê-lo, chame o getBondedDevices(). Isto irá retornar um conjunto de BluetoothDevices representando dispositivos emparelhados. Por exemplo, você pode consultar todos os dispositivos emparelhados e, em seguida, mostrar o nome de cada dispositivo para o usuário, usando um ArrayAdapter:

<pre>
Set<BluetoothDevice> pairedDevices = mBluetoothAdapter.getBondedDevices();
// If there are paired devices
if (pairedDevices.size() > 0) {
    // Loop through paired devices
    for (BluetoothDevice device : pairedDevices) {
        // Add the name and address to an array adapter to show in a ListView
        mArrayAdapter.add(device.getName() + "\n" + device.getAddress());
    }
}
</pre>

Para iniciar a descoberta de dispositivos, basta ligar para startDiscovery (). O processo é assíncrono e o método retornará imediatamente com um booleano que indica se a descoberta foi iniciado com êxito. O processo geralmente envolve a descoberta de um pedido de verificação de cerca de 12 segundos, seguido por uma verificação da página de cada dispositivo encontrado para recuperar o seu nome Bluetooth. 

Seu aplicativo deve registrar um BroadcastReceiver para a Intenção ACTION_FOUND a fim de receber informações sobre cada dispositivo descoberto. Para cada dispositivo, o sistema irá transmitir a Intenção ACTION_FOUND. Este Intenção carrega os campos extras EXTRA_DEVICE e EXTRA_CLASS, contendo um BluetoothDevice e um BluetoothClass, respectivamente. Por exemplo, aqui está como você pode se cadastrar para lidar com a transmissão quando os dispositivos são descobertos:

<pre>
// Create a BroadcastReceiver for ACTION_FOUND
private final BroadcastReceiver mReceiver = new BroadcastReceiver() {
    public void onReceive(Context context, Intent intent) {
        String action = intent.getAction();
        // When discovery finds a device
        if (BluetoothDevice.ACTION_FOUND.equals(action)) {
            // Get the BluetoothDevice object from the Intent
            BluetoothDevice device = intent.getParcelableExtra(BluetoothDevice.EXTRA_DEVICE);
            // Add the name and address to an array adapter to show in a ListView
            mArrayAdapter.add(device.getName() + "\n" + device.getAddress());
        }
    }
};
// Register the BroadcastReceiver
IntentFilter filter = new IntentFilter(BluetoothDevice.ACTION_FOUND);
registerReceiver(mReceiver, filter); // Don't forget to unregister during onDestroy
</pre>

### Exemplo

Aqui está uma linha simplificada para o componente de servidor que aceita conexões de entrada:
<pre>
private class AcceptThread extends Thread {
    private final BluetoothServerSocket mmServerSocket;
 
    public AcceptThread() {
        // Use a temporary object that is later assigned to mmServerSocket,
        // because mmServerSocket is final
        BluetoothServerSocket tmp = null;
        try {
            // MY_UUID is the app's UUID string, also used by the client code
            tmp = mBluetoothAdapter.listenUsingRfcommWithServiceRecord(NAME, MY_UUID);
        } catch (IOException e) { }
        mmServerSocket = tmp;
    }
 
    public void run() {
        BluetoothSocket socket = null;
        // Keep listening until exception occurs or a socket is returned
        while (true) {
            try {
                socket = mmServerSocket.accept();
            } catch (IOException e) {
                break;
            }
            // If a connection was accepted
            if (socket != null) {
                // Do work to manage the connection (in a separate thread)
                manageConnectedSocket(socket);
                mmServerSocket.close();
                break;
            }
        }
    }
 
    /** Will cancel the listening socket, and cause the thread to finish */
    public void cancel() {
        try {
            mmServerSocket.close();
        } catch (IOException e) { }
    }
}
</pre>

### Exemplo
Aqui está um exemplo básico de um segmento que inicia uma conexão Bluetooth:

<pre>
private class ConnectThread extends Thread {
    private final BluetoothSocket mmSocket;
    private final BluetoothDevice mmDevice;
 
    public ConnectThread(BluetoothDevice device) {
        // Use a temporary object that is later assigned to mmSocket,
        // because mmSocket is final
        BluetoothSocket tmp = null;
        mmDevice = device;
 
        // Get a BluetoothSocket to connect with the given BluetoothDevice
        try {
            // MY_UUID is the app's UUID string, also used by the server code
            tmp = device.createRfcommSocketToServiceRecord(MY_UUID);
        } catch (IOException e) { }
        mmSocket = tmp;
    }
 
    public void run() {
        // Cancel discovery because it will slow down the connection
        mBluetoothAdapter.cancelDiscovery();
 
        try {
            // Connect the device through the socket. This will block
            // until it succeeds or throws an exception
            mmSocket.connect();
        } catch (IOException connectException) {
            // Unable to connect; close the socket and get out
            try {
                mmSocket.close();
            } catch (IOException closeException) { }
            return;
        }
 
        // Do work to manage the connection (in a separate thread)
        manageConnectedSocket(mmSocket);
    }
 
    /** Will cancel an in-progress connection, and close the socket */
    public void cancel() {
        try {
            mmSocket.close();
        } catch (IOException e) { }
    }
}
</pre>


### Exemplo
Aqui está um exemplo de gerenciamento de conexão

<pre>
private class ConnectedThread extends Thread {
    private final BluetoothSocket mmSocket;
    private final InputStream mmInStream;
    private final OutputStream mmOutStream;
 
    public ConnectedThread(BluetoothSocket socket) {
        mmSocket = socket;
        InputStream tmpIn = null;
        OutputStream tmpOut = null;
 
        // Get the input and output streams, using temp objects because
        // member streams are final
        try {
            tmpIn = socket.getInputStream();
            tmpOut = socket.getOutputStream();
        } catch (IOException e) { }
 
        mmInStream = tmpIn;
        mmOutStream = tmpOut;
    }
 
    public void run() {
        byte[] buffer = new byte[1024];  // buffer store for the stream
        int bytes; // bytes returned from read()
 
        // Keep listening to the InputStream until an exception occurs
        while (true) {
            try {
                // Read from the InputStream
                bytes = mmInStream.read(buffer);
                // Send the obtained bytes to the UI activity
                mHandler.obtainMessage(MESSAGE_READ, bytes, -1, buffer)
                        .sendToTarget();
            } catch (IOException e) {
                break;
            }
        }
    }
 
    /* Call this from the main activity to send data to the remote device */
    public void write(byte[] bytes) {
        try {
            mmOutStream.write(bytes);
        } catch (IOException e) { }
    }
 
    /* Call this from the main activity to shutdown the connection */
    public void cancel() {
        try {
            mmSocket.close();
        } catch (IOException e) { }
    }
}
</pre>

### Exemplo
Por exemplo, este trecho de código mostra como conectar-se a um objeto de proxy BluetoothHeadset para que você possa controlar o perfil de fone de ouvido:

<pre>
BluetoothHeadset mBluetoothHeadset;
 
// Get the default adapter
BluetoothAdapter mBluetoothAdapter = BluetoothAdapter.getDefaultAdapter();
 
// Establish connection to the proxy.
mBluetoothAdapter.getProfileProxy(context, mProfileListener, BluetoothProfile.HEADSET);
 
private BluetoothProfile.ServiceListener mProfileListener = new BluetoothProfile.ServiceListener() {
    public void onServiceConnected(int profile, BluetoothProfile proxy) {
        if (profile == BluetoothProfile.HEADSET) {
            mBluetoothHeadset = (BluetoothHeadset) proxy;
        }
    }
    public void onServiceDisconnected(int profile) {
        if (profile == BluetoothProfile.HEADSET) {
            mBluetoothHeadset = null;
        }
    }
};
 
// ... call functions on mBluetoothHeadset
 
// Close proxy connection after use.
mBluetoothAdapter.closeProfileProxy(mBluetoothHeadset);
</pre>

### Referência
[1]. http://developer.android.com/guide/topics/connectivity/bluetooth.html, acesso em 14/06/2014