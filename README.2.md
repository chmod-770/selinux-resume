# SELinux Users & Roles

* Eh uma doideira da poha*

```sh
$ seinfo -u
Users: 8
   guest_u
   xguest_u
   user_u
   staff_u
   sysadm_u
   system_u
   root
   unconfined_u

```
- `guest_u`  eh um user que pode logar (tty/ssh) mas nao pode fazer quase nada, nem usar a internet
- `xguess_u` eh um user que pode logar com XWindows (Gnome, Kde,...) e usar o browser
- `user_u`   eh um user padrao, pode logar, usar a internet, porem nao altera o systema
- `staff_u`  eh um user similar ao `user_u` porem esta apto a modificar o systema (com sudo, su)
- `sysadm_u` eh o admin do sistema
- `system_u` eh para softwares
- `root` eh o dito cujo
- `unconfined` eh o default - similar ao `root` porem depende

---

- {`guest_u`, `xguest_u`} sao aplicaveis a totens, funcoes que nao necessita de muito
- {`user_u`} eh aplicavavel a usuarios comuns: pode executar/fazer td dentro da propria home, usar a internet,..., porem nao pode configurar o sistema nem sudo ou su
- {`staff_u`} eh aplicavel a adminitradores, e no sudoers.d/  usa-se "foo ALL=(ALL) TYPE=sysadm_t ROLE=sysadmn_r ALL"(eh so um exemplo), assim muda-se o dominio e role (user_u nunca muda depois do login, tem q sair e logar novamente)
- {sys...} tem muitos outros `users` relacionados a systema, segurancao, audit e logs, mas o default na family rhel 'e sysadm e secadm...

---

esse foi um resumo basico, troubleshoot tem que olhar na doc pq tem muitas ferramentas e siglas kkk e dominios tambem. 

- `semange fcontext ...` para dir/file
- `semanage login ...` para 'unix users'
- `semanage user ...`  para `SELINUX users`
- `semanage port ...`  para gerenciar portas (:80,:443,...)
- e mais uma caralhada de coisas que so vemos quando precisamos kkk

---

do mais eh isso, tmj
