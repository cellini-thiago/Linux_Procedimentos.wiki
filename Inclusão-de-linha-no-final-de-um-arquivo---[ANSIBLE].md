### Incluindo uma linha especifica no final de um arquivo.

> Como incluir a linha [**`mmsuper ALL=(root) NOPASSWD:/bin/su`**] dentro do arquivo [**`/etc/sudoers.d/mmsuper`**]. [**Lembrando que não será excluido e/ou substituido nenhum conteudo de dentro do mesmo**].

#### º Incluindo linha dentro do arquivo:
<pre><code>[root@linux ansible]# ansible -m lineinfile -a "dest=/etc/sudoers.d/mmsuper line='mmsuper ALL=(root) NOPASSWD:/bin/su'" cellini</code></pre>
#### Obs. [cellini] refere-se ao nome do [grupo] do meu [inventory]. Lembrando que o mesmo tem que ser incluso na seguinte estrutura, dentro do seguinte arquivo [/etc/ansible/hosts].

#### Exemplo:
<pre><code>[root@linux ansible]# vim /etc/ansible/hosts
[cellini]
SERVER_NAME
SERVER_NAME
SERVER_NAME
SERVER_NAME
SERVER_NAME</code></pre>

Done!
