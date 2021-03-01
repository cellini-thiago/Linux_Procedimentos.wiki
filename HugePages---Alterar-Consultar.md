#### HugePages - Alterar/Consultar

* **Pra saber o HugePages em GB:**

<pre><code>[root@linux~]# grep -i huge /proc/meminfo
AnonHugePages:      8192 kB
HugePages_Total:   61000
HugePages_Free:       57
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
[root@linux~]# echo "61000*2048"|bc
124928000
[root@linux~]# echo "124928000/1024/1024"|bc
119
[root@linux~]#</code></pre>

* **Eaí pra alterar:**

<pre><code>[root@linux~]#  diff /etc/sysctl.conf /etc/sysctl.conf-2019set24
< #vm.nr_hugepages = 36866
< vm.nr_hugepages = 61000
---
> vm.nr_hugepages = 36866</code></pre>

* **Eaí pra subir online - CUIDADO!!!**

<pre><code>[root@linux~]# sysctl -p /etc/sysctl.conf
...
...
vm.nr_hugepages = 61000
[root@linux~]#</code></pre>

* **No caso de agora não precisou. mas às vezes precisa aumentar isso também:**

<pre><code>[root@linux~]# grep oracle /etc/security/limits.conf | grep -v ^# | sort -k 3
oracle  hard  memlock  3145728
oracle  soft  memlock  3145728</code></pre>

Done!