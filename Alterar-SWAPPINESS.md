> Incluir ou altera o parâmetro no arquivo **[vm.swappiness]** conforme solicitação de **[capacity]** no arquivo **[/etc/sysctl.conf]** em seguida executar **[sysctl -p]**.

* **Verificar o arquivo /proc/sys/vm/swappiness se está conforme você gostaria.**

<pre><code>[root@linux ~]# cat /proc/sys/vm/swappiness
0</code></pre>

> O alto consumo de Swap é devido o parâmetro **[swappiness]** está em **[60]**, ou seja, quando a memória chegar a **[40%]** de utilização vai começar a utilizar a área de swap.
> Nota-se também que houve mudança de comportamento na utilização de memória nos últimos dias. Favor aguardar o fim da análise para mais detalhes.

* **PARA REALIZAR CONFIGURAÇÕES ACIMA, SEGUIR PROCEDIMENTO ABAIXO:**

> ATENÇÃO!!! ANTES DE REALIZAR ALTERAÇÃO, VERIFICAR SE O SOLICITANTE DA ALTERAÇÃO DO PARÂMETRO DO **[vm.swappiness]** ENVIOU UM EMAIL COM O ANEXO **[in|metrics]**. ESSA SOLICITAÇÃO DEVE TER APROVAÇÃO DA EQUIPE DE **[CAPACITY]**.
> O ANEXO **[in|metrics]** É A APROVAÇÃO DA EQUIPE DE **[CAPACITY]**, SE NO EMAIL DO SOLICITANTE ESTIVER ESSE ANEXO, PODE EXECUTAR A O PROCEDIMENTO DE ALTERAÇÃO ABAIXO:

* **1 - VERIFICAR SE JA EXISTE [SWAPPINESS] SETADO NO SERVIDOR, DENTRO DO [/ETC/SYSCTL.CONF]**

<pre><code>[root@snelnxa102 ~]# cat /etc/sysctl.conf | grep swapp</code></pre>

> SAÍDA DO COMANDO ACIMA, MOSTRA QUE O PARÂMETRO **[vm.swappiness = 10]** NÃO EXISTE DENTRO DO ARQUIVO [/ETC/SYSCTL.CONF]

#### CASO JÁ EXISTA O PARÂMETRO [vm.swappiness] SETADO NO SERVIDOR, DENTRO DO [/ETC/SYSCTL.CONF], ALTERAR O MESMO PARA O VALOR [= 10] , CASO O VALOR JÁ ESTEJA COMO [= 10] , IGNORE PROCEDIMENTO ABAIXO. 
> CASO NÃO EXISTA O PARÂMENTRO [vm.swappiness = 10] SETADO NO SERVIDOR, EDITE O [/ETC/SYSCTL.CONF] E ADICIONAR A SEGUINTE LINHA NO FINAL DO ARQUIVO    [vm.swappiness = 10].

* **2- VERIFICAR COMO ESTA SETADO O PARÂMETRO [vm.swappiness] DENTRO DO ESTRUTURA [/proc/sys/vm/swappiness]:**

<pre><code>[root@snelnxa102 ~]# cat /proc/sys/vm/swappiness
60</code></pre>

#### SAÍDA DO COMANDO ACIMA MOSTRA QUE O PARÂMENTRO [swappiness] ESTA SETADO COM O [VALOR = 60], ALTERAR O MESMO PARA O [VALOR = 10].

* **3 - ADICIONANDO E ALTERANDO O PARÂMETRO  [vm.swappiness]  DE [60] COMO MOSTRA EXEMPLO ACIMA PARA [10] DENTRO DO [/ETC/SYSCTL.CONF]**

<pre><code>[root@linux~]# vim /etc/sysctl.conf
# Kernel sysctl configuration file for Red Hat Linux
#
# For binary values, 0 is disabled, 1 is enabled.  See sysctl(8) and
# sysctl.conf(5) for more details.

# Controls IP packet forwarding
net.ipv4.ip_forward = 0

# Controls source route verification
net.ipv4.conf.default.rp_filter = 1

# Do not accept source routing
net.ipv4.conf.default.accept_source_route = 0

# Controls the System Request debugging functionality of the kernel
kernel.sysrq = 0

# Controls whether core dumps will append the PID to the core filename
# Useful for debugging multi-threaded applications
kernel.core_uses_pid = 1

# Controls the use of TCP syncookies
net.ipv4.tcp_syncookies = 1

# Controls the maximum size of a message, in bytes
kernel.msgmnb = 65536

# Controls the default maxmimum size of a mesage queue
kernel.msgmax = 65536

# Controls the maximum shared segment size, in bytes
kernel.shmmax = 68719476736

# Controls the maximum number of shared memory segments, in pages
kernel.shmall = 4294967296

#KERNEL PARAMETERS FROM TECHSPEC
kernel.msgmni = 1024
fs.file-max = 65535
net.ipv4.tcp_max_syn_backlog = 8192

net.ipv4.icmp_echo_ignore_broadcasts=1
net.ipv4.tcp_syncookies=1
net.ipv4.conf.all.accept_source_route=0


ADICIONE O PARÂMETRO [vm.swappiness = 10] NA ULTIMA LINHA DO ARQUIVO, COMO MOSTRA EXEMPLO ABAIXO:

vm.swappiness = 10

SALVE E FECHE O ARQUIVO!</code></pre>

* **4 - ATUALIZAR O [SYSCTL] PARA O VALOR DO PARÂMETRO [vm.swappiness] DEIXAR DE SER [ = 60 ] E ASSUMIR O VALOR [ = 10 ]:**
<pre><code>[root@linux~]# sysctl -p
net.ipv4.ip_forward = 0
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.default.accept_source_route = 0
kernel.sysrq = 0
kernel.core_uses_pid = 1
net.ipv4.tcp_syncookies = 1
kernel.msgmnb = 65536
kernel.msgmax = 65536
kernel.shmmax = 68719476736
kernel.shmall = 4294967296
kernel.msgmni = 1024
fs.file-max = 65535
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.accept_source_route = 0
vm.swappiness = 10</code></pre>

#### ALTERAÇÃO REALIZADA COM SUCESSO, NOTE O PARÂMETRO [vm.swappiness = 10]

* **5 - VERIFICAR SE A ALTERAÇÃO REFLETIU NA ESTRUTURA [/proc/sys/vm/swappiness]:**

<pre><code>[root@linux~]# cat /proc/sys/vm/swappiness
10</code></pre>

FEITO, ALTERAÇÃO REALIZADA COM SUCESSO.