# Princípios Básicos do Linux pt. 2 - usuários, permissões, sudo e root

Hoje nós vamos falar sobre o conceito de usuários no Linux e como isso interage com as permissões para fazer diferentes ações no sistema: usuários, seus arquivos, grupos, permissões e o famoso root

**Veja também em:**

{{#embed https://youtube.com/watch?v=tjH1AjUUBWs}}

### O conceito de “usuário”

- Separação por usuários é um conceito muito básico e que todos outros sistemas operacionais modernos também tem, embora ele esteja muitas vezes escondido ou simplificado para os “usuários”
  - Ué? Perceberam que tem usuário no Linux e você na frente do computador também se chama usuário?
  - Muitas vezes a gente vai usar alguns conceitos casualmente com múltiplos sentidos e vocês tem que ficar espertos. Tipo “servidor” também
  - “Piada sobre apenas 2 indústrias chamarem os clientes de usuários”

- Lembram que eu falei do sistema operacional no ajuda com a concorrência dos recursos entre diferentes processos? A primeira coisa que a gente tem que entender é que o Linux, como todos sistemas modernos é *multiusuário* também

- Em pleno 2026 esse problema parece trivial, mas era uma grande coisa há uns 30 anos quando a gente precisava dividir o único mainframe da empresa/faculdade, fazia hospedagem de sites compartilhada em um servidor  e etc…

- Hoje nós temos dispositivos Linux baratos rodando ao nosso redor, contratamos servidores VPS onde somos os únicos usuários (por que estamos dentro de uma máquina virtual) ou estamos acostumados com sistemas Android que escondem isso completamente

- De qualquer forma um sistema Linux pode ter diversas contas de usuários e cada um tem dados de contato, seus arquivos, suas permissões, seus processos e eles podem compartilhar o mesmo computador:
  - Quem chegou a usar aqueles sistemas de hosting compartilhado rodando cPanel? Funcionava assim!

- Cada usuário tem um diretório 'casa' que é a base dos seus arquivos:
  - /home/NOMEDEUSUARIO por padrão e quando usando um terminal está na variável $HOME
  - o caractere '\~' no terminal é um atalho para $HOME, portanto `ls ~` lista os arquivos da sua home e `cd ~/code` te leva para a pasta `code` na sua home

- Lembrem da estrutura de arquivos que falamos no primeiro vídeo: var, usr, bin, etc são para arquivos de todo mundo.
  - Já o usuário 'jorge' vai ter arquivos e configurações específicas em /home/jorge e o usuário 'lucas' vai ter em /home/lucas
  - Por exemplo tem os dotfiles, arquivos escondidos\*, que geralmente guardam configurações e vocês vão encontrar eles na home
  - O padrão mais antigo era algo como `~/.nome` como em `~/.ssh`
  - O padrão mais moderno é `~/.config/vlc`

\*: dotfiles são uma convenção que é seguida por programas de terminal e interface gráfica, não existe um conceito 'oficial' e arquivo escondido no Linux. Muitas coisas são apenas convenções e isso quer dizer que as vezes alguns programas vão quebrar elas.

- A lista de usuários do sistema está no arquivo `/etc/passwd` e nos tempos antigos as senhas (com um hash) também. Hoje tem outros arquivos como o `/etc/shadow`, o `/etc/group` e o `/etc/gshadow` que não iremos entrar em detalhe aqui

- Se você olharem a lista de usuários vão perceber que existem vários deles que são dedicados apenas para um tipo de atividade ou para um processo específico tipo o `www-data` que mexe nos arquivos de servidores web.

### Processos do usuário

- Primeiro ensinar a rodar um programa:

```
$ curl leninx.lan:11434
Ollama is running

$ watch -n 30 curl leninx.lan:11434
Every 30,0s: curl leninx.lan:11434

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
   0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0 100    17  100    17    0     0   5851      0 --:--:-- --:--:-- --:--:--  8500
Ollama is running
```

- Em outro terminal:

```
$ ps au
lucas       4542  0.0  0.0 162444  6224 tty2     Ssl+ 08:37   0:00 /usr/libexec/gdm-x-session --run-script env GNOME_SHELL_SESSION_MODE=zorin /usr/bin/gnome-session --session=zorin
lucas       4544  0.4  0.3 25441268 94664 tty2   Sl+  08:37   0:03 /usr/lib/xorg/Xorg vt2 -displayfd 3 -auth /run/user/1000/gdm/Xauthority -nolisten tcp -background none -noreset -keeptty -novtswitch -verbose 3
lucas       4556  0.0  0.0 223060 16068 tty2     Sl+  08:37   0:00 /usr/libexec/gnome-session-binary --session=zorin
lucas      10929  0.0  0.0  15244  9556 pts/0    Ss   08:39   0:00 bash
lucas      11878  0.0  0.0   9912  4032 pts/0    S+   08:49   0:00 watch -n 30 curl leninx.lan:11434
lucas      11914  0.0  0.0  15244  9420 pts/1    Ss   08:50   0:00 bash
lucas      12142  0.0  0.0  12676  3520 pts/1    R+   08:51   0:00 ps au

$ ps aux # deem uma olhada nessa lista
```

- Dica bônus: use `man` e `info` para consultar instruções sobre como usar um programa

- Dica bônus 2: prestem atenção no `$` ou `#` no início de uma sessão de terminal. Isso indica se é um usuário normal ou `root` . As vezes isso vai estar em tutoriais também, mas cuidado pra não confundir com o `#` usado como comentário

### Permissões sobre os arquivos

- Quando vocês rodam o comando `ls -l` para ver informações extras sobre o arquivo já podem ter notado essa coisa meio confusa no início do nome:

```
~/thumbs-teclas$ ls -l
-rw-r--r--    1 lucas lucas  205691 jul 10 11:23 'WhatsApp Image 2026-07-10 at 09.28.23.jpeg'
-rw-r--r--    1 lucas lucas  332756 set 14 00:14 'WhatsApp Image 2026-09-13 at 12.32.45.jpeg'
-rw-r--r--    1 lucas lucas  308898 set 14 00:14 'WhatsApp Image 2026-09-13 at 13.08.56.jpeg'
-rw-r--r--    1 lucas lucas  217557 set 17 10:53 'WhatsApp Image 2026-09-16 at 23.09.04.jpeg'
```

- Essa é uma representação dos `bits` de permissões que os sistemas de arquivo no Linux guardam, a estrutura é mais ou menos assim:

![image.png](./linux-pt2/1.png)

Retirado de <https://medium.com/@ivangammanpila12/how-to-list-set-and-modify-file-permissions-in-linux-beginners-guide-part-5-24c1966ba64c>

```
$ ls ~/Apps -al
-rwxrwxr-x    1 lucas lucas 211054541 out  8 19:53 Feishin-linux-x86_64.AppImage
-rw-------    1 lucas lucas        78 nov  6  2025 account_stop.json
-rwxr-xr-x    1 lucas lucas  93323552 out 17 02:36 DuckStation-x64.AppImage
drwxr-xr-x    1 lucas lucas      4096 out 24 16:49 ePSXe205linux_x64
```

- E agora um arquivo em `/usr/bin` 

```
$ ls /usr/bin -al | grep ls
-rwxr-xr-x  1 root root       138216 jan 23  2026  ls
```

- O conjunto desses bits e os grupos ao qual o usuário faz parte dão a permissão final de leitura, escrita e execução de um arquivo

- Os comandos `chmod`, `chown` e `chgrp` são usados para modificar as permissões, o usuário e o grupo de um respectivo arquivo

- Por exemplo o `chmod` geralmente é usado para permitir a execução de um arquivo que baixamos da internet:

```
 chmod +x Feishin-linux-x86_64.AppImage
```

- Provavelmente se você clicou por uma interface gráfica ele vai dizer algo como “Gostaria de marcar como confiável para execução?” e por trás vai fazer esse comando

### Usuário root, comando su e comando sudo 

- O `root` é um usuário especial do sistema (com o id 0) que não está sujeito às restrições de permissão e propriedade tradicionais

- Geralmente vamos usar esse usuário para instalar novos softwares, modificar arquivos de configuração, permissões do sistema e criar novos usuários

- Você até poderia usar a conta `root` para fazer todas atividades administrativas no sistema, mas a maneira preferencial é usar uma conta específica autorizada a executar operações adminsitrativas… o que isso quer dizer na prática?

- O comando `su` permite assumir a identidade de outro usuário e rodar comandos por ele. Por exemplo sem parâmetros ele muda para o root:

```
$ su -
```

- Assim a gente pode mudar para o usuário lucas:

```
su - lucas
```

- Lembrando que você precisa entrar a senha do usuário para conseguir rodar esse comando

- E agora chegou a hora dele, o `sudo` que você já devem ter visto muito por aí.
  - “super user do”

- Permite rodar apenas um comando no contexto do usuário root:

```
sudo apt install vlc
```

- A autenticação usa a senha **do usuário atual**.
  - Permite escalar permissão para root apenas quando precisa
  - Usuários precisam estar registrados como “sudoer”
  -  Todos os usos de sudo ficam loggados no sistema

- Geralmente essa lista fica em `/etc/sudoers` mas nas distros baseadas em Debian existe um grupo chamado `sudo`  onde nós adicionamos os usuários, advinha, que podem usar sudo
- Eu não vou entrar em mais detalhes por ser um vídeo básico, mas o que isso nos permite é ter um usuário que assume o chapéu de ‘admin’ apenas quando vai fazer uma ação administrativa.
  - Ao invés de usar uma conta com poder de `root` 100% do tempo

### Boas práticas, segurança e exercícios

- Usar o princípio do menor privilégio para permissões.
- E portanto sempre evitar coisas como `chmod 777`, execução indiscriminada de `sudo` e etc…
- Aprenda como funciona e como fazer a separação entre dados de usuários e serviços.
- Quais processos rodam na sua máquina? Quais usuários tem no seu `/etc/passwd` ?
- Quais grupos seu usuário faz parte? `man groups` 

- É o fim, ficaram com alguma dúvida? Quais tópicos vocês gostariam de ver?

### Referências:

- Guia Linux: <https://guialinux.uniriotec.br/>
- Comandos de usuário: [http://www.mtm.ufsc.br/~krukoski/pub/linux/focalinux2/ch-cmdc.htm](http://www.mtm.ufsc.br/~krukoski/pub/linux/focalinux2/ch-cmdc.htm)
- Permissões: [http://www.mtm.ufsc.br/~krukoski/pub/linux/focalinux2/ch-perm.htm](http://www.mtm.ufsc.br/~krukoski/pub/linux/focalinux2/ch-perm.htm)
- Guia do Aurelio de Shellscript: <https://aurelio.net/shell/>
