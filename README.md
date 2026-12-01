# To revendo a doc do SELinux no docs.redhat.com


*Security Enhanced Linux*

Tem 3 modos de operação:
- Enforcing
- Permissive
- Disabled ( o queridinho da galera kkk to de brinks )
---
- *Enforcing*
É o padrao do selinux, ele cria labels para tds os arquivos, aplica as rules e nega/permite acesso as Dominios relacionados

- *Permissive*
É similar ao Enforcing, porem não nega nada, apenas faz o log

- *Disabled*
Aqui a casa foi pro car@r... ops, digo:
Desabilita o selinux, nao rotula mais os files e se tentar habilitar no futura da uma trabalheira danada
Casos de uso é debug & troubleshooting

---

Alternando os modos

```sh
$ getenforce
Enforcing
$ sudo setenforce 0
$ getenforce
Permissive
$ sudo setenforce 1
$ getenforce
Enforcing
``` 
obs: setenforce so vale ate o reboot/restart.
Rara tornar definitivo, altere o conf file do selinux (/etc/selinux/config)

---

o comando a seguir, setta somente o 'httpd_t' como permissivo
```sh
$ sudo semanage permissive -a httpd_t
```

---

ja esse, traz o estado atual do SELinux e informacoes relacionados
```sh
$ sestatus
[...]
```

---

caso queira voltar de um modo disable para enforcing, tem q refazer tds as labels (para nao dar zika).
Para isso basta:
```sh
# echo "-F" > /.autorelable
# reboot
```
assim o sistema executara o relable de tds os arquivos apos o reboot.
obs: "-F" dentro do '.autorelabel' informa para remarcar tds os arquivo, caso '.autorelabel' estivel vazio, ele apenas marcara arquivo sem contexto/label

*reset senha do root*
Durante o boot, na tela do grub, pressione 'e', isso ira editar os args do kernel, add 'rd.break' no final da linha com  'linux vm....' e <ctrl>+X pra salvar e sair.
Irá entrar no shell de emergencia (read only), então vc executa:
```sh
# mount -o remount,rw /sysroot
# chroot /sysroot
# passwd root
# echo "-F" > /.autorelabel
```
na ordem:
- remonta o /sysroot como leitura e ecrita
- chroot /sysroot # teoricamente, '''altera o ponto de vista dos programas'''
- passwd root # altera a senha
- echo "-F" ... # informa ao SELinux que precisa remarcar td o contexo dos arquivos, ja que o chroot na carrega contexto algum e /etc/shadow foi alterado

