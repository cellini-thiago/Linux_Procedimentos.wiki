## Criar Partição LVM Utilizando Todo Espaço do Disco.

> Por default o comando FDISK limita a criação de partições em até 2.TB.

> Para criar partição com todo o espaço do disco, seguir passo abaixo:

* CRIANDO PARTIÇÃO COM TODO ESPAÇO DO DISCO: (ATENTAR-SE NO NOME DO DEVICE)

<code><pre># parted -s /dev/sdX mklabel gpt mkpart primary 0 100% set 1 LVM on</pre></code>

##### CASO QUEIRA CRIAR O FILESYSTEM DIRETO, SEM VG E LVOL, EXECUTAR COMANDO ABAIXO: (ATENTAR-SE NO NOME DO DEVICE E O TIPO DE SISTEMA DE ARQUIVO)
##### COMANDO ABAIXO NÃO É RECOMENDADO, EXECUTAR EM EXTREMA NECESSIDADE, APÓS COMANDO ACIMA, UTILIZAR O MODO LVM.
<code><pre># parted -s /dev/sdX mkpart primary 0 100% set 1 xfs on</pre></code>

Done!