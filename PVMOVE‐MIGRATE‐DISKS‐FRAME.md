### PVMOVE-MIGRATE-DISKS-FRAME

> OBS.: Procedimento abaixo serve para qualquer versão do Red-Hat.

1. EXTENDE O VOLUME
<pre><code>[root@archlinux ~]# vgextend archlinuxvg /dev/sdf1</code></pre>

2. VALIDA O TAMANHO LIVRE
<pre><code>[root@archlinux ~]# pvs -o+pv_used</code></pre>

3. MIGRAÇÃO POR PV O MENOS [-B] É DE BACKGROUND
<pre><code>[root@archlinux ~]# pvmove -b /dev/sdc1(origem) /dev/sdf1(destino)</code></pre>

4. ESTE COMANDO MONITORA DE 5 EM 5 SEGUNDOS
<pre><code>[root@archlinux ~]# pvmove -i5 /dev/sdf1</code></pre>

5. DEPOIS DE MIGRADO REMOVE O DISCO VELHO DO CLUSTER
<pre><code>[root@archlinux ~]# vgreduce archlinuxvg /dev/sdc1</code></pre>

PARA DISCO DE S.O MELHOR NÃO FAZER, SOMENTE EM DISCO DE DADOS... 

...SÓ VALIDA EM UM AMBIENTE DE TESTE PARA VC VER SE PEGOU O COMPORTAMENTO...PQ AÍ É SÓ MANDAR O COMANDO E NO OUTRO DIA REMOVER O DISCO ANTIGO... SÓ SEMPRE VALIDA COM PVS -O+PV_USED PARA GARANTIR QUE O DISCO ESTÁ FÁCIL ANTES DE REMOVER.

DONE! 
Cellini.
***
