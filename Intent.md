## Abrindo um arquivo em um intent

para abrir um vídeo, um áudio ou uma imagem o processo é o mesmo, basta trocar o caminho do arquivo e a tag do setDataAndType para o tipo de arquivo que deseja abrir. 

o "... /* " significa que o arquivo de qualquer extensão será aberto. Por exemplo "video/*" significa que o arquivo será aberto com um programa de vídeo e esse arquivo poderá conter qualquer extensão avi, mp4, rmvb, etc.

<pre>
Intent intent = new Intent();  
intent.setAction(android.content.Intent.ACTION_VIEW);  
File file = new File("/sdcard/test.mp4");  
intent.setDataAndType(Uri.fromFile(file), "video/*");  
startActivity(intent);   
</pre>

<pre>
Intent intent = new Intent();  
intent.setAction(android.content.Intent.ACTION_VIEW);  
File file = new File("/sdcard/test.mp3");  
intent.setDataAndType(Uri.fromFile(file), "audio/*");  
startActivity(intent);
</pre>
<pre>
Intent intent = new Intent();  
intent.setAction(android.content.Intent.ACTION_VIEW);  
File file = new File("/sdcard/test.mp3");  
intent.setDataAndType(Uri.fromFile(file), "image/*");  
startActivity(intent);
</pre>