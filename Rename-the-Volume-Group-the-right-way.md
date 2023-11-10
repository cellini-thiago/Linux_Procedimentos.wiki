### Renomear o Grupo de Volume da maneira correta!

* Primeiro, obtenha o nome atual do VG:
<pre><code>[root@srv-centos7 ~]# vgdisplay
  --- Volume group ---
  VG Name               volgroup_centos7
  System ID
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  9
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                7
  Open LV               7
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <31.75 GiB
  PE Size               4.00 MiB
  Total PE              8127
  Alloc PE / Size       5632 / 22.00 GiB
  Free  PE / Size       2495 / <9.75 GiB
  VG UUID               5goKK0-EJUm-G43B-kFh3-d0s2-WLxo-kQffrU</code></pre>

#### Execute estes 5 passos da seguinte forma:
* Renomear. O -v (verbose) não é realmente necessário.
<pre><code>[root@srv-centos7 ~]# vgrename -v old_name new_name</code></pre>

* Atualização /etc/fstab (substitua old_name por new_name)
<pre><code>[root@srv-centos7 ~]# vim /etc/fstab

:%s/old_name/new_name/g</code></pre>

* Atualize grub.cfg (substitua old_name por new_name)
<pre><code>[root@srv-centos7 ~]# vi /boot/grub2/grub.cfg</code></pre>

* Imagem de inicialização de backup, se desejável
<pre><code>[root@srv-centos7 ~]# cp /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r).img.bak</code></pre>

* Atualizar a imagem de inicialização
<pre><code>[root@srv-centos7 ~]# dracut -f -v /boot/initramfs-$(uname -r).img $(uname -r)</code></pre>

* Reinicializar. O [**-f**] switch (força) é necessário. Se não for incluído, o processo de desligamento será chamado e o sistema ficará aguardando a reinicialização. Se omitido, terá de utilizar Ctrl+Alt+Delete para reiniciar o computador (se tiver acesso físico ao mesmo).

<pre><code>[root@srv-centos7 ~]# systemctl reboot -f</code></pre>

* E agora a maneira mais fácil:
<pre><code>[root@srv-centos7 ~]# vgdisplay        # Get the current VG name</code></pre>

* Crie e atribua as variáveis: old_name (o nome atual do VG) e new_name (desejado novo nome do VG)
<pre><code>[root@srv-centos7 ~]# old_name=OLD-NAME-VG
[root@srv-centos7 ~]# new_name=NEW-NAME-VG</code></pre>

* Copie e cole todo esse bloco em seu terminal
<pre><code>[root@srv-centos7 ~]# vgrename -v $old_name $new_name;
sed -i "s/\/${old_name}-/\/${new_name}-/g" /etc/fstab;
sed -i "s/\([/=]\)${old_name}\([-/]\)/\1${new_name}\2/g" /boot/grub2/grub.cfg;
dracut -f -v /boot/initramfs-$(uname -r).img $(uname -r);</code></pre>

* Reinicie o servidor
<pre><code>[root@srv-centos7 ~]# systemctl reboot -f;</code></pre>

Done!

Para mais informações;

[https://forums.centos.org/viewtopic.php?t=62406](https://forums.centos.org/viewtopic.php?t=62406)