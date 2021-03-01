### O que são páginas enormes

> HugePages é um recurso integrado ao kernel do Linux com a versão 2.6. Esse recurso basicamente fornece a alternativa ao tamanho de página de 4K (16K para IA64), fornecendo páginas maiores. HugePages é um método para ter páginas maiores, onde é útil para trabalhar com memória muito grande.

**Configure enormes páginas usando o vm.nr_hugepages ajustável do kernel**

* **1. Edite o arquivo /etc/sysctl.conf e especifique o número de largepages no parâmetro nr_hugepages . A entrada faz com que o parâmetro persista durante as reinicializações, mas não entra em vigor até que você execute o comando 'sysctl -p' descrito na próxima etapa.**

<pre><code># vi /etc/sysctl.conf
vm.nr_hugepages = 10</code></pre>

* **2. Execute o comando 'sysctl -p' para habilitar o parâmetro largepages.**

<pre><code># sysctl -p
...
vm.nr_hugepages = 10</code></pre>

> **Nota : Recomenda-se reiniciar o sistema após configurar o largepages, pois as chances de ter memória contígua livre (para alocação de enormes páginas) são muito maiores quando um sistema é iniciado.**

**Para verificar a configuração do parâmetro largepages, use um dos 2 métodos fornecidos abaixo:**

* **1. Verifique o arquivo /proc/meminfo:**

<pre><code># cat /proc/meminfo | grep Huge
HugePages_Total: 10
HugePages_Free: 10
HugePages_Rsvd: 0
Hugepagesize: 2048 kB
onde:
HugePages_Total - o tamanho do conjunto de páginas enormes.
HugePages_Free - o número de páginas enormes no pool que ainda não foram usadas.
HugePages_Rsvd - o número de páginas enormes comprometidas para serem alocadas do pool, mas nenhuma alocação ainda foi feita.

HugePages_Surp - é a abreviação de “excedente” e é o número de páginas enormes no pool acima do valor em /proc/sys/vm/nr_hugepages. O número máximo de páginas enormes excedentes é controlado por /proc/sys/vm/nr_overcommit_hugepages.</code></pre>

* **2. Use o comando sysctl :**

<pre><code># sysctl a | grep nr_hugepages
vm.nr_hugepages = 10</code></pre>
Como calcular páginas enormes

**As páginas enormes usadas podem ser calculadas pelo método abaixo. Use os valores da saída de 'cat /proc/meminfo' na fórmula abaixo.**

<pre><code>HugePages_Total - HugePages_Free = HugePages_Used</code></pre>