### CONFIGURANDO SENDMAIL & POSTFIX

#### Verificar os pacotes de e-mail instalado no servidor:
<pre><code>[root@linux ~]# rpm -qa | egrep "mail|post"
postfix-2.10.1-6.el7.x86_64
pcp-pmda-sendmail-3.12.2-5.el7.x86_64
pcp-pmda-postgresql-3.12.2-5.el7.x86_64
libreport-plugin-mailx-2.1.11-40.el7.x86_64
procmail-3.22-36.el7_4.1.x86_64
mailcap-2.1.41-2.el7.noarch
mailx-12.5-19.el7.x86_64
postfix-perl-scripts-2.10.1-6.el7.x86_64
postgresql-libs-9.2.23-3.el7_4.x86_64
pcp-pmda-postfix-3.12.2-5.el7.x86_64
pcp-pmda-mailq-3.12.2-5.el7.x86_64
sendmail-8.14.7-5.el7.x86_64</code></pre>

#### Verificar se existe e-mails na fila:
<pre><code>[root@linux ~]# mailq
/var/spool/mqueue is empty
                Total requests: 0</code></pre>

#### Realizar teste de envio de e-mail para sua caixa de entreda:
<pre><code>[root@linux ~]# mailx -v EMAIL@.com.br
Subject: TESTE DE E-MAIL [ENTER]
TESTE DE E-MAIL [ENTER]
. [ENTER]

EOT
EMAIL@.com.br... Connecting to [127.0.0.1] via relay...
220 SERVIDOR.com.br ESMTP Sendmail 8.14.7/8.14.7; Mon, 1 Feb 2021 18:17:52 -0300
>>> EHLO SERVIDOR.com.br
250-SERVIDOR.com.br Hello localhost [127.0.0.1], pleased to meet you
250-ENHANCEDSTATUSCODES
250-PIPELINING
250-8BITMIME
250-SIZE
250-DSN
250-ETRN
250-DELIVERBY
250 HELP
>>> MAIL From:<root@SERVIDOR.com.br> SIZE=244
250 2.1.0 <root@SERVIDOR.com.br>... Sender ok
>>> RCPT To:<EMAIL@.com.br>
>>> DATA
250 2.1.5 <EMAIL@.com.br>... Recipient ok
354 Enter mail, end with "." on a line by itself
>>> .
250 2.0.0 111LHqC5095543 Message accepted for delivery
EMAIL... Sent (111LHqC5095543 Message accepted for delivery)
Closing connection to [127.0.0.1]
>>> QUIT
221 2.0.0 root@SERVIDOR.com.br closing connection</code></pre>

#### Verificar sua caixa de entrada, caso receba o e-mail, o problema trata-se do solicitante da SR, pois do lado do servidor e de Unix, está tudo normal.