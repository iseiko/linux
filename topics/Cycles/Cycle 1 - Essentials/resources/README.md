# Recursos de Apoio — Ciclo 1: Essentials

Esta página reúne materiais introdutórios para complementar as aulas do Ciclo 1. Use os links para consultar conceitos, comparar explicações e aprofundar os assuntos no seu ritmo. Os materiais são complementares: não é necessário ler todos para acompanhar a oficina.

> Alguns links estão em inglês. Os comandos e exemplos também podem variar conforme a distribuição Linux utilizada.

## Aula 1 — Sistemas operacionais, Linux e inicialização

- [Linux Journey](https://linuxjourney.com/) — introdução interativa a conceitos básicos de Linux e linha de comando.
- [O que é software livre? — GNU](https://www.gnu.org/philosophy/free-sw.html) — explica as liberdades associadas ao software livre.
- [Especificações UEFI](https://uefi.org/specifications) — referência sobre firmware UEFI e inicialização.
- [Kernel Linux](https://www.kernel.org/) — site oficial do kernel Linux.

**Sugestão de estudo:** diferencie kernel, sistema operacional e distribuição. Depois, tente descrever a sequência geral entre ligar o computador e chegar à tela de login.

## Aula 2 — Interface gráfica e terminal

- [Linux Journey: linha de comando](https://linuxjourney.com/lesson/the-shell) — introdução ao shell e à interação por comandos.
- [Manual do Bash](https://www.gnu.org/software/bash/manual/bash.html) — referência para quem quiser entender o shell Bash com mais profundidade.
- [GNOME](https://www.gnome.org/) e [KDE Plasma](https://kde.org/plasma-desktop/) — exemplos de ambientes de desktop Linux.

**Sugestão de estudo:** identifique no seu computador qual terminal e qual shell estão em uso. Lembre-se de que o terminal é a interface; o shell interpreta os comandos.

## Aula 3 — Sistema de arquivos e caminhos

- [Filesystem Hierarchy Standard (FHS)](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) — referência sobre a organização de diretórios em sistemas Linux e Unix-like.
- [Linux Journey: sistema de arquivos](https://linuxjourney.com/lesson/filesystem-hierarchy) — introdução à hierarquia de diretórios.
- [Manual do `pwd`](https://man7.org/linux/man-pages/man1/pwd.1.html) e [manual do `ls`](https://man7.org/linux/man-pages/man1/ls.1.html) — referências para comandos de navegação e listagem.

**Sugestão de estudo:** pratique reconhecer a diferença entre `/`, `/root` e `/home`, e use `pwd`, `ls` e `cd` para navegar.

## Aula 4 — Usuários, grupos, permissões e `sudo`

- [Linux Journey: permissões](https://linuxjourney.com/lesson/file-permissions) — introdução às permissões de arquivos e diretórios.
- [Manual do `chmod`](https://man7.org/linux/man-pages/man1/chmod.1.html) — referência para alterar permissões.
- [Manual do `sudo`](https://www.sudo.ws/docs/man/sudo.man/) — documentação do comando `sudo`.
- [Manual do `passwd`](https://man7.org/linux/man-pages/man1/passwd.1.html) — referência sobre gerenciamento de senhas.

**Sugestão de estudo:** observe as permissões com `ls -l` e tente interpretar separadamente as permissões do proprietário, do grupo e de outros usuários.

## Aula 5 — Processos, sinais e gerenciadores de pacotes

- [Linux Journey: processos](https://linuxjourney.com/lesson/processes) — introdução a processos e ferramentas de consulta.
- [Manual do `ps`](https://man7.org/linux/man-pages/man1/ps.1.html), [do `kill`](https://man7.org/linux/man-pages/man1/kill.1.html) e [do `jobs`](https://man7.org/linux/man-pages/man1/jobs.1p.html) — referências sobre processos e controle de execução.
- [Manual do `apt`](https://manpages.debian.org/apt.8) — referência para sistemas Debian e Ubuntu.
- [Documentação do DNF](https://dnf.readthedocs.io/en/latest/) — referência para sistemas que usam DNF, como Fedora.
- [Pacman — ArchWiki](https://wiki.archlinux.org/title/Pacman) — referência para o gerenciador de pacotes do Arch Linux.

**Sugestão de estudo:** entenda o que é um processo e por que os comandos para instalar pacotes dependem da distribuição usada.

## Aula 6 — Montagem, máquinas virtuais e dual boot

- [Manual do `mount`](https://man7.org/linux/man-pages/man8/mount.8.html) — referência sobre montagem de sistemas de arquivos.
- [Manual do `fstab`](https://man7.org/linux/man-pages/man5/fstab.5.html) — explica o formato do arquivo de configuração `/etc/fstab`.
- [Manual do VirtualBox](https://www.virtualbox.org/manual/) — referência para criar e administrar máquinas virtuais.
- [Documentação do QEMU](https://www.qemu.org/docs/master/) — documentação do emulador e virtualizador QEMU.

**Sugestão de estudo:** comece experimentando Linux em uma máquina virtual antes de considerar alterar partições ou configurar dual boot.

## Aula 7 — Segurança em Linux

- [Security Guide do Ubuntu](https://documentation.ubuntu.com/security/) — documentação de segurança para Ubuntu; algumas recomendações são específicas dessa distribuição.
- [Securing Debian Manual](https://www.debian.org/doc/manuals/securing-debian-manual/) — referência sobre segurança em sistemas Debian.
- [Princípio do menor privilégio — NIST](https://csrc.nist.gov/glossary/term/least_privilege) — definição do princípio de conceder somente os privilégios necessários.

**Sugestão de estudo:** relacione permissões, atualização de software e uso de `sudo` ao princípio do menor privilégio.

## Como usar estes recursos

- Consulte primeiro o material da aula e use os links para esclarecer dúvidas.
- Prefira a documentação da distribuição instalada quando o assunto envolver comandos de instalação ou configuração.
- Confira se um comando se aplica ao seu sistema antes de executá-lo.
- Não execute comandos administrativos ou que alterem discos sem entender o efeito.
- Em caso de dúvida, use uma máquina virtual como ambiente de estudo.

## Observação sobre os links

Links externos podem mudar. Se algum estiver indisponível, procure pelo título do material no site oficial do projeto ou consulte a documentação da distribuição utilizada.