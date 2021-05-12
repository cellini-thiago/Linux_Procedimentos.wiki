### Liberar TCPDUMP sem SUDO

* **Validar se existe a estrutura abaixo:**
<pre><code>ll /usr/sbin/dumpcap&&setcap 'CAP_NET_RAW+eip CAP_NET_ADMIN+eip' /usr/sbin/dumpcap</code></pre>
#### **CASO NÃO EXISTA O DIRETORIO ACIMA, NÃO HÁ PROBLEMA ALGUM, PROSSEGUIR COM PROCEDIMENTO ABAIXO.**
<pre><code>egrep "tcpdump|redhat" /etc/passwd
egrep "tcpdump|redhat" /etc/group
ll $(which tcpdump)
chown tcpdump:tcpdump $(which tcpdump)
chmod 750 $(which tcpdump)
ll $(which tcpdump)
setcap cap_net_raw,cap_net_admin=eip $(which tcpdump)
getcap $(which tcpdump)
ln -s $(which tcpdump) /usr/local/bin/tcpdump
usermod -aG tcpdump [USER_NAME]</code></pre>

Done!