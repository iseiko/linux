
## 1. Usuários e contas

Um **usuário** é uma conta que permite identificar quem está usando o sistema e quais permissões essa pessoa tem. O Linux usa essas informações para controlar o acesso a arquivos, diretórios e recursos do sistema.

Um computador pode ter contas diferentes para pessoas diferentes. Por exemplo, `iseiko` e `gathddu` podem ter contas próprias, diretórios pessoais e arquivos separados. Isso ajuda cada pessoa a trabalhar sem alterar acidentalmente os arquivos da outra.

Além das contas usadas por pessoas, o sistema também pode ter contas destinadas a serviços e processos. Elas permitem que determinados programas funcionem com permissões limitadas, em vez de usar uma conta administrativa.

Cada conta é identificada internamente por um número chamado **UID** (*User ID*). O nome de usuário é uma forma mais fácil de reconhecer essa conta.

Para ver o nome do usuário atual, use:

```bash
whoami
```

Para consultar informações sobre a conta atual, incluindo seu UID e os grupos aos quais ela pertence:

```bash
id
```

Você também pode consultar os grupos da conta atual com:

```bash
groups
```


## 2. Usuário comum e superusuário

No Linux, uma conta comum tem permissões limitadas. Ela pode trabalhar com seus próprios arquivos e executar programas, mas normalmente não pode alterar arquivos importantes do sistema.

O **superusuário**, cuja conta tradicional se chama `root`, tem amplos privilégios administrativos. Essa conta pode alterar configurações globais, instalar programas, gerenciar usuários e modificar partes importantes do sistema.

Usar privilégios administrativos aumenta o impacto de um erro. Por isso, a prática recomendada é usar uma conta comum nas tarefas do dia a dia e solicitar privilégios administrativos apenas quando uma tarefa realmente precisar deles.


## 3. Grupos

Um **grupo** reúne contas de usuário para facilitar a administração de permissões. Em vez de conceder acesso a cada pessoa individualmente, o sistema pode permitir que integrantes de um grupo acessem determinados arquivos ou diretórios.

Por exemplo, um grupo de estudo poderia permitir que `iseiko` e `gathddu` compartilhassem arquivos de um projeto. A participação de cada usuário em grupos é configurada no sistema e pode variar de acordo com a distribuição e a configuração do computador.

Um usuário pode pertencer a mais de um grupo. O comando `id` mostra os grupos associados à conta atual:

```bash
id
```

Ao consultar permissões de um arquivo, o Linux considera o proprietário, o grupo associado ao arquivo e as permissões destinadas aos demais usuários.


## 4. Proprietário e permissões

Todo arquivo ou diretório tem um **proprietário** e um **grupo associado**. As permissões definem o que cada categoria de usuário pode fazer:

- **Proprietário**: normalmente a conta que criou o arquivo.
- **Grupo**: os usuários que pertencem ao grupo associado ao arquivo.
- **Outros**: qualquer usuário que não seja o proprietário nem pertença ao grupo associado.

As três permissões básicas são:

| Símbolo | Nome | Significado para um arquivo |
| --- | --- | --- |
| `r` | leitura (*read*) | Permite ler o conteúdo. |
| `w` | escrita (*write*) | Permite alterar ou sobrescrever o conteúdo. |
| `x` | execução (*execute*) | Permite executar o arquivo como programa ou script, desde que ele seja executável e tenha um formato adequado. |

As permissões são independentes para proprietário, grupo e outros. Um arquivo poderia, por exemplo, permitir leitura e escrita ao proprietário, apenas leitura ao grupo e nenhum acesso aos demais.


## 5. Como interpretar `ls -l`

Para ver detalhes de arquivos e diretórios, use:

```bash
ls -l
```

Uma linha pode se parecer com esta:

```text
-rw-r----- 1 iseiko estudantes 1200 Dec 22 10:30 anotacoes.txt
```

A primeira parte representa o tipo de item e suas permissões:

```text
-rw-r-----
```

Ela pode ser dividida assim:

```text
- | rw- | r-- | ---
  | dono | grupo | outros
```

- O primeiro caractere indica o tipo de item. `-` significa arquivo comum e `d` significa diretório.
- Os próximos três caracteres indicam as permissões do proprietário.
- Os três seguintes indicam as permissões do grupo.
- Os três últimos indicam as permissões de outros usuários.

No exemplo, o proprietário `iseiko` pode ler e escrever o arquivo; integrantes do grupo `estudantes` podem lê-lo; os demais não têm permissões.


## 6. O significado de `r`, `w` e `x` em diretórios

As permissões têm um significado um pouco diferente quando aplicadas a diretórios:

- **Leitura (`r`)**: permite listar os nomes dos itens dentro do diretório.
- **Escrita (`w`)**: permite criar, remover ou renomear itens dentro do diretório, normalmente em conjunto com a permissão de execução.
- **Execução (`x`)**: permite acessar o diretório e atravessá-lo para chegar aos arquivos e subdiretórios.

