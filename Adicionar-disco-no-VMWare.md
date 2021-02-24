### Adicionar disco no VMWare

* **1 - Como criar no vmware**

* **1.1 VCenter existentes**

Tambore: tmb-dc-vcenter01 = 172.21.8.44

Glete: glt-dc-vcenter = 172.16.40.60

Paraiso: Guardiola = 10.0.15.134 (Ambiente Corporativo)

Maquina FTP = infra-ftpIp = 172.16.10.44

* **1.2 Login**

**Efetuar login em uma das urls abaixo referente a datacenter que a VM pertence**

**https://tmb-dc-vcenter01.netshoes.local/vsphere-client/**

**https://glt-dc-vcenter.netshoes.local/vsphere-client/?csp10.0.13.157**

* **1.3 Verificar espaço de storage**

Apos realizar o login no VCenter é necessário verificar o espaço em disco, siga os seguintes passos

Procurar a VM no search no canto superior direito a VM que necessita disco, clique na maquina que deseja alterar as configurações de disco, clique em Summary e verifique storage ou datastore a maquina está utilizando.

Agora volte para HOME e selecione STORAGE para verificar espaço em disco livre.

Analise com a equipe de storage a quantidade necessaria para cada maquina e mapea conforme necessário

* **1.4 Inserir disco**

Procurar a VM no search no canto superior direito a VM que necessita disco, clique na maquina que deseja alterar as configurações de disco

Clique em alterar configurações da maquina virtual em Getting Started.

* 

Adicionar novo dispositivo

* 

Disco novo

* 

Altere o valor conforme a equipe de storage orientou

Relizei o ACCEPT das configurações

***

* **1.5 Alterando no sistema**

Realize o Login na maquina como root execute os seguintes comandos:

* **Ira reler a controladora SCSI para ver os novos discos**

<pre><code>[tjcellini@archlinux ~]$ fdisk -l > /tmp/old</code></pre>
<pre><code>[tjcellini@archlinux ~]$ cat /proc/partitions > /tmp/old_partitions</code></pre>

#### POS COMANDOS ACIMA, ADICIONAR DISCO NO VMWARE

#### AO ADICIONAR DISCO NO VMWARE, EXECUTE O COMANDO ABAIXO NO SERVIDOR VIA TERMINAL:

<pre><code>[tjcellini@archlinux ~]$ find /sys -type f -name scan | grep host | while read valor; do echo "- - -" >  $valor; done</code></pre>
<pre><code>[tjcellini@archlinux ~]$ fdisk -l > /tmp/new</code></pre>
<pre><code>[tjcellini@archlinux ~]$ cat /proc/partitions > /tmp/new_partitions</code></pre>
<pre><code>[tjcellini@archlinux ~]$ diff /tmp/new /tmp/old</code></pre>
<pre><code>[tjcellini@archlinux ~]$ diff /tmp/old_partitions /tmp/new_partitions</code></pre>

#### OUTRO METODO DE VERIFICAR SE UM /dev/sdX ESTA EM USO OU NAO:

<pre><code>[tjcellini@archlinux ~]$ lsof |grep sdX</code></pre>
<pre><code>[tjcellini@archlinux ~]$ dd if=/dev/sdX bs=1b count=2 | od -t x1z</code></pre>


* **1.6 Alterando a LVM**

#### Verificar qual Volume Group será necessário adicionar o novo disco

<pre><code>[tjcellini@archlinux ~]$ df -hTP</code></pre>

#### Visualizar o Volumegroup que pertence esse disco

<pre><code>[tjcellini@archlinux ~]$ vgs</code></pre>

#### Criando o PV - Disco fisico do volume

<pre><code>[tjcellini@archlinux ~]$ pvcreate /dev/sdX</code></pre>

#### Associando ao VG

<pre><code>[tjcellini@archlinux ~]$ vgextend VGNAME /dev/sdX</code></pre>

#### Extender a partição com LVM

<pre><code>[tjcellini@archlinux ~]$ lvextend -r -L +[TAMANHO pode usado G|M|K] -n /dev/mapper/+ o nome do LVOL a ser estendido</code></pre>

#### ATENÇÃO!!!

**Caso queira entregar todo o espaço do VG para o LVOL, executar o seguinte comando:**

<pre><code>[tjcellini@archlinux ~]$ lvextend -r -l +100%FREE -n /dev/mapper/+ o nome do LVOL a ser estendido</code></pre>

***

#### Para particionar um disco via linha de comando:

* **LVM**
<pre><code>[tjcellini@archlinux ~]$ parted -s /dev/mpath/<disk> mklabel msdos mkpart primary 1 100% set 1 LVM on</code></pre>

* **ASM**
<pre><code>[tjcellini@archlinux ~]$ parted -s /dev/mpath/asm_cardshd_data001 mklabel msdos mkpart primary 1 100%</code></pre>