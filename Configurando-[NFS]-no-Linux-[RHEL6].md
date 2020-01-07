### Configurando [NFS] no Linux

##### CONFIGURANDO MOUNT_POINT [NFS] 

* **SERVIDOR DE ORIGEM:** 
##### 1. VERIFICAR O NOME DO FILE SYSTEM A SER MONTADO NO SERVIDOR DE DESTINO:
<pre><code>[root@linuxrhel~] # df -hTP /fqa/UTL_BSCSIX
Filesystem                  Type  Size  Used Avail Use% Mounted on
/dev/mapper/fqa_vg-fqa_lvol ext4  9.8G   23M  9.2G   1% /fqa</code></pre>

##### 2. VERIFICAR SE O SERVIÇO DO [NFS] ESTA NO AR:
<pre><code>[root@linuxrhel~] # service nfs status
rpc.svcgssd is stopped
rpc.mountd (pid 2484) is running...
nfsd (pid 2500 2499 2498 2497 2496 2495 2494 2493) is running...
rpc.rquotad (pid 2479) is running...</code></pre>
##### SAÍDA DO COMANDO ACIMA MOSTRA QUE O SERVIÇO DO [NFS] ESTA NO AR.

##### 3. COMPARTILHAR DIRETÓRIO ADICIONAR A LINHA ABAIXO DENTRO DO [/etc/exports]:
<pre><code>[root@linuxrhel~] # vim /etc/exports
/fqa/UTL_RTXIX SERVER_NAME(rw,sync) OU /fqa/UTL_RTXIX SERVER_NAME(rw,no_root_squash,sync)</code></pre>

* **Importante**:

<pre><code>    Todos os compartilhamentos devem ser declarados no arquivo /etc/exports. E deve ser escrito dessa forma:
    /diretório estacao1(opcao1,opcao2)
    /diretório estacao1(opcao1,opcao2) estacao2(opcao1,opcao2)

    Onde opção pode ser:
    – ro: somente leitura
    – rw: leitura e gravação
    – sync: mantém a sincronia em tempo real (Síncrono)
    – async: faz transferência de forma assíncrona
    – noaccess: compartilha arquivos, mas não subdiretórios
    – no_root_squash: trata o usuário root remoto como usuário root local
    – root_squash: evita que o root cliente tenha direito de root sobre os diretórios do servidor.
    – no_subtree_check: desabilita a verificação de estados de arquivos dentro de um filesystem.
    – subtree_check: habilita esta verificação.

    Exemplos:
    /arquivos 10.0.17.100(rw,sync,no_subtree_check)
    /arquivos 10.0.17.*(rw,sync,no_subtree_check)
    /arquivos *(rw,sync,no_subtree_check)
    /arquivos 10.0.17.100(rw,sync,no_subtree_check) 10.0.17.1(ro,no_subtree_check)

    Observação:
    É bom lembrar que independente da opção ro ou rw, a permissão do diretório no servidor deve ou não permitir a gravação. Altere isso com o comando chmod.

    Fonte: [http://dailson.blogspot.com.br/2009/11/implementando-um-servidor-nfs-network.html]</code></pre>

##### 4. EXPORTAR AS CONFIGURAÇÕES:
<pre><code>[root@linuxrhel~] # exportfs -a</code></pre>

* **SERVIDOR DE DESTINO**:
##### 5. VALIDAR SE O SERVIÇO DO [NFS] ESTA NO AR:
<pre><code>[root@linuxrhel~] # service nfs status
rpc.svcgssd is stopped
rpc.mountd (pid 24613) is running...
nfsd (pid 24629 24628 24627 24626 24625 24624 24623 24622) is running...
rpc.rquotad (pid 24608) is running...</code></pre>
##### SAÍDA DO COMANDO ACIMA MOSTRA QUE O SERVIÇO DO [NFS] ESTA NO AR.

##### 6. CRIAR PONTO DE MONTAGEM:
<pre><code>[root@linuxrhel/] # mkdir -p /fqa/UTL_BSCSIX</code></pre>

##### 7. ADICIONANDO ENTRADA NO ARQUIVO [fstab]:
<pre><code>[root@linuxrhel/] # vim /etc/fstab
snelnxc180:/fqa/UTL_BSCSIX                /fqa/UTL_BSCSIX               nfs     rw              0 0</code></pre>

##### 8. MONTAR O [NFS]:
<pre><code>[root@linuxrhel/] # mount -a</code></pre>

##### 9. VALIDAR SE O MESMO FOI MONTADO CORRETAMENTE:
<pre><code>[root@linuxrhel~] # df -hTP /fqa/UTL_BSCSIX
Filesystem                 Type  Size  Used Avail Use% Mounted on
SERVER_NAME:/fqa/UTL_BSCSIX nfs   9.8G   23M  9.2G   1% /fqa/UTL_BSCSIX</code></pre>
##### FEITO, [NFS] MONTADO COM ÊXITO.

Done!