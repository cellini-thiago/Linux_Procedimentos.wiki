### ===  INSTALLING VMTOOLS THROUGH COMMAND LINE [YUM] ===

#### MONTANDO [ISO] DO [VMTOOLS] DENTRO DO [VMWARE]

#### NO [ VMWARE ] CLIQUE EM [ VM ] NO MENU DA MÁQUINA VIRTUAL, CLIQUE EM [ GUEST > INSTALL/UPGRADE VMWARE TOOLS ] E CLIQUE EM [ OK ]

* AO TENTAR MONTAR A [ISO] DO [VMTOOLS] DENTRO DO [VMWARE] CONFORME EXEMPLO ACIMA E AS OPÇÕES ESTIVEREM EM [CINZA/BRANCO], SIGNIFICA QUE VOCÊ NÃO TEM ACESSO PARA MONTAR A [ISO] DO [VMTOOLS], NESSE CASO PEDIR PARA ALGUÉM DA EQUIPE DE [VMWARE] EFETUAR A MONTANGEM DA [ISO], CASO ELES TAMBÉM NÃO CONSIGA, SEGUIR STEPS ABAIXO;


### === [ INSTALAR O VMTOOLS VIA YUM ] ===

1. VALIDE A VERSÃO ATUAL DO [VMTOOLS]

<pre><code>[root@snelnxc253 ~]# vmtoolsd -v
VMware Tools daemon, version 10.3.0.5330 (build-8931395)</code></pre>

2. VALIDE SE O [VMTOOLS] ESTÁ RUNNING

<pre><code>[root@snelnxc253 ~]# ps -ef | grep -i vmt
root     109205      1  0 20:28 ?        00:00:00 /usr/bin/vmtoolsd
root     109332 108151  0 20:28 pts/0    00:00:00 grep --color=auto -i vmt</code></pre>

3. ATUALIZAR O [VMTOOLS] VIA [YUM]

<pre><code>[root@snelnxc253 ~]# yum update open-vm-tools.x86_64 -y
Updated:
  open-vm-tools.x86_64 0:11.0.5-3.0.1.el7_9.7

Complete!
Uploading Enabled Repositories Report
Cannot upload enabled repos report, is this client registered?</code></pre>

4. VALIDAR SE O [VMTOOLS] FOI ATUALIZADO
<pre><code>[root@snelnxc253 ~]# vmtoolsd -v
VMware Tools daemon, version 11.0.5.17716 (build-15389592)</code></pre>

* VMTOOLS ATUALIZADO PARA A VERSÃO [11.0.5.17716].

5. REINICIAR O SERVIDOR.

DONE.