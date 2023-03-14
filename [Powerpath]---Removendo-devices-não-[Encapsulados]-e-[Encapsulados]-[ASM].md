### [POWERPATH] - REMOVENDO DEVICES NÃO [ENCAPSULADOS] E [ENCAPSULADOS] [ASM]

#### ATENÇÃO, OS NOMES DOS DEVICES SERÃO INFORMADOS PELO SOLICITANTE DA SR , NO CASO A EQUIPE DE [DATABASES].

**VALIDAR SE A MAQUINA É UM [CLUSTER], PARA VERIFICAR, EXECUTE OS SEGUINTES COMANDOS:**
<pre><code>[root@HOSTNAME1 tmp]# ps -ef | grep -v grep | grep -i smon</code></pre>
**CASO A MAQUINA TENHA [BANCO], É BEM PROVAVEL QUE AS MAQUINAS SÃO [CLUSTERS].**

**VERIFICAR SE EXISTE OUTRO SERVIDOR DENTRO DO [/etc/hosts] FORA O INFORMADO NA SR.**
<pre><code>[root@HOSTNAME1 tmp]# cat /etc/hosts</code></pre>
**CASO TENHA, OS DISCOS A SEREM REMOVIDOS SÃO [SHARED], SENDO ASSIM REMOVER NOS OUTROS NÓS DO [CLUSTERS].**

#### REMOVENDO OS DISCOS DO PRIMEIRO NÓ DO [CLUSTERS]:
#### UTILIZAR O FOR PARA REMOÇÃO DOS DISCOS:

#### ANTES DE REMOVER OS DISCOS, COLETAR OS [WWN] DOS POWERPATHS A SEREM REMOVIDOS, POIS SERÁ NECESSÁRIO PASSAR PARA A EQUIPE DE [STORAGE] REMOVER OS DEVICES CORRETO.
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC); do syminq -wwn -nodots | grep -i -w -E "$x" ; done</code></pre>

**VERIFICANDO A VOLUMETRIA DOS POWERPATHS A SEREM REMOVIDOS:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC); do syminq -nodots | grep -i -w -E "$x" ; done</code></pre>

**VERIFICANDO SE EXISTEM [PVS] CRIADOS COM OS DEVICES [ENCAPSULADOS] A SEREM REMOVIDOS:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC1); do pvs | grep -i -w -E "$x" ; done</code></pre>

**COLETANDO OS DEVICES NÃO [ENCAPSULADOS]:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_EMC); do powermt display dev=$x ; done</code></pre>

**VERIFICANDO SE EXISTEM [PVS] CRIADOS COM OS DEVICES NÃO [ENCAPSULADOS] A SEREM REMOVIDOS:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD1); do pvs | grep -i -w -E "$x" ; done</code></pre>

**VERIFICAR SE OS DEVICES ENCAPSULADOS ESTÃO EM USO.**
* **EXECUTAR COMANDO ABAIXO TANTO EM DEVICES [/dev/emcpowerxy] E /dev/emcpowerxy1]:**

<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC); do echo $x: ; lsof | grep -i -w -E "$x" ; echo ;done
[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC1); do echo $x: ; lsof | grep -i -w -E "$x" ; echo ;done

[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC); do echo $x: ; lsof -cu | grep -i -w -E "$x" ; echo ;done
[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC1); do echo $x: ; lsof -cu | grep -i -w -E "$x" ; echo ;done

[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC); do echo $x: ; iostat | grep -i -w -E "$x" ; echo ;done
[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC1); do echo $x: ; iostat | grep -i -w -E "$x" ; echo ;done</code></pre>

**VERIFICAR SE OS DEVICES NÃO ENCAPSULADOS ESTÃO EM USO.**
* **EXECUTAR COMANDO ABAIXO TANTO EM DEVICES [/dev/sdx] E [/dev/sdx1]:**

<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD); do lsof -cu | grep -i -w -E "$x" ; done
[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD); do iostat | grep -i -w -E "$x" ; done
[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD); do fuser $x ; done

[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD1); do lsof -cu | grep -i -w -E "$x" ; done
[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD1); do iostat | grep -i -w -E "$x" ; done
[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD1); do fuser $x ; done</code></pre>

### ATENÇÃO! NÃO REMOVER QUALQUER DEVICE QUE ESTIVER EM USO, NESSE CASO INFORMAR A EQUIPE DE [DATABASES] VERIFICAR E RETIRAR OS DEVICES DO BANCO.

#### POS VALIDAR QUE TODOS OS DEVICES ACIMA NÃO ESTEJAM EM USO, SEGUIR COM A REMOÇÃO DOS MESMOS.
#### PRIMEIRO DEVEMOS REMOVER OS DEVICES NÃO [ENCAPSULADOS]:

**VERIFICANDO SE OS DEVICES NÃO [ENCAPSULADOS] ESTÃO APRESENTADOS NO SERVIDOR:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD1); do ls -l $x ; done</code></pre>

**VERIFICAR A VOLUMETRIA DOS DEVICES NÃO [ENCAPSULADOS]:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_SD1); do lsblk | grep -i -w -E "$x" ; done</code></pre>

**DESASSOCIANDO OS DEVICES NÃO [ENCAPSULADOS] DO SERVIDOR:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD1); do blockdev --flushbufs $x ; done</code></pre>

**VERIFICAR SE OS DEVICES NÃO [ENCAPSULADOS] ESTÃO [ONLINE]**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_SSD); do cat /sys/block/$x/device/state ; done</code></pre>

**TORNANDO OS DEVICES NÃO [ENCAPSULADOS] [OFFLINE]:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_SSD); do echo "offline" > /sys/block/$x/device/state ; done</code></pre>

**DELETANDO OS DEVICES NÃO [ENCAPSULADOS] DO SERVIDOR:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_SSD); do echo "1" > /sys/block/$x/device/delete ; done</code></pre>

**VERIFICANDO SE OS DEVICES NÃO [ENCAPSULADOS] CONTINUAM APRESENTADOS NO SERVIDOR:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_SD1); do ls -l $x ; done
ls: cannot access /dev/sdr1: No such file or directory
ls: cannot access /dev/sds1: No such file or directory</code></pre>

* **CASO RETORNE ERRO ACIMA, SIGNIFICAR QUE OS DEVICES NÃO [ENCAPSULADOS] FORAM REMOVIDOS DO [S.O].**

#### REMOVENDO OS DEVICES [ENCAPSULADOS] DO [S.O]:

**DESASSOCIANDO OS DEVICES [ENCAPSULADOS] DO SERVIDOR:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_DEV_EMC); do blockdev --flushbufs $x; done</code></pre>

**REMOVENDO OS DEVICES [ENCAPSULADOS] DO SERVIDO:**
<pre><code>[root@HOSTNAME1 tmp]# for x in $(cat LIST_EMC); do powermt remove dev=$x; done</code></pre>

<pre><code>[root@HOSTNAME1 tmp]# powermt release
[root@HOSTNAME1 tmp]# powermt check
[root@HOSTNAME1 tmp]# powermt config
[root@HOSTNAME1 tmp]# powermt save</code></pre>

#### CASO O SERVIDOR SEJA [CLUSTER], EXECUTAR PROCEDIMENTO ACIMA EM TODOS OS NÓS.

Done!