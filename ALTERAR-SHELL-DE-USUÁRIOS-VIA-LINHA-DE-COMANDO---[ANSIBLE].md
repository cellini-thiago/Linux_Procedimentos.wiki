### ALTERAR SHELL DE USUÁRIO DE [/BIN/BASH PARA /BIN/FALSE] - ANSIBLE

* ALTERAR SHELL DE USERS PARA [**FALSE**]
<pre><code>[user@linuxserver] $ ansible all -i inventory -m raw -a "usermod -s /bin/false USER_NAME"</code></pre>
##### OBS. [ALL] REFERE-SE AO NOME DO GRUPO DENTRO DO ARQUIVO [INVENTORY]

* VALIDAR SE A ALTERAÇÃO FOI REALIZADA:
<pre><code>[user@linuxserver] $ ansible all -i inventory -m raw -a "grep -i USER_NAME /etc/passwd"</code></pre>

Done!