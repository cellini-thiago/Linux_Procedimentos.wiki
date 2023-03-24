## Qual é o método adequado para remover kernels antigos de um sistema Red Hat Enterprise Linux

### Ambiente
* Red Hat Enterprise Linux 5
* Red Hat Enterprise Linux 6
* Red Hat Enterprise Linux 7
* Red Hat Enterprise Linux 8
* Red Hat Enterprise Linux 9

### Questão
* Como posso remover pacotes antigos do kernel de um sistema Red Hat Enterprise Linux?
* Dois pacotes de kernel estão aparecendo no meu sistema, como remover o pacote de kernel mais antigo?

### Resolução
#### Red Hat Enterprise Linux 5, 6 e 7

* O comando pode ser usado como mostrado abaixo:package-cleanup
<pre><code># package-cleanup --oldkernels</code></pre>

* Na página do manual:package-cleanup
<pre><code>  --oldkernels        Remove old kernel and kernel-devel packages

  --count=KERNELCOUNT
                      Number of kernel packages to keep on the system
                     (default 2)</code></pre>

* O número de kernels deixados no lugar em um sistema pode ser selecionado usando o sinalizador como mostrado. No exemplo abaixo, a intenção é manter 3 kernels instalados no sistema e remover quaisquer outros.--count

<pre><code># package-cleanup --oldkernels --count=3</code></pre>

Done.