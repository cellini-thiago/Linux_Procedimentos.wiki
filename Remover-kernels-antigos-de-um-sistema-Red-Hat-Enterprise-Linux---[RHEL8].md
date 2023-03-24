## Qual é o método adequado para remover kernels antigos de um sistema Red Hat Enterprise Linux

### Ambiente
* Red Hat Enterprise Linux 8

### Questão
* O método YUM versão 4 (baseado no projeto upstream) para remover kernels e manter apenas a versão mais recente e executar o kernel:DNF

<pre><code># yum remove --oldinstallonly</code></pre>

* Na página do manual:yum

<pre><code>    dnf [options] remove --oldinstallonly
           Removes old installonly packages, keeping only latest versions and  version  of  running
           kernel.</code></pre>

* No caso em que um número definido pelo usuário de kernels deve ser mantido (semelhante à funcionalidade para ), o seguinte pode ser usado. No exemplo abaixo, a intenção é manter os 3 pacotes installonly mais recentes:--countpackage-cleanup

<pre><code># yum remove $(yum repoquery --installonly --latest-limit=-3 -q)</code></pre>

* Na página do manual:yum

<pre><code>    --latest-limit <number>
           Limit the resulting set to <number> of latest packages for every package name and archi‐
           tecture.  If <number> is negative, skip <number> of  latest  packages.  For  a  negative
           <number> use the --latest-limit=<number> syntax.</code></pre>
           
* Para remover um único kernel específico, queremos direcionar o pacote kernel-core.

<pre><code># yum remove kernel-core-<VERSION></code></pre>

**Observação** : comando não é possível remover o kernel em execução. Se você remover o kernel específico do sistema, você precisará reiniciar o sistema com outro kernel para remover o kernel específico.yum



#### Causa raiz

* Os kernels são empacotados como RPMs. O comando subjacente pode ser usado para consultar e interagir com os kernels instalados em um sistema. No entanto, devido à natureza crítica do kernel para um sistema, as seguintes limitações devem ser observadas.rpm

#### Evite a remoção do kernel em execução

Isso pode causar falhas inesperadas, pois os módulos do kernel podem ser necessários para o kernel em execução durante o tempo de execução que ainda não estão carregados. A tentativa de carregar tal módulo que foi removido resultaria em um comportamento inconsistente do sistema e em uma possível falha. É sempre recomendável evitar a remoção do kernel em execução.

#### Durante as atualizações do sistema, no mínimo, dois kernels devem ser mantidos/instalados

O processo de atualização para um sistema migrar entre versões do kernel requer que vários scripts complexos sejam executados com êxito. No caso de haver uma falha encontrada em qualquer um, a atualização continuará, mas a instalação do kernel resultante pode falhar durante uma inicialização subsequente.

Recomenda-se manter (no mínimo) duas instalações do kernel e dependências associadas para permitir que um kernel de trabalho anterior seja selecionado durante a inicialização no caso de a versão padrão falhar.

* Com essas limitações em mente, o uso dos comandos subjacentes para remover versões do kernel não é recomendado. Os métodos acima baseados incluem salvaguardas baseadas nas limitações acima.rpmyum

Done.

[https://access.redhat.com/solutions/1227](https://access.redhat.com/solutions/1227)