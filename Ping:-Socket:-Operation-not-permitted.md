## Ping: Socket: Operation not permitted
* **Usuários não (root) não conseguem pingar**

### Environment
* Red Hat Enterprise Linux **( RHEL ) 8.5** e anterior ( incluindo **RHEL 7, 6, 5** )
* ping comando de iputils pacote
	
### Issue
* Quando conectado como usuário root, podemos executar o ping comando. Se mudarmos para um usuário ( **comum** ) e executarmos o `ping` comando falha com erro ping: `socket: Operation not permitted.`

### Resolution
* Reinstale o `iputils` pacote:

<pre><code># yum reinstall iputils</code></pre>

> **OBS.: RESOLVI O PROBLEMA APENAS REINSTALANDO O PACOTE `iputils` NOS SERVIDORES, CONFORME STEP ACIMA. NÃO EXECUTEI OS STEPS ABAIXO, CASO O PROBLEMA NÃO SEJA RESOLVIDO APÓS A REINSTALAÇÃO DO PACOTE, SEGUIR STEPS A DIANTE.**

* Ou redefina os recursos. Em um sistema **RHEL 7** padrão, onde `iputils` não é alterado, a saída para `/usr/sbin/ping`, `/usr/sbin/arping`, e `/usr/sbin/clockdiff` mostra esses recursos:

<pre><code># getcap /usr/bin/ping
/usr/bin/ping = cap_net_admin,cap_net_raw+p

# getcap /usr/sbin/arping
/usr/sbin/arping = cap_net_raw+p

# getcap /usr/sbin/clockdiff
/usr/sbin/clockdiff = cap_net_raw+p</code></pre>

* Os recursos ausentes podem ser adicionados novamente. Abaixo está um exemplo, os recursos reais necessários podem diferir:
<pre><code>setcap "cap_net_admin,cap_net_raw+p" /usr/bin/ping</code></pre>

### RHEL 8.6 ( iputils-20180629-8.el8 ) e posterior
* Nota: Esta solução não é válida para o RHEL 8.6 e posterior.

As capacidades dos ping binário mudou com `iputils-20180629-8.el8` e depois.

Isso é descrito em:

* [ping falha com 'setsockopt ( SO_BINDTODEVICE ): Operação não permitida' quando a opção 'Interface' é usada](https://access.redhat.com/solutions/6986993)

### Causa raiz
* As capacidades dos iputils o pacote foi modificado ou corrompido, resultando em comportamento inesperado como esse.

### Etapas de diagnóstico
* Verificar para `rpm -V iputils` saída para verificar se os recursos foram alterados:

<pre><code>[root@rhel76 ~]# rpm -V iputils
........P    /usr/bin/ping
........P    /usr/sbin/arping
........P    /usr/sbin/clockdiff</code></pre>

Done!

[Access Redhat.com Solutions](https://access.redhat.com/solutions/3973211)