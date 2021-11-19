### THP-RHEL-6-DISABLE

* #### VALISAR SE O "THP" ESTA ATIVO:
<pre><code># cat /sys/kernel/mm/transparent_hugepage/enabled
[always] madvise never</code></pre>


**SAÍDA DO COMANDO ACIMA MOSTRA QUE O "THP" ESTA ATIVO.**

* #### DESATIVANDO O "THP":
<pre><code># vim /etc/grub.conf
default=0
timeout=5
splashimage=(hd0,0)/grub/splash.xpm.gz
hiddenmenu
title Red Hat Enterprise Linux 6 (2.6.32-504.el6.x86_64)
        root (hd0,0)
        kernel /vmlinuz-2.6.32-504.el6.x86_64 ro root=/dev/mapper/vg_os-lv_os rd_NO_LUKS LANG=en_US.UTF-8 rd_NO_MD SYSFONT=latarcyrheb-sun16 crashkernel=auto rd_LVM_LV=vg_os/lv_os  KEYBOARDTYPE=pc KEYTABLE=us rd_NO_DM rhgb quiet transparent_hugepage=never
        initrd /initramfs-2.6.32-504.el6.x86_64.img</code></pre>

#### INCLUIR A SEGUINTE FRASE "transparent_hugepage=never" NO FINAL DA LINHA QUE CONTEM A PALAVRA "KERNEL", CONFORM EXEMPLO ACIMA.
#### OBS.: CASO EXISTA MAIS DE UMA LINHA COM A PALAVRA "KERNEL", INCLUIR A FRASE "transparent_hugepage=never" EM TODAS ELAS.

* #### APOS POCEDIMENTO ACIMA, REINICIAR O SERVIDOR:
<pre><code># shutdown -r now</code></pre>

* #### APOS O SERVIDOR INICIALIZAR, VALIDAR SE O "THP" FOI DESABILITADO:

<pre><code># cat /sys/kernel/mm/transparent_hugepage/enabled
always madvise [never]</code></pre>

#### THP DESABILITADO COM ÊXITO.

Done.