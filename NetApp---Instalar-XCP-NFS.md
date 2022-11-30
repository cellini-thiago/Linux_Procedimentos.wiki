### Instale XCP NFS para um usuário root

> Você pode usar o procedimento a seguir para instalar o XCP para um usuário root.
#### Steps

* I. Efetue login na máquina Linux como usuário root e baixe e instale a licença:
<pre><code>[root@scspr1980872003 ~]# ls -l
total 36188
-rw-r--r-- 1 root root 37043983 5 de outubro 09:36 NETAPP_XCP_<versão>.tgz
-rw-------. 1 root root 1994 4 de setembro de 2019 licença</code></pre>

* II. Para extrair a ferramenta, descompacte o XCP:
<pre><code>[root@scspr1980872003 ~]# tar -xvf NETAPP_XCP_<versão>.tgz
[root@scspr1980872003 ~]#ls
NETAPP_XCP_<versão>.tgz licença xcp
[root@scspr1980872003 ~]# cd xcp/linux/
[root@scspr1980872003 linux]#ls
xcp</code></pre>

* III. Verifique se o **[/opt/NetApp/xFiles/xcp]** caminho está disponível no sistema de uma versão anterior do **XCP**.

> Se **[/opt/NetApp/xFiles/xcp]** estiver disponível, ative a licença usando o **xcp activate** comando e prossiga com a migração de dados.

> Se **[/opt/NetApp/xFiles/xcp]** não estiver disponível, quando você executa o **xcp activate** comando pela primeira vez, o sistema cria o diretório de configuração do host **XCP** em **[/opt/NetApp/xFiles/xcp.]**

O **xcp activate** comando falha porque a licença não está instalada:
<pre><code>[root@scspr1980872003 linux]# ./xcp activate
(c) aaaa NetApp, Inc.
xcp: arquivo de configuração do host não encontrado. Criando amostra em '/opt/NetApp/xFiles/xcp/xcp.ini'

xcp: ERRO: Arquivo de licença /opt/NetApp/xFiles/xcp/license não encontrado.
Registre-se para obter uma licença em https://xcp.netapp.com</code></pre>

* IV. Copie a licença para **/opt/NetApp/xFiles/xcp/**:
<pre><code>[root@scspr1980872003 linux]# cp ~/license /opt/NetApp/xFiles/xcp/</code></pre>

* V. Verifique se o arquivo de licença foi copiado para **/opt/NetApp/xFiles/xcp/**:
<pre><code>[root@ scspr1980872003 ~]# ls -altr /opt/NetApp/xFiles/xcp/
total 44
drwxr-xr-x 3 root root 17 Out 1 06:07 ..
-rw-r--r-- 1 root root 304 1 de outubro 06:07 licença
drwxr-xr-x 2 root root 6 de outubro 1 10:16 xcpfalogs
drwxr-xr-x 2 root root 21 de outubro 1 10:16 xcplogs
-rw-r--r-- 1 root root 110 5 de outubro 00:48 xcp.ini
drwxr-xr-x 4 root root 83 Out 5 00:48 .
[root@scspr1978802001 ~]#</code></pre>

* VI. Ative o **XCP**:
<pre><code>[root@scspr1980872003 linux]# ./xcp activate
XCP <versão>; (c) aaaa NetApp, Inc.;
XCP activated</code></pre>

Done.

[Install XCP NFS (NetApp.com)](https://docs.netapp.com/us-en/xcp/xcp-install-xcp-nfs.html#install-xcp-for-a-non-root-user)


