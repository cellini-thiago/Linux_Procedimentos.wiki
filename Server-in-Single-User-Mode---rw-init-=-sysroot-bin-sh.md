## Como inicializar o servidor CentOS 8 / RHEL 8, substituindo a palavra 'ro' por “rw init=/sysroot/bin/sh”

> ### Método 2 Substituindo a palavra 'ro' por “rw init=/sysroot/bin/sh”

**Passo 1** Reinicie seu sistema CentOS 8 / RHEL 8 e interrompa a inicialização automática digitando a tecla de seta para cima e para baixo, então teremos a seguinte tela do grub.

* Escolha a primeira linha que inclui o kernel;

![https://www.linuxtechi.com/wp-content/uploads/2019/12/rhel8-grub-screen.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2019/12/rhel8-grub-screen.png?ezimgfmt=ng:webp/ngcb22)

**Passo 2** Pressione ' **e** ' para entrar no modo de edição e procure a linha que começa com a palavra ' **linux** ', substitua o “ **ro** ” por “ **rw init=/sysroot/bin/sh** ”

![https://www.linuxtechi.com/wp-content/uploads/2019/12/replace-ro-rhel8-grub.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2019/12/replace-ro-rhel8-grub.png?ezimgfmt=ng:webp/ngcb22)

* Pressione “ **Ctrl-x** ” para inicializar o sistema no modo de usuário único,

![https://www.linuxtechi.com/wp-content/uploads/2019/12/rhel8-single-user-mode-768x576.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2019/12/rhel8-single-user-mode-768x576.png?ezimgfmt=ng:webp/ngcb22)

**Passo 3** Monte o sistema de arquivos raiz usando o comando chroot;

<pre><code>:/# chroot /sysroot</code></pre>

* Vamos supor que você queira corrigir algumas entradas inválidas no arquivo fstab,

<pre><code>:/# vi /etc/fstab</code></pre>

* Faça as alterações necessárias no arquivo fstab, salve e saia

![https://www.linuxtechi.com/wp-content/uploads/2019/12/rhel8-grub-prompt-edit-fstab-768x576.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2019/12/rhel8-grub-prompt-edit-fstab-768x576.png?ezimgfmt=ng:webp/ngcb22)

* Depois de concluir as alterações e as etapas de solução de problemas, reinicie o sistema usando o seguinte comando;

<pre><code>:/# reboot -f</code></pre>

![https://www.linuxtechi.com/wp-content/uploads/2019/12/reboot-rhel8-after-changes-rescue-mode-768x576.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2019/12/reboot-rhel8-after-changes-rescue-mode-768x576.png?ezimgfmt=ng:webp/ngcb22)

**Note:** A maneira alternativa de reinicializar o sistema do modo de usuário único é executar o comando exit duas vezes.

Done!
