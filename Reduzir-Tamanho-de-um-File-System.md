### Procedimentos para reduzir o tamanho de um FILE_SYSTEM

<pre><code># umount /raspberry
# fsck -f /dev/mapper/Vg_Arch-lv_raspberry
# resize2fs /dev/mapper/Vg_Arch-lv_raspberry 20G
# lvreduce -L 20G /dev/mapper/Vg_Arch-lv_raspberry
# mount /raspberry</code></pre>

### ATENÇÃO!! A QUANTIDADE "20GB", IRA ALTERAR O FILE SYSTEM "/raspberry" PARA "20GB", OU SEJA, SE O FILE SYSTEM "/raspberry" TEM "50GB", O MESMO PASSARÁ A TER SOMENTE "20GB".

* **REDUZIR A AREA DE SWAP DE 4GB PARA 2GB:**

<pre><code># swapoff /dev/mapper/snelnxb665_vg-swap
# fsck -f /dev/mapper/NAME_vg-swap
# resize2fs /dev/mapper/NAME_vg-swap 2G
# lvreduce -L 2G /dev/mapper/NAME_vg-swap
# mkswap /dev/mapper/NAME_vg-swap
# swapon /dev/mapper/NAME_vg-swap</code></pre>

Done!