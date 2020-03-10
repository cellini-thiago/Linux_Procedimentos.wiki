### Incluindo uma linha especifica no final de um arquivo.

> Como incluir a linha [**`mmsuper ALL=(root) NOPASSWD:/bin/su`**] dentro do arquivo [**`/etc/sudoers.d/mmsuper`**]. [**Lembrando que não será excluido e/ou substituido nenhum conteudo de dentro do mesmo**].

#### º Incluindo linha dentro do arquivo:
<pre><code>[root@linux ansible]# ansible arch -i inventory -m lineinfile -a "dest=/etc/sudoers.d/mmsuper line='mmsuper ALL=(root) NOPASSWD:/bin/su'"</code></pre>
#### Obs. [arch] refere-se ao nome do [grupo] do meu [inventory].

#### Exemplo:
<pre><code>[root@linux ansible]# vim /$HOME/inventory
[arch]
SERVER_NAME
SERVER_NAME
SERVER_NAME
SERVER_NAME
SERVER_NAME</code></pre>

Done!
