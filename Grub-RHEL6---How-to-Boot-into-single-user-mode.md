## RHEL 6 : How to Boot into single user mode

### Passos

1. Quando o sistema for inicializado, você verá a contagem regressiva do GRUB, que é definida como 5 segundos por padrão.

![Kernel](https://cdn.thegeekdiary.com/wp-content/uploads/2016/10/GRUB-countdown.png)

2. Pressione “Esc” para interceptar esta contagem regressiva e entre no menu GRUB como mostrado abaixo:

![](https://cdn.thegeekdiary.com/wp-content/uploads/2016/10/GRUB-menu.png)

3. Selecione / destaque o kernel desejado usando as teclas de seta para cima / para baixo. Pressione 'e' para começar a editar o kernel desejado. No meu
caso, tenho apenas um kernel.

![](https://cdn.thegeekdiary.com/wp-content/uploads/2016/10/highlight-the-desired-kernel-in-GRUB.png)

4. Role para baixo até a linha “kernel…”. Esta linha informa ao GRUB qual kernel inicializar. Pressione 'e' novamente para editar esta linha. Vá para o final da linha (em vez disso, você também pode pressionar a para ir diretamente para o final da linha do kernel). Você pode adicionar o número **“1”** ou a palavra **“single”** ao final (para significar o modo de usuário único).

![](https://cdn.thegeekdiary.com/wp-content/uploads/2016/10/GRUB-single-user-mode.png)

5. Depois de concluir a alteração, pressione **Enter** para aceitar a edição. Em seguida, pressione **'b'** para inicializar usando aquele kernel e inicialize no nível de execução 1 (modo de usuário único). Isso inicializará o sistema no modo de usuário único, ou seja, o processo de inicialização será interrompido imediatamente após a execução de **rc.sysinit** e apresentará um shell **BASH** raiz.

Done!