Por isso, uma pessoa pode ter permissão para ler um arquivo, mas ainda assim não conseguir acessá-lo se não tiver permissão de execução em algum dos diretórios que fazem parte do caminho.

A permissão de escrita em um diretório também merece atenção: ela pode permitir remover ou renomear itens dentro dele, mesmo quando a pessoa não tem permissão de escrita no conteúdo desses arquivos. O comportamento também pode ser afetado por opções especiais de diretório.


## 7. Alterar permissões com `chmod`

O comando `chmod` altera as permissões de arquivos e diretórios. Use-o apenas em itens que você controla ou em um ambiente de laboratório.

Uma forma de usar `chmod` é com símbolos:

```bash
chmod u+x meu_script.sh
```

Nesse exemplo:

- `u` significa proprietário (*user*);
- `+` significa adicionar uma permissão;
- `x` significa execução.

Outros símbolos comuns são:

- `g`: grupo (*group*);
- `o`: outros (*others*);
- `a`: todos (*all*);
- `-`: remover uma permissão;
- `=`: definir exatamente as permissões indicadas.

Por exemplo, para retirar a permissão de escrita de outros usuários:

```bash
chmod o-w anotacoes.txt
```

Para dar ao proprietário leitura e escrita, ao grupo apenas leitura e remover o acesso de outros:

```bash
chmod u=rw,g=r,o= anotacoes.txt
```

O `chmod` também aceita uma forma numérica. Os valores das permissões são:

- leitura (`r`) = `4`;
- escrita (`w`) = `2`;
- execução (`x`) = `1`.

Os valores são somados para cada categoria. Por exemplo:

| Valor | Permissões |
| --- | --- |
| `7` | leitura, escrita e execução (`rwx`) |
| `6` | leitura e escrita (`rw-`) |
| `5` | leitura e execução (`r-x`) |
| `4` | somente leitura (`r--`) |
| `0` | nenhuma permissão (`---`) |

Os três dígitos representam, nessa ordem, proprietário, grupo e outros:

```bash
chmod 640 anotacoes.txt
```

Nesse exemplo, `640` significa:

- proprietário: `6` — leitura e escrita;
- grupo: `4` — leitura;
- outros: `0` — nenhuma permissão.

Outro exemplo:

```bash
chmod 750 meu_script.sh
```

Isso dá ao proprietário leitura, escrita e execução; ao grupo, leitura e execução; e remove as permissões de outros.

> Evite aplicar permissões recursivamente ou em diretórios do sistema sem compreender o efeito. Uma alteração ampla pode impedir o funcionamento de programas ou expor arquivos que deveriam ser privados.

## 8. Permissões padrão e criação de arquivos

Quando um arquivo ou diretório é criado, o sistema atribui permissões iniciais. Essas permissões dependem dos valores padrão e da configuração da sessão do usuário. Um mecanismo chamado **umask** pode restringir quais permissões são concedidas por padrão.

Isso significa que nem todo arquivo novo terá exatamente as mesmas permissões em todos os computadores. Você pode verificar as permissões de um arquivo recém-criado com:

```bash
ls -l nome_do_arquivo
```

A configuração da umask será aprofundada futuramente.


## 9. O que é `sudo`?

`sudo` (Super User DO) é um comando usado para executar uma operação com privilégios administrativos, quando a conta atual está autorizada a fazê-lo.

Por exemplo, para atualizar a lista de pacotes em uma distribuição que usa APT:

```bash
sudo apt update
```

O sistema pode solicitar a senha do usuário atual. Em geral, a senha não aparece na tela enquanto é digitada; isso é esperado. O `sudo` não torna a conta atual permanentemente administrativa: ele autoriza uma operação específica, de acordo com as regras configuradas no sistema.

Nem todo usuário pode usar `sudo`. A autorização depende da configuração do computador. Em algumas distribuições, a permissão é concedida a usuários de um grupo administrativo, mas o nome desse grupo e a configuração variam.

Para consultar quais operações estão autorizadas para a conta atual, use:

```bash
sudo -l
```

## 10. Cuidados ao usar `sudo`

Use `sudo` somente quando necessário e entenda o comando antes de executá-lo.

Antes de confirmar uma operação administrativa:

1. Leia o comando completo, incluindo opções e caminhos.
2. Verifique se o comando realmente precisa de privilégios administrativos.
3. Tenha cuidado especial com comandos que removem arquivos, alteram permissões ou modificam discos.
4. Não copie comandos de fontes desconhecidas sem entender o que fazem.

Evite usar `sudo` para abrir programas gráficos ou executar comandos que não compreende. Um erro com privilégios administrativos pode afetar o sistema inteiro, não apenas os arquivos pessoais da conta atual.