### Grub RHEL7 How to Boot into single user mode

#### Passos:

1. Primeiro reinicie sua máquina CentOS 7, uma vez que o processo de inicialização comece, aguarde o menu de inicialização do GRUB aparecer conforme mostrado na captura de tela abaixo.

![rhel7](https://www.tecmint.com/wp-content/uploads/2017/08/CentOS-7-Grub-Menu.png)

2. Em seguida, selecione sua versão do Kernel no item de menu grub e pressione a tecla e para editar a primeira opção de inicialização. Agora use a tecla de seta para baixo para encontrar a linha do kernel **(começa com “linux16“)**, então mude o argumento **r**o para **rw init=/sysroot/bin/sh** como mostrado na captura de tela abaixo.

![rhel7](https://www.tecmint.com/wp-content/uploads/2017/08/Edit-Grub-Boot-Options.png)

3. Depois de concluir a tarefa na etapa anterior, pressione **Ctrl-X** ou **F10** para inicializar no modo de usuário único (acessar um shell de emergência).

![rhel7](https://www.tecmint.com/wp-content/uploads/2017/08/CentOS-7-Emergency-Shell.png)

4. Agora monte o sistema de arquivos **raiz (/)** usando o seguinte comando.

<pre><code># chroot /sysroot/</code></pre>

Neste ponto, você pode executar todas as tarefas de manutenção do sistema de baixo nível necessárias. 

Quando terminar, reinicie o sistema usando este comando. 

<pre><code># reboot -f</code></pre>

Done!