### PARTED-RESIZE-DISK-BOOT

#### NESSE EXEMPLO PRECISAMOS REDUZIR O DISCO DE BOOT PARA ESTENDER O /VAR;

* VALIDAR O TAMANHO DO /VAR;

<pre><code>[root@azrlnx0542 ~]# df -hTP /var/
Filesystem               Type  Size  Used Avail Use% Mounted on
/dev/mapper/rootvg-varlv xfs   8.0G  4.4G  3.7G  55% /var</code></pre>

* VERIFICAR O ESPAÇO LIVRE NO VG;

<pre><code>[root@azrlnx0542 ~]# vgs
  VG            #PV #LV #SN Attr   VSize    VFree
  cloudpoint_vg   1   1   0 wz--n- <128.00g   4.00m
  rootvg          1   6   0 wz--n-  <63.02g <24.02g
  swap_vg         1   1   0 wz--n- <100.00g</code></pre>  

<pre><code>[root@azrlnx0542 ~]# lsblk
NAME                              MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda                                 8:0    0  128G  0 disk
├─sda1                              8:1    0  500M  0 part /boot
├─sda2                              8:2    0   63G  0 part
│ ├─rootvg-tmplv                  253:2    0    2G  0 lvm  /tmp
│ ├─rootvg-usrlv                  253:3    0   10G  0 lvm  /usr
│ ├─rootvg-homelv                 253:4    0    1G  0 lvm  /home
│ ├─rootvg-varlv                  253:5    0    8G  0 lvm  /var
│ ├─rootvg-rootlv                 253:6    0    2G  0 lvm  /
│ └─rootvg-swap                   253:7    0   16G  0 lvm  [SWAP]
├─sda14                             8:14   0    4M  0 part
└─sda15                             8:15   0  495M  0 part /boot/efi
sdb                                 8:16   0  128G  0 disk
└─sdb1                              8:17   0  128G  0 part
  └─cloudpoint_vg-cloudpoint_lvol 253:1    0  128G  0 lvm  /cloudpoint
sdc                                 8:32   0  100G  0 disk
└─sdc1                              8:33   0  100G  0 part
  └─swap_vg-swap2                 253:0    0  100G  0 lvm  [SWAP]</code></pre>
  
* REALIZAR O RESIZE ATRAVÉS DO COMANDO "parted";

<pre><code>[root@azrlnx0542 ~]# parted /dev/sda
GNU Parted 3.2
Using /dev/sda
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) resizepart
Warning: Not all of the space available to /dev/sda appears to be used, you can fix the GPT to use all of the space (an
extra 134217728 blocks) or continue with the current setting?
Fix/Ignore? [[[ <<< F >>> ]]]
Partition number? [[[ <<< 2 >>> ]]]
End?  [68.7GB]? [[[ <<< 100% >>> ]]]
(parted) print
Model: Msft Virtual Disk (scsi)
Disk /dev/sda: 137GB
Sector size (logical/physical): 512B/4096B
Partition Table: gpt
Disk Flags:

Number  Start   End     Size    File system  Name                  Flags
14      1049kB  5243kB  4194kB                                     bios_grub
15      5243kB  524MB   519MB   fat16        EFI System Partition  boot, esp
 1      525MB   1050MB  524MB   xfs
 2      1050MB  137GB   136GB                                      lvm

(parted) q
Information: You may need to update /etc/fstab.</code></pre>

<pre><code>[root@azrlnx0542 ~]# pvresize /dev/sda2
  Physical volume "/dev/sda2" changed
  1 physical volume(s) resized or updated / 0 physical volume(s) not resized</code></pre>

<pre><code>[root@azrlnx0542 ~]# vgs
  VG            #PV #LV #SN Attr   VSize    VFree
  cloudpoint_vg   1   1   0 wz--n- <128.00g   4.00m
  rootvg          1   6   0 wz--n- <127.02g <88.02g
  swap_vg         1   1   0 wz--n- <100.00g      0</code></pre>

* UTILIZAR O ESPAÇO FREE PARA ESTENDER UM FS, NESSE CASO SERA O /VAR;
<pre><code>[root@azrlnx0542 ~]# lvextend -r -L +42GB -n /dev/mapper/rootvg-varlv</code></pre>

<pre><code>[root@azrlnx0542 ~]# df -hTP /var/
Filesystem               Type  Size  Used Avail Use% Mounted on
/dev/mapper/rootvg-varlv xfs    50G  4.7G   46G  10% /var</code></pre>

Done!

Cellini.