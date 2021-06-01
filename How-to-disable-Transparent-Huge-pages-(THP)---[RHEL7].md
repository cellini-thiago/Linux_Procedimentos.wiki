## How to disable Transparent Huge pages (THP)

### Páginas enormes explícitas V / s páginas enormes transparentes
**Pode haver dois tipos de HugePages no sistema: Huge Pages explícitas que são alocadas explicitamente pelo parâmetro vm.nr_hugepages sysctl e Transparent Huge Pages que são alocadas automaticamente pelo kernel.**

### Verifique se o THP está habilitado
**“ Tuned.service ”** no CentOS / RHEL 7 defina **transparent_hugepage** para sempre por padrão. Mesmo se estiver desabilitado na linha de comando do kernel do grub, o serviço ajustado irá configurá-lo para **' sempre '** durante a inicialização. A saída do comando abaixo confirma se o THP está habilitado no sistema.

<pre><code># cat /sys/kernel/mm/transparent_hugepage/enabled
[always] madvise never</code></pre>

> **Note** : O Transparent Huge Pages não pode ser ativado / desativado em uma máquina em execução e requer uma reinicialização.

### Etapas para desativar o THP

1. Adicione a opção de parâmetro de kernel **“ transparent_hugepage=never ”** ao arquivo de configuração grub2. Anexe ou altere o parâmetro de kernel **“ transparent_hugepage=never ”** na opção **GRUB_CMDLINE_LINUX** no arquivo **/etc/default/grub.**

<pre><code># vi /etc/default/grub
GRUB_TIMEOUT=5
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="nomodeset crashkernel=auto rd.lvm.lv=vg_os/lv_root rd.lvm.lv=vg_os/lv_swap rhgb quiet transparent_hugepage=never"
GRUB_DISABLE_RECOVERY="true"</code></pre>

2. Reconstrua o arquivo /boot/grub2/grub.cfg executando o comando **grub2-mkconfig -o** . Antes de reconstruir o arquivo de configuração GRUB2, certifique-se de fazer um backup do /boot/grub2/grub.cfg existente.

**Em máquinas baseadas em BIOS**
<pre><code># grub2-mkconfig -o /boot/grub2/grub.cfg</code></pre>

**Em máquinas baseadas em UEFI**
<pre><code># grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg</code></pre>

3. Reinicialize o sistema e verifique se as opções estão em vigor.
<pre><code># shutdown -r now</code></pre>

4. Verifique se o parâmetro está definido corretamente
<pre><code># cat /proc/cmdline
BOOT_IMAGE=/vmlinuz-3.10.0-514.10.2.el7.x86_64 root=/dev/mapper/vg_os-lv_root ro nomodeset crashkernel=auto rd.lvm.lv=vg_os/lv_root rd.lvm.lv=vg_os/lv_swap rhgb quiet transparent_hugepage=never LANG=en_US.UTF-8</code></pre>

Done!