> Incluir IPS em Servidores Linux

1. Verifique o nome da interface do servidor:
<pre><code>[tjcellini@srv-prd-centos-00 ~]$ ip a | grep -i ens33
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    inet 192.168.15.187/24 brd 192.168.15.255 scope global noprefixroute ens33</code></pre>
**Em nosso exemplo o noma da interface de rede do servidor é [ens33]**

2. Naveque até o diretório onde estão os arquivos de configurações de rede:
<pre><code>[tjcellini@srv-prd-centos-00 ~]$ cd /etc/sysconfig/network-scripts/ ; ls
ifcfg-ens33               ifdown-bnep  ifdown-isdn    ifdown-sit       ifup          ifup-ippp  ifup-plusb   ifup-sit       ifup-wireless           
ifcfg-lo                  ifdown-eth   ifdown-post    ifdown-Team      ifup-aliases  ifup-ipv6  ifup-post    ifup-Team      init.ipv6-global
ifcfg-Wired_connection_1  ifdown-ippp  ifdown-ppp     ifdown-TeamPort  ifup-bnep     ifup-isdn  ifup-ppp     ifup-TeamPort  network-functions
ifdown                    ifdown-ipv6  ifdown-routes  ifdown-tunnel    ifup-eth      ifup-plip  ifup-routes  ifup-tunnel    network-functions-ipv6
[tjcellini@srv-prd-centos-00 /etc/sysconfig/network-scripts]$</code></pre>

3. Criar um arquivo com o mesmo nome da interface de rede do servidor no direorio acima, porem acrescentar os segintes parâmetros no final do nome do arquivo **[:1]**

OBSERVAÇÃO. CASO JA EXISTE UM ARQUIVO COM O NOME DA INTERFACE DE REDE SEGUIDO DOS PARÂMETROS **[:1]**, CRIAR COM O PROXIMO NUMERO SEQUENCIAL.

4. Criando o arquivo scundário da interface de rede **ens33**:
<pre><code>[tjcellini@srv-prd-centos-00 /etc/sysconfig/network-scripts]$ vim ifcfg-ens33:1</code></pre>
* **Incluir conteúdo abaixo no arquivo [ifcfg-ens33:1]**

<pre><code>DEVICE=ens33:1 - ALTERAR PARA O NOME DA INTERFACE DE REDE CORRETO
BOOTPROTO=static
ONBOOT=yes
IPADDR=IP A SER ADICIONADO
NETMASK=MASCARA
USERCTL=no</code></pre>

* **Após incluir configurações no arquivo acima, iniciar a interface de rede secundária**

### OBSERVAÇÃO! NÃO É NECESSÁRIO REINICIAR A INTERFACE DE REDE DOO SERVIDOR.

5. Iniciando a interface de rede secundária:
<pre><code>[tjcellini@srv-prd-centos-00 /etc/sysconfig/network-scripts]$ sudo ifup ifcfg-ens33:1</code></pre>

* **Verificar se o IP secundário foi adicionado no servidor**

<pre><code>[tjcellini@srv-prd-centos-00 /etc/sysconfig/network-scripts]$ ip a | grep -i ens33
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    inet 192.168.15.187/24 brd 192.168.15.255 scope global noprefixroute ens33
    inet 192.168.15.188/24 brd 192.168.15.255 scope global secondary ens33:1
[tjcellini@srv-prd-centos-00 /etc/sysconfig/network-scripts]$</code></pre>

Done! IP Secundário incluso com êxito no servidor.


***
#### CASO SEJA NECESSÁRIO REMOVER O IP SECUNDÁRIO DO SERVIDOR, DESATIVAR A INTERFACE DE REDE SECUNDÁRIA:

<pre><code>[tjcellini@srv-prd-centos-00 /etc/sysconfig/network-scripts]$ sudo ifdown ifcfg-ens33:1
[tjcellini@srv-prd-centos-00 ~]$ ip a | grep -i ens33
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    inet 192.168.15.187/24 brd 192.168.15.255 scope global noprefixroute ens33</code></pre>

Done!