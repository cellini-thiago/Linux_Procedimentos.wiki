> Quando se deparar com o status [ **DICONNECTED** ] nos servidores no [ **VMWARE** ], executar o seguinte procedimento:

* Verificar o nome do [ **HOST** ] que a [ **VMWARE** ] esta.

* Dentro do [ **VMWARE** ] selecione a aba [ **SUMMARY** ] e verifique o no do [ **HOST** ].

* Em nosso exemplo, usaremos o servidor [ **server-name.local (disconnected)** ] e o [ **HOST** ] desse server é o [ **vmware-blade39.local** ].

* Ao identificar o no do [ **HOST** ], logue no mesmo via ssh com o user [ **root** ].

* Pos logar no [ **HOST - vmware-blade39** ], execute o seguinte comando:

<pre><code>[root@vmware-blade39:~] services.sh restart</code></pre>

* Aguardar ate o final do processo. Atenção, processo demora para finalizar, aguardar ate o fim do processo.

#### ATENÇAO!!! AS VEZES ESSE PROCEDIMENTO NÃO RESOLVE O PROBLEMA, NESSE CASO VERIFIQUE COM O EQUIPE DE [ VMWARE ].