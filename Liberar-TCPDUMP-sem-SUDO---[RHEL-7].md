### Liberar TCPDUMP sem SUDO

* **Validar se existe a estrutura abaixo:**
<pre><code>ll /usr/sbin/dumpcap&&setcap 'CAP_NET_RAW+eip CAP_NET_ADMIN+eip' /usr/sbin/dumpcap</code></pre>
#### **CASO NÃO EXISTA O DIRETÓRIO ACIMA, NÃO HÁ PROBLEMA ALGUM, PROSSEGUIR COM PROCEDIMENTO ABAIXO.**

#### **OBS.: ANTES DE SEGUIR COM O PROCEDIMENTO ABAIXO, VALIDE SE O PACKAGE "TCPDUMP" ESTÁ INSTALADO NO(s) SERVIDOR(es)**;
<pre><code>[root@linux ~]# rpm -qa | grep -i tcpdump
tcpdump-4.9.3-3.el8.x86_64</code></pre>

* **CASO O "TCPDUMP" NÃO ESTEJA INSTALADO, INSTALAR O MESMO**;
<pre><code>[root@linux ~]# yum install tcpdump -y</code></pre>

#### POS INSTALAÇÃO DO "TCPDUMP" , SEGUIR COM PASSOS ABAIXO;

<pre><code>egrep "tcpdump|$USER" /etc/passwd
egrep "tcpdump|$USER" /etc/group
ll $(which tcpdump)
chown tcpdump:tcpdump $(which tcpdump)
chmod 750 $(which tcpdump)
ll $(which tcpdump)
setcap cap_net_raw,cap_net_admin=eip $(which tcpdump)
getcap $(which tcpdump)
ln -s $(which tcpdump) /usr/local/bin/tcpdump
usermod -aG tcpdump $USER</code></pre>

Done!