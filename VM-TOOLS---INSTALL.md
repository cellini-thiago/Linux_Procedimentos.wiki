**1**. Verifique se sua máquina virtual Linux está ligada.

**2**. Se estiver executando uma interface [ **GUI** ], abra um shell de comando.

**3**. **Observação**: Faça logon como usuário [ **root** ] ou use o comando sudo para concluir cada uma destas etapas.

**4**. No [ **VMWARE** ] Clique em [ **VM** ] no menu da máquina virtual, clique em [ **Guest > Install/Upgrade VMware Tools** ] e clique em [ **OK** ].

OBS.: ANTES DE ATUALIZAR O VMTOOLS, VEJA QUAL VERSÃO QUE O MESMO ESTÁ:

* Verifique para qual versão o VMTools foi atualizado:
<pre><code> vmware-tools-distrib]# vmtoolsd --version
VMware Tools daemon, version 9.4.11.42879 (build-2400950)</code></pre>

**5**. Para criar um ponto de montagem, execute:

<pre><code>[root@server_name mnt]# mkdir /mnt/cdrom
[root@server_name mnt]# mount /dev/cdrom /mnt/cdrom
mount: block device /dev/sr0 is write-protected, mounting read-only</code></pre>

<pre><code>root@server_name mnt]# ll
total 2
dr-xr-xr-x 2 root root 2048 Oct 13  2018 cdrom

[root@server_name mnt]# cd cdrom/

[root@server_name cdrom]# ll
total 56064
-r-xr-xr-x 1 root root     1975 Oct 13  2018 manifest.txt
-r-xr-xr-x 1 root root     4413 Oct 13  2018 run_upgrader.sh
-r--r--r-- 1 root root 55611569 Oct 13  2018 VMwareTools-10.3.5-10430147.tar.gz
-r-xr-xr-x 1 root root   872044 Oct 13  2018 vmware-tools-upgrader-32
-r-xr-xr-x 1 root root   918184 Oct 13  2018 vmware-tools-upgrader-64

[root@server_name cdrom]# cp -p VMwareTools-10.3.5-10430147.tar.gz /tmp/

[root@server_name cdrom]# cd /tmp/

[root@server_name tmp]# ll

[root@server_name tmp]# gzip -d VMwareTools-10.3.5-10430147.tar.gz
[root@server_name tmp]# tar -xvf VMwareTools-10.3.5-10430147.tar</code></pre>

<pre><code>[root@server_name tmp]# cd vmware-tools-distrib
[root@server_name vmware-tools-distrib]# ll
total 392
drwxr-xr-x  2 root root   4096 Oct 13  2018 bin
drwxr-xr-x  5 root root   4096 Oct 13  2018 caf
drwxr-xr-x  2 root root   4096 Oct 13  2018 doc
drwxr-xr-x  5 root root   4096 Oct 13  2018 etc
-rw-r--r--  1 root root 142493 Oct 13  2018 FILES
-rw-r--r--  1 root root   2538 Oct 13  2018 INSTALL
drwxr-xr-x  2 root root   4096 Oct 13  2018 installer
drwxr-xr-x 14 root root   4096 Oct 13  2018 lib
drwxr-xr-x  3 root root   4096 Oct 13  2018 vgauth
-rwxr-xr-x  1 root root 224636 Oct 13  2018 [ vmware-install.pl ]</code></pre>

<pre><code>[root@server_name vmware-tools-distrib]# ./vmware-install.pl --default
A previous installation of VMware Tools has been detected.


The previous installation was made by the tar installer (version 4).


Keeping the tar4 installer database format.


You have a version of VMware Tools installed.  Continuing this install will
first uninstall the currently installed version.  Do you wish to continue?
(yes/no) [yes]
INPUT: [yes]  default


Uninstalling the tar installation of VMware Tools.


Stopping services for vmware-tools


initctl: Unknown instance:
The removal of VMware Tools 9.4.15 build-2827462 for Linux completed
successfully.


Installing VMware Tools.


In which directory do you want to install the binary files?
[/usr/bin]
INPUT: [/usr/bin]  default


What is the directory that contains the init directories (rc0.d/ to rc6.d/)?
[/etc/rc.d]
INPUT: [/etc/rc.d]  default


What is the directory that contains the init scripts?
[/etc/rc.d/init.d]
INPUT: [/etc/rc.d/init.d]  default


In which directory do you want to install the daemon files?
[/usr/sbin]
INPUT: [/usr/sbin]  default


In which directory do you want to install the library files?
[/usr/lib/vmware-tools]
INPUT: [/usr/lib/vmware-tools]  default


The path "/usr/lib/vmware-tools" does not exist currently. This program is
going to create it, including needed parent directories. Is this what you want?
[yes]
INPUT: [yes]  default


In which directory do you want to install the common agent library files?
[/usr/lib]
INPUT: [/usr/lib]  default


In which directory do you want to install the common agent transient files?
[/var/lib]
INPUT: [/var/lib]  default


In which directory do you want to install the documentation files?
[/usr/share/doc/vmware-tools]
INPUT: [/usr/share/doc/vmware-tools]  default


The path "/usr/share/doc/vmware-tools" does not exist currently. This program
is going to create it, including needed parent directories. Is this what you
want? [yes]
INPUT: [yes]  default


The installation of VMware Tools 10.3.5 build-10430147 for Linux completed
successfully. You can decide to remove this software from your system at any
time by invoking the following command: "/usr/bin/vmware-uninstall-tools.pl".


Before running VMware Tools for the first time, you need to configure it by
invoking the following command: "/usr/bin/vmware-config-tools.pl". Do you want
this program to invoke the command for you now? [yes]
INPUT: [yes]  default


