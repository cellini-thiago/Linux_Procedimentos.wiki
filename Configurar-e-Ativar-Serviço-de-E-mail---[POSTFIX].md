> **CONFIGURANDO E ATIVANDO ENVIO DE EMAIL - POSTFIX**

* ##### VERIFICAR SE O [POSTFIX] ESTÁ INSTALADO NO SERVIDOR:

<pre><code>[root@rhel7~]# rpm -qa | grep -i mail
mailx-12.5-12.el7_0.x86_64</code></pre> 
##### **SAÍDA DO COMANDO ACIMA MOSTRA QUE O [POSTFIX] ESTÁ INSTALADO NO SERVIDOR.**

* ##### LOGAR NA SEGUINTE ESTRUTURA E LISTAR A MESMA:
<pre><code>[root@rhel7~]# cd /etc/postfix ; ll
total 148
-rw-r--r--. 1 root root 20876 Jan 26  2014 access
-rw-r--r--. 1 root root 11681 Jan 26  2014 canonical
-rw-r--r--. 1 root root  9904 Jan 26  2014 generic
-rw-r--r--. 1 root root 21545 Jan 26  2014 header_checks
-rw-r--r--  1 root root 27089 Nov 23  2018 main.cf
-rw-r--r--. 1 root root  6105 Jan 26  2014 master.cf
-rw-r--r--. 1 root root  6816 Jan 26  2014 relocated
-rw-r--r--. 1 root root 12549 Jan 26  2014 transport
-rw-r--r--. 1 root root 12494 Jan 26  2014 virtual</code></pre>

* ##### REALIZAR UMA CÓPIA DO ARQUIVO [MAIN.CF]
<pre><code>[root@rhel7 postfix]# cp -p main.cf main.cf.BKP</code></pre>

* ##### EDITAR O ARQUIVO [MAIN.CF] E INCLUIR AS LINHAS ABAIXO:
<pre><code>[root@rhel7 postfix]# vim main.cf</code></pre>
***
ADICIONAR LINHAS ABAIXO DENTRO DO ARQUIVO [**main.cf**]:

ATENÇÃO! O [**RELAY_NAME**] DEVERÁ SER INFORMADO PELO SOLICITANTE DO CHAMADO. CASO ELE NÃO POSSUA O [**RELAY_NAME**], INFORMAR AO MESMO PARA ABRIR UMA SR PARA EQUIPE DE [**MICROSOFT**], SOLICITANDO O [**RELAY_NAME**], E DEPOIS PASSAR O [**RELAY_NAME**] PARA A EQUIPE DE [**UNIX**].

O [**SERVER_NAME**] TRATA-SE DO NOME DO SERVIDOR QUE O SOLICITANTE REPORTOU NA SR.

**`relayhost = RELAY_NAME.internal.timbrasil.com.br`**

**`myhostname = SERVER_NAME.internal.timbrasil.com.br`**

***

#### PÓS PROCEDIMENTO ACIMA, REALIZAR [**STOP/START**] NO SERVIÇO DO [**POSTFIX**]:

<pre><code>[root@rhel7 postfix]# systemctl stop postfix
Redirecting to /bin/systemctl stop  postfix.service

[root@rhel7 postfix]# systemctl start postfix
Redirecting to /bin/systemctl start  postfix.service

[root@rhel7 postfix]# systemctl status postfix</code></pre>

* ##### EXECUTAR UM TESTE DE ENVIO DE EMAIL:

<pre><code>[root@rhel7 postfix]# mail [DIGITAR SEU EMAIL PARA TESTE]
Subject: TESTE
.
EOT
Null message body; hope that's ok</code></pre>

* ##### EXECUTE O COMANDO [**MAIL**]

<pre><code>[root@rhel postfix]# mail</code></pre>

#### VALIDAR SE O EMAIL DE [**TESTE**] CHEGOU A SUA CAIXA DE ENTRADA.
#### CASO SIM, FECHAR O CHAMADO E INFORMAR AO SOLICITANTE A REALIZAR UM TESTE.

Done!