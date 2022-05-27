## Como inicializar o servidor CentOS 8 / RHEL 8 no modo de usuário único - Modo “rd.break”

> ### Método 1 Usando a palavra-chave “rd.break”

**Passo: 1** - Reinicialize seu servidor CentOS 8 ou RHEL 8 e vá para a tela do carregador de inicialização grub interrompendo a inicialização automática e escolha a primeira linha que inclui o kernel (caso você tenha várias linhas de kernel, escolha a apropriada que se adapte ao seu ambiente). Abaixo está a tela do carregador de inicialização do CentOS 8;

![https://www.linuxtechi.com/wp-content/uploads/2019/12/CentOS8-Bootloader-Screen.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2019/12/CentOS8-Bootloader-Screen.png?ezimgfmt=ng:webp/ngcb22)

**Passo: 2** - Pressione ' **e** ' para entrar no modo de edição e então vá até o final da linha que começa com a palavra ' **linux** ', digite a palavra chave “ **rd.break** ”

![https://www.linuxtechi.com/wp-content/uploads/2019/12/insert-rd-break-keyword-centos8-grub.png?ezimgfmt=ng%3Awebp%2Fngcb22%2Frs%3Adevice%2Frscb22-1](https://www.linuxtechi.com/wp-content/uploads/2019/12/insert-rd-break-keyword-centos8-grub.png?ezimgfmt=ng%3Awebp%2Fngcb22%2Frs%3Adevice%2Frscb22-1)

Agora pressione ' **Ctrl-x*** ' para inicializar o sistema no modo de usuário único, então teremos a tela abaixo;

![https://www.linuxtechi.com/wp-content/uploads/2019/12/single-user-mode-prompt-centos8-768x576.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2019/12/single-user-mode-prompt-centos8-768x576.png?ezimgfmt=ng:webp/ngcb22)

**Passo: 3** Remonte o **/sysroot** no modo de leitura e gravação **(rw)**

Execute os seguintes comandos para montar o sistema de arquivos **sysroot** em **rw,**

<pre><code>switch_root:/# mount -o remount,rw /sysroot
switch_root:/# chroot /sysroot
sh-4.4#</code></pre>

* Como podemos ver acima, obtivemos o prompt do **shell** **'sh'**, agora o usuário root pode executar os comandos.

* Vamos supor que queremos recuperar a senha do **root** redefinindo-a, então execute os seguintes comandos um após o outro;

<pre><code>sh-4.4# echo “ P@ssW0rD @123#” | passwd --stdin root
sh-4.4# toque /.autorelabel</code></pre>

* Depois de terminar a redefinição de senha, execute o comando abaixo para reinicializar seu sistema;

<pre><code>sh-4.4# reboot -f</code></pre>
![https://www.linuxtechi.com/wp-content/uploads/2019/12/commands-single-user-mode-centos8-rhel8-768x576.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2019/12/commands-single-user-mode-centos8-rhel8-768x576.png?ezimgfmt=ng:webp/ngcb22)

Done!