Initializing...


Making sure services for VMware Tools are stopped.



Found a compatible pre-built module for vmci.  Installing it...



Found a compatible pre-built module for vsock.  Installing it...



The module vmxnet3 has already been installed on this system by another
installer or package and will not be modified by this installer.


The module pvscsi has already been installed on this system by another
installer or package and will not be modified by this installer.


The module vmmemctl has already been installed on this system by another
installer or package and will not be modified by this installer.


The VMware Host-Guest Filesystem allows for shared folders between the host OS
and the guest OS in a Fusion or Workstation virtual environment.  Do you wish
to enable this feature? [no]
INPUT: [no]  default


Found a compatible pre-built module for vmxnet.  Installing it...


The vmblock enables dragging or copying files between host and guest in a
Fusion or Workstation virtual environment.  Do you wish to enable this feature?
[no]
INPUT: [no]  default


VMware automatic kernel modules enables automatic building and installation of
VMware kernel modules at boot that are not already present. This feature can
be enabled/disabled by re-running vmware-config-tools.pl.



Would you like to enable VMware automatic kernel modules?
[no]
INPUT: [no]  default



Disabling timer-based audio scheduling in pulseaudio.


Do you want to enable Guest Authentication (vgauth)? Enabling vgauth is needed
if you want to enable Common Agent (caf). [yes]
INPUT: [yes]  default


Do you want to enable Common Agent (caf)? [no]
INPUT: [no]  default



Detected X server version 1.17.4



Distribution provided drivers for Xorg X server are used.


Skipping X configuration because X drivers are not included.


Creating a new initrd boot image for the kernel.
Generating the key and certificate files.
Successfully generated the key and certificate files.
vmware-tools start/running
The configuration of VMware Tools 10.3.5 build-10430147 for Linux for this
running kernel completed successfully.


You must restart your X session before any mouse or graphics changes take
effect.


To enable advanced X features (e.g., guest resolution fit, drag and drop, and
file and text copy/paste), you will need to do one (or more) of the following:
1. Manually start /usr/bin/vmware-user
2. Log out and log back into your desktop session
3. Restart your X session.


Enjoy,


--the VMware team


Found VMware Tools CDROM mounted at /mnt/cdrom. Ejecting device /dev/sr0 ...</code></pre>

**6**. Verificar se o [ **vmtoolsd** ] esta rodando:
<pre><code>[root@server_name vmware-tools-distrib]# ps -ef | grep vm
root       390     2  0  2018 ?        00:00:00 [vmw_pvscsi_wq_2]
root       392     2  0  2018 ?        00:00:00 [vmw_pvscsi_wq_3]
root       795     1  0 22:28 ?        00:00:00 /usr/sbin/vmtoolsd
root       849     1  0 22:28 ?        00:00:00 /usr/lib/vmware-vgauth/VGAuthService -s
grid      1045     1  0 22:21 ?        00:00:00 /u02/app/grid/product/12.1.0.2/bin/evmd.bin
grid      1070  1045  0 22:21 ?        00:00:00 /u02/app/grid/product/12.1.0.2/bin/evmlogger.bin -o /u02/app/grid/product/12.1.0.2/log/[HOSTNAME]/evmd/evmlogger.info -l /u02/app/grid/product/12.1.0.2/log/[HOSTNAME]/evmd/evmlogger.log
root      1315  6813  0 22:29 pts/1    00:00:00 grep vm
root      1949     2  0  2018 ?        00:11:43 [vmmemctl]
root     21330     2  0  2018 ?        00:00:00 [vmw_pvscsi_wq_4]</code></pre>
* Saida do comando acima mostra que o [ **vmtoolsd** ] esta rodando.

* Verifique para qual versão o VMTools foi atualizado:
<pre><code> vmware-tools-distrib]# vmtoolsd --version
VMware Tools daemon, version 10.3.26.1882 (build-22085142)</code></pre>


**7**. Desmontar o File System temporario [ **/umount /mnt/cdrom** ]
* Nesse caso o [ **umount** ] foi realizado automaticamente. 

<pre><code>[root@server_name /]# df -hTP
Filesystem                          Type   Size  Used Avail Use% Mounted on
/dev/mapper/NAME_vg-root       ext4   4.8G  730M  3.9G  16% /
tmpfs                               tmpfs   26G  631M   25G   3% /dev/shm
/dev/sda1                           ext4   488M  106M  358M  23% /boot
/dev/mapper/NAME_vg-home       ext4   976M  1.8M  923M   1% /home
/dev/mapper/NAME_vg-opt        ext4   4.8G  426M  4.2G  10% /opt
/dev/mapper/NAME_vg-tmp        ext4   2.0G  467M  1.4G  26% /tmp
/dev/mapper/NAME_vg-usr        ext4   4.8G  2.9G  1.8G  63% /usr
/dev/mapper/NAME_vg-var        ext4   9.8G  1.5G  7.8G  16% /var
/dev/mapper/u01_vg-u01_lvol         ext4    59G  9.6G   47G  18% /u01
/dev/mapper/u02_vg-u02_lvol         ext4    30G   18G   11G  63% /u02
/dev/mapper/orahome_vg-orahome_lvol ext4   9.7G   42M  9.2G   1% /orahome
/dev/mapper/oem_vg-oem_lvol         ext4   9.7G  2.2G  7.1G  24% /agentoem
/dev/mapper/data_vg-data_lvol       ext4    50G   52M   47G   1% /data</code></pre>

Done!

* **PRINTAR A TELA DO VMWEARE COM O VMTOOLS INSTALADO E ENVIAR POR EMAIL AO SOLICITANTE**
