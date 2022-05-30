> ## Adicionar um IP no servidor Rhel 8 usando comando o nmcli

* **Verifique sua interface de rede;**

<pre><code>[root@srv-centos8 network-scripts]# ip a | grep -i enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.XX.XX/24 brd 192.168.XX.255 scope global noprefixroute enp0s3
    inet 192.168.XX.XX/24 brd 192.168.XX.255 scope global secondary noprefixroute enp0s3
    inet 192.168.XX.XX/24 brd 192.168.XX.255 scope global secondary noprefixroute enp0s3
    inet 192.168.XX.XX/24 brd 192.168.XX.255 scope global secondary noprefixroute enp0s3
[root@srv-centos8 network-scripts]#</code></pre>

1. Editar o arquivo da interface de rede do servidor e adicione o novo IP dentro do mesmo;

A - IPADDR4=192.168.XX.XX

B - PREFIX4=24

##### Incluir as duas linhas acima dentro do arquivo de configuração de rede;
* Se atentar aos numeros do "IPADDR & PREFIX", 4 é somente exemplo, alterar para o numero correto.

<pre><code>[root@srv-centos8 network-scripts]# vim ifcfg-enp0s3
TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=none
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
NAME=enp0s3
UUID=38b35713-5ccf-4667-b0b1-d250abcb8a84
DEVICE=enp0s3
ONBOOT=yes
IPADDR=192.168.XX.XX
PREFIX=24
GATEWAY=192.168.XX.X
DNS1=192.168.XX.X
IPV6_PRIVACY=no
IPADDR1=192.168.XX.XX
PREFIX1=24
IPADDR2=192.168.XX.XX
PREFIX2=24
IPADDR3=192.168.XX.XX
PREFIX3=24
IPADDR4=192.168.XX.XX
PREFIX4=24
[root@srv-centos8 network-scripts]#</code></pre>

2. Incluir o IP na interface de rede do servidor;
<pre><code>[root@srv-centos8 network-scripts]# nmcli connection modify enp0s3 +ipv4.addresses 192.168.XX.XX/24</code></pre>

* OBS.: Caso seja necessário adicionar vários IPS no servidor, executar comando abaixo;

<pre><code>[root@srv-centos8 network-scripts]# nmcli connection modify enp0s3 ipv4.addresses "192.168.XX.XX/24,192.168.XX.XX/24,192.168.XX.XX/24,192.168.XX.XX/24"</code></pre>

3. Tornar visível o IP adicionado a interface de rede do servidor;
<pre><code>[root@srv-centos8 network-scripts]# nmcli connection up enp0s3
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/6)</code></pre>
* OBS.: Comando acima NÃO executa "restart" na interface de rede, pode executa-lo tranquilamente.

4. Valide se IP foi adicionado no servidor;
<pre><code>2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.XX.XX/24 brd 192.168.XX.255 scope global noprefixroute enp0s3
    inet 192.168.XX.XX/24 brd 192.168.XX.255 scope global secondary noprefixroute enp0s3
    inet 192.168.XX.XX/24 brd 192.168.XX.255 scope global secondary noprefixroute enp0s3
    inet 192.168.XX.XX/24 brd 192.168.XX.255 scope global secondary noprefixroute enp0s3
    inet 192.168.XX.XX/24 brd 192.168.XX.255 scope global secondary noprefixroute enp0s3</code></pre>
IP Adicionado com êxito ao servidor.

Done!



