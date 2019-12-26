### ESTENDER [FILE SYSTEM RHEL4]

* Execute um [**syminq_old** ou **inq_old**] jogando o mesmo para um arquivo:

EXECUTE O  [**SYMINQ** /E OU **INQ** > **/VAR/TMP/OLD**]:
<pre><code>[root@rhel4] # syminq -nodots > /var/tmp/sym.old</code></pre>

VERIFICAR QUANTOS [**HOST**] EXISTEM DENTRO DA ESTRUTURA [**/SYS/CLASS/SCSI_HOST**]

<pre><code>[root@rhel4] # ls -l /sys/class/scsi_host
total 0
drwxr-xr-x  2 root root 0 Dec  5 21:20 host0
drwxr-xr-x  2 root root 0 Dec  5 21:20 host1
drwxr-xr-x  2 root root 0 Dec  5 21:20 host2
drwxr-xr-x  2 root root 0 Dec  5 21:20 host3
drwxr-xr-x  2 root root 0 Dec  5 21:20 host4
drwxr-xr-x  2 root root 0 Dec  5 21:20 host5
drwxr-xr-x  2 root root 0 Dec  5 21:20 host6
drwxr-xr-x  2 root root 0 Dec  5 21:20 host7</code></pre>

EXECUTE O [**ECHO**] ABAIXO PARA RECONHECER OS DISCOS:

<pre><code>[root@rhel4] # echo "- - -" > /sys/class/scsi_host/host0/scan
[root@rhel4] # echo "- - -" > /sys/class/scsi_host/host1/scan
[root@rhel4] # echo "- - -" > /sys/class/scsi_host/host2/scan
[root@rhel4] # echo "- - -" > /sys/class/scsi_host/host3/scan
[root@rhel4] # echo "- - -" > /sys/class/scsi_host/host4/scan
[root@rhel4] # echo "- - -" > /sys/class/scsi_host/host5/scan
[root@rhel4] # echo "- - -" > /sys/class/scsi_host/host6/scan
[root@rhel4] # echo "- - -" > /sys/class/scsi_host/host7/scan</code></pre>

ATUALIZAR E SALVAR AS CONFIGURAÇÕES EXECUTADAS ACIMA:

<pre><code>[root@rhel4] # powermt config
[root@rhel4] # powermt save</code></pre>

* Execute um [**syminq_new** ou **inq_new**] jogando o mesmo para um arquivo:

EXECUTE O  [**SYMINQ** /E OU **INQ** > **/VAR/TMP/NEW**]:
<pre><code>[root@rhel4] # syminq -nodots > /var/tmp/sym.new</code></pre>

COMPARE O [**SYMINQ** /E OU **INQ**] **OLD/NEW**

<pre><code>[root@rhel4] # diff /var/tmp/sym.old /var/tmp/sym.new
170c170
< /dev/sdfe      :ServeRA :Raid-1          :V1.0  :        :  143247360
> /dev/sdfe      :ServeRA :Raid-1          :V1.0  :        :  143247360
238a239
> /dev/emcpoweraq :EMC    :SYMMETRIX      :5876  :1001b75008 :    9720000</code></pre>

CRIAR PARTIÇÃO DO DISCO:
<pre><code>[root@rhel4] # fdisk /dev/emcpoweraq</code></pre>

CRIAR O [**PV**]

<pre><code>[root@rhel4] # pvcreate /dev/emcpoweraq1
  Physical volume "/dev/emcpoweraq1" successfully created</code></pre>

ESTENDER O [**VG**]

<pre><code>[root@rhel4] # vgextend ora10g_vg /dev/emcpoweraq1
  Volume group "ora10g_vg" successfully extended</code></pre>

VERIFICAR O [**FILE SYSTEM**]

<pre><code>[root@rhel4] # df -hTP /ora10g
Filesystem    Type    Size  Used Avail Use% Mounted on
/dev/mapper/ora10g_vg-ora10g_lvol ext3  19G  15G  2.8G  85% /ora10g</code></pre>

ESTENDER O [**LVOL**]:

<pre><code>[root@rhel4] # lvextend -l +100%FREE -n /dev/ora10g_vg/ora10g_lvol
  Extending logical volume ora10g_lvol to 27.80 GB
  Logical volume ora10g_lvol successfully resized</code></pre>

EXECUTE O [**RISIZE2FS**], POR SE TRATAR DE [**RHEL4**], O MESMO TEM QUE SER EXECUTADO MANUALMENTE.

<pre><code>[root@rhel4] # ext2online /dev/ora10g_vg/ora10g_lvol
ext2online v1.1.18 - 2001/03/18 for EXT2FS 0.5b</code></pre>

VERIFICANDO SE O [**FS**] FOI ESTENDIDO:

<pre><code>[root@rhel4] # df -hTP /ora10g
Filesystem    Type    Size  Used Avail Use% Mounted on
/dev/mapper/ora10g_vg-ora10g_lvol ext3  28G  15G  12G  56% /ora10g</code></pre>
FILE SYSTEM [**/ora10g**] ESTENDIDO!

Done!