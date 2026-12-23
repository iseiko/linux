
## 1. Estrutura do Linux

O Linux apresenta arquivos e diretórios em uma hierarquia que começa em `/`, chamada **raiz**. Nessa hierarquia convivem arquivos comuns, diretórios, arquivos especiais de dispositivos e sistemas de arquivos virtuais que exibem informações do kernel e dos processos.

A estrutura segue convenções documentadas, mas algumas escolhas variam entre distribuições. Diretórios como `/bin` e `/sbin`, por exemplo, podem ser links simbólicos para diretórios dentro de `/usr`.

### Diretórios importantes

| Diretório | Uso comum |
| --- | --- |
| `/` | Raiz da hierarquia de diretórios. |
| `/bin` | Comandos essenciais; em muitas distribuições modernas, pode apontar para `/usr/bin`. |
| `/sbin` | Ferramentas administrativas; pode apontar para `/usr/sbin`. |
| `/usr` | Programas, bibliotecas e dados compartilhados instalados pelo sistema. |
| `/etc` | Arquivos de configuração do sistema e de serviços. |
| `/lib`, `/lib64` | Bibliotecas essenciais e módulos; em algumas distribuições, podem apontar para diretórios em `/usr`. |
| `/boot` | Arquivos necessários ao processo de inicialização, como kernel e arquivos do bootloader. |
| `/dev` | Arquivos especiais que representam dispositivos e interfaces do kernel. |
| `/proc` | Sistema de arquivos virtual com informações sobre processos e o kernel. |
| `/sys` | Sistema de arquivos virtual que expõe informações de dispositivos e do kernel. |
| `/run` | Dados voláteis usados por processos e serviços desde a inicialização. |
| `/tmp` | Arquivos temporários. O conteúdo pode ser removido pelo sistema. |
| `/var` | Dados que mudam durante o funcionamento, como logs, caches e filas. |
| `/home` | Diretórios pessoais de usuários comuns. |
| `/root` | Diretório pessoal do usuário administrativo `root`. |

### Arquivos comuns, pseudoarquivos e dispositivos

Um **arquivo comum** contém dados, como texto, imagens ou código executável. É o tipo de arquivo com o qual a maioria das pessoas trabalha no dia a dia.

Um **pseudoarquivo** apresenta informações fornecidas dinamicamente pelo kernel ou por outro componente do sistema. Os itens em `/proc` e `/sys` não são arquivos comuns armazenados em um disco. Eles oferecem uma interface para consultar informações ou, em alguns casos, ajustar parâmetros do sistema.

Por exemplo, `/proc/cpuinfo` apresenta informações sobre os processadores reconhecidos pelo kernel:

```bash
cat /proc/cpuinfo
```

Um **device node** é um arquivo especial, geralmente localizado em `/dev`, usado como interface para um dispositivo ou recurso do sistema. Exemplos incluem `/dev/null` e arquivos que representam dispositivos de armazenamento.

A presença de um arquivo em `/dev` não significa que seja um documento comum. O tipo do item pode ser observado com:

```bash
ls -l /dev/null
```

### Consultar tipos de arquivos

O comando `file` tenta identificar o tipo de conteúdo:

```bash
file /etc/passwd
file /bin/ls
```

O comando `ls -l` também apresenta um caractere inicial que ajuda a identificar o tipo do item:

- `-`: arquivo comum;
- `d`: diretório;
- `l`: link simbólico;
- `c`: dispositivo de caractere;
- `b`: dispositivo de bloco.

## 2. Usuários, grupos e permissões

Linux é um sistema multiusuário. O sistema identifica usuários e grupos para controlar quem pode acessar recursos, executar processos ou modificar arquivos.

### Identidades: nomes, UID e GID

O nome de usuário é uma forma legível de identificar uma conta. Internamente, processos e arquivos são associados a identificadores numéricos:

- **UID** (*User ID*): identificador do usuário;
- **GID** (*Group ID*): identificador de um grupo.

O kernel usa os identificadores numéricos. A associação entre nomes e identificadores é feita por mecanismos de resolução de identidades do sistema. Em uma instalação simples, arquivos como `/etc/passwd` e `/etc/group` são fontes importantes, mas sistemas também podem consultar diretórios ou serviços de rede.

Para consultar a identidade e os grupos da conta atual:

```bash
id
```

Para obter a identidade de uma conta específica, caso ela exista no sistema:

```bash
id iseiko
id gathddu
```

### `/etc/passwd` e `/etc/shadow`

`/etc/passwd` contém informações de contas, como nome, UID, GID, diretório pessoal e shell de login. Ele precisa ser legível por usuários para que programas possam associar identificadores a nomes.

Uma linha de `/etc/passwd` tem sete campos separados por dois-pontos:

```text
nome:x:UID:GID:informacoes:diretorio_pessoal:shell
```

O `x` no segundo campo normalmente indica que as informações de autenticação são mantidas em outro local, geralmente `/etc/shadow`. O conteúdo e os formatos exatos dependem da configuração do sistema.

`/etc/shadow` contém hashes de senha e informações relacionadas à política de expiração. O acesso é restrito. Senhas não devem ser armazenadas em texto puro.

Para consultar a entrada de uma conta usando os mecanismos de resolução do sistema, use:

```bash
getent passwd iseiko
```

Não edite `/etc/passwd`, `/etc/shadow` ou `/etc/group` manualmente. Use as ferramentas de administração apropriadas, pois uma entrada inválida pode impedir logins ou causar outros problemas.

### Grupos

Grupos permitem atribuir permissões a várias contas de uma só vez. Um usuário pode ter um grupo principal e também pertencer a grupos secundários.

`/etc/group` é uma fonte comum de informações sobre grupos locais. Para consultar a entrada de um grupo:

```bash
getent group nome_do_grupo
```

As contas e grupos existentes variam entre sistemas. Não presuma que um grupo específico esteja configurado.

### Gerenciamento de contas

Em muitas distribuições, existem ferramentas administrativas para criar e modificar contas e grupos, como:

- `useradd`, `usermod` e `userdel`;
- `groupadd`, `groupmod` e `groupdel`.

Esses comandos têm opções cujo comportamento pode variar entre distribuições. Por exemplo, criar uma conta não necessariamente cria seu diretório pessoal, a menos que a opção apropriada seja usada.

Alterar contas é uma tarefa administrativa. Antes de remover ou modificar uma conta, confira quais arquivos, serviços e processos dependem dela. Em sistemas reais, siga a documentação da distribuição e use um ambiente de laboratório para aprender.

### Proprietário, grupo e permissões

Cada arquivo ou diretório tem um proprietário, um grupo associado e permissões. As permissões tradicionais são divididas em três categorias:

1. **Proprietário**: a conta dona do item;
2. **Grupo**: usuários pertencentes ao grupo associado;
3. **Outros**: demais usuários.

As permissões básicas são:

- `r`: leitura (*read*);
- `w`: escrita (*write*);
- `x`: execução (*execute*) em arquivos, ou travessia/acesso em diretórios.

Para ver essas informações:

```bash
ls -l
```

Exemplo ilustrativo:

```text
-rw-r----- 1 iseiko estudantes 1200 Dec 22 10:30 anotacoes.txt
```

A primeira parte, `-rw-r-----`, pode ser dividida assim:

```text
- | rw- | r-- | ---
  | dono | grupo | outros
```

Neste exemplo, o arquivo é comum (`-`), `iseiko` pode ler e escrever, o grupo `estudantes` pode ler, e os demais não têm acesso.

Os nomes de usuário e grupo são apenas exemplos; o proprietário e o grupo reais dependem do computador.

### Permissões em diretórios

Para diretórios, as permissões têm um significado específico:

- `r`: permite listar os nomes dos itens dentro do diretório;
- `w`: permite criar, remover ou renomear itens dentro dele, normalmente em conjunto com `x`;
- `x`: permite atravessar o diretório e acessar itens por meio dele.

Para acessar um arquivo, pode ser necessário ter permissão de execução nos diretórios que compõem o caminho, mesmo que o próprio arquivo permita leitura.

### Alterar permissões com `chmod`

`chmod` altera permissões. Uma forma simbólica é:

```bash
chmod u+x meu_script.sh
```

Nesse exemplo, `u` representa o proprietário, `+` adiciona a permissão, e `x` é execução.

Outros símbolos:

- `g`: grupo;
- `o`: outros;
- `a`: todos;
- `-`: remove uma permissão;
- `=`: define exatamente as permissões indicadas.

Exemplo que define leitura e escrita para o proprietário, leitura para o grupo e nenhuma permissão para outros:

```bash
chmod u=rw,g=r,o= anotacoes.txt
```

Também é possível usar valores numéricos:

- leitura (`r`) = `4`;
- escrita (`w`) = `2`;
- execução (`x`) = `1`.

Os valores são somados para cada categoria. Assim, `640` significa:

- proprietário: `6` = leitura e escrita;
- grupo: `4` = leitura;
- outros: `0` = nenhuma permissão.

```bash
chmod 640 anotacoes.txt
```

A representação tradicional de permissões usa três dígitos para proprietário, grupo e outros. Um quarto dígito à esquerda pode representar bits especiais.

### Bits especiais: SUID, SGID e sticky bit

Além das permissões comuns, existem três bits especiais: **SUID**, **SGID** e **sticky bit**. Eles alteram o comportamento de executáveis ou diretórios e exigem cuidado.

#### SUID

Quando aplicado a um executável, o bit SUID faz com que o processo use, durante sua execução, a identidade efetiva do proprietário do arquivo, em vez da identidade efetiva de quem o iniciou.

Um exemplo tradicional é o programa `passwd`, que precisa alterar informações de autenticação protegidas. A implementação e as permissões desse programa variam entre distribuições.

O SUID não deve ser ativado em programas arbitrários. Um executável vulnerável com SUID pode permitir que uma falha tenha consequências muito mais graves.

Em sistemas Linux, scripts de shell normalmente não recebem o mesmo tratamento SUID que executáveis binários.

#### SGID

O comportamento do SGID depende de ser aplicado a um arquivo executável ou a um diretório:

- Em um executável, pode fazer o processo usar o grupo associado ao arquivo como grupo efetivo.
- Em um diretório, novos arquivos e subdiretórios normalmente herdam o grupo do diretório, facilitando o trabalho colaborativo.

Essa herança é útil em diretórios compartilhados por uma equipe, desde que o grupo e as permissões estejam configurados corretamente.

#### Sticky bit

O sticky bit é usado principalmente em diretórios compartilhados com permissão de escrita. Ele restringe quem pode remover ou renomear itens dentro do diretório: normalmente, apenas o proprietário do item, o proprietário do diretório ou o superusuário pode fazê-lo.

`/tmp` costuma ter sticky bit. Uma listagem pode mostrar permissões semelhantes a:

```text
drwxrwxrwt
```

O `t` na posição de execução de outros indica o sticky bit. Isso permite que diferentes usuários criem arquivos temporários no diretório, sem que cada usuário possa remover arbitrariamente os arquivos dos demais.

### Cuidados com permissões

Use permissões restritas ao acesso necessário. Evite aplicar `777` indiscriminadamente: isso concede leitura, escrita e execução a proprietário, grupo e outros.

Antes de mudar permissões em vários arquivos:

1. Confirme o diretório atual com `pwd`.
2. Liste os itens afetados.
3. Entenda como as permissões recursivas serão aplicadas.
4. Evite alterar diretórios do sistema sem uma necessidade clara.

A opção recursiva de `chmod`, por exemplo, pode afetar muitos arquivos e diretórios. Usá-la sem verificar o alvo pode causar falhas de segurança ou de funcionamento.