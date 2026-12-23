
## 1. Shell

O **shell** é um programa que interpreta comandos e oferece um ambiente para interagir com o sistema operacional. Quando você digita um comando, o shell interpreta o texto, identifica o programa a executar e organiza as informações necessárias para iniciá-lo.

O **terminal** e o **shell** são relacionados, mas não são a mesma coisa:

- O **terminal** é o programa que oferece a interface textual na qual você digita e lê comandos.
- O **shell** é o programa que interpreta os comandos. Bash e Zsh são exemplos.
- O **prompt** é o texto ou símbolo que aparece quando o shell está pronto para receber um comando.

### Comandos e `PATH`

Quando você digita:

```bash
ls
```

normalmente não precisa informar o caminho completo do programa. O shell procura o executável nos diretórios listados na variável `PATH`.

Para consultar o valor de `PATH`:

```bash
echo "$PATH"
```

Os diretórios são separados por dois-pontos (`:`). Para ver qual executável seria encontrado para um comando, use:

```bash
command -v ls
```

O resultado depende da distribuição e da configuração do sistema. Para executar um programa que não está em um diretório de `PATH`, você pode informar seu caminho, como:

```bash
./meu_programa
```

O prefixo `./` indica que o arquivo está no diretório atual.

### Variáveis de shell e variáveis de ambiente

Uma **variável de shell** guarda um valor que pode ser usado durante a sessão atual:

```bash
nome="iseiko"
echo "$nome"
```

Não coloque espaços ao redor do sinal `=` na atribuição. Aspas ajudam a preservar espaços e evitar que o shell interprete caracteres do valor como operadores.

Uma variável torna-se uma **variável de ambiente** quando é exportada. Variáveis de ambiente são herdadas por programas iniciados pelo shell:

```bash
export CURSO="Linux"
```

É possível combinar atribuição e exportação:

```bash
export CURSO="Linux"
```

Para remover uma variável da sessão:

```bash
unset CURSO
```

As variáveis configuradas em uma sessão de shell não são necessariamente permanentes. Para persistir valores entre sessões, eles costumam ser configurados em arquivos de inicialização do shell, como `~/.bashrc`, dependendo de como a sessão é iniciada.

### Aspas e expansão

O shell interpreta alguns caracteres antes de executar o programa. Aspas e barra invertida ajudam a indicar quais partes devem ser tratadas literalmente.

Aspas duplas permitem algumas expansões, como a substituição de variáveis:

```bash
usuario="iseiko"
echo "Olá, $usuario"
```

Aspas simples impedem a expansão de variáveis:

```bash
echo 'Olá, $usuario'
```

Nesse caso, o texto `$usuario` é exibido literalmente.

A barra invertida pode proteger um caractere especial:

```bash
echo \$HOME
```

O shell exibirá `$HOME`, sem substituir o valor da variável.

### Expansão de caminhos e padrões

O shell pode expandir padrões de nomes de arquivos antes de executar um programa. Por exemplo, `*.txt` representa nomes terminados em `.txt` no diretório atual:

```bash
printf '%s\n' *.txt
```

Essa expansão é feita pelo shell. O programa `printf` recebe os nomes encontrados como argumentos.

Se nenhum arquivo corresponder ao padrão, o comportamento pode variar conforme o shell e sua configuração. Para evitar expansões inesperadas, use aspas quando precisar passar um padrão literalmente a um programa.

### Substituição de comandos

A **substituição de comandos** permite usar a saída de um comando como parte de outro comando:

```bash
echo "Diretório atual: $(pwd)"
```

O shell executa `pwd` e substitui `$(pwd)` pela saída produzida.

A forma com `$(...)` é preferível à sintaxe antiga com crases, pois costuma ser mais fácil de ler e aninhar.

### Entrada, saída e erros

Muitos programas usam três fluxos padrão:

- **`stdin`** (*standard input*): entrada padrão, normalmente o teclado;
- **`stdout`** (*standard output*): saída normal, normalmente a tela;
- **`stderr`** (*standard error*): mensagens de erro, normalmente também exibidas na tela.

Cada fluxo possui um número associado: `stdin` é `0`, `stdout` é `1` e `stderr` é `2`.

O operador `>` redireciona a saída padrão para um arquivo, substituindo o conteúdo existente:

```bash
printf '%s\n' "Primeira linha" > anotacoes.txt
```

O operador `>>` acrescenta conteúdo ao final do arquivo:

```bash
printf '%s\n' "Outra linha" >> anotacoes.txt
```

O operador `<` usa um arquivo como entrada padrão de um comando:

```bash
sort < nomes.txt
```

Para redirecionar especificamente a saída de erro:

```bash
comando 2> erros.txt
```

Para acrescentar erros a um arquivo existente:

```bash
comando 2>> erros.txt
```

Para redirecionar tanto a saída normal quanto os erros para o mesmo arquivo:

```bash
comando > resultado.txt 2>&1
```

A ordem dos redirecionamentos pode afetar o resultado. Em Bash, uma forma comum de enviar ambos os fluxos para o mesmo destino é:

```bash
comando > resultado.txt 2>&1
```

### Pipes

Um **pipe**, representado por `|`, conecta a saída padrão de um comando à entrada padrão de outro:

```bash
ps aux | grep firefox
```

Nesse exemplo, `ps aux` produz uma lista de processos, e `grep` procura nela as linhas que contêm `firefox`.

Os comandos conectados por pipes podem funcionar como ferramentas pequenas e especializadas. Em vez de um único programa fazer tudo, cada ferramenta realiza uma etapa e envia o resultado para a próxima.

Por padrão, o pipe conecta `stdout` do primeiro comando a `stdin` do seguinte. Para incluir também `stderr` em um pipe no Bash, pode-se usar `|&`:

```bash
comando |& outro_comando
```

Use esse recurso quando fizer sentido processar tanto os resultados normais quanto as mensagens de erro.

## 2. Ferramentas de texto e scripts

Texto é importante no Linux porque muitos arquivos de configuração, logs, scripts e resultados de comandos são apresentados como texto. Ferramentas de linha de comando ajudam a visualizar, filtrar, contar e reorganizar essas informações.

### Ferramentas comuns

| Comando | Uso comum |
| --- | --- |
| `cat` | Exibe o conteúdo de arquivos curtos ou concatena arquivos. |
| `less` | Permite percorrer arquivos longos página por página. |
| `head` | Exibe as primeiras linhas de um arquivo. |
| `tail` | Exibe as últimas linhas de um arquivo. |
| `grep` | Procura linhas que correspondem a um padrão. |
| `wc` | Conta linhas, palavras e bytes ou caracteres. |
| `sort` | Ordena linhas. |
| `cut` | Extrai campos ou trechos de cada linha. |

Exemplos:

```bash
cat anotacoes.txt
```

```bash
less /var/log/syslog
```

O nome e a disponibilidade de arquivos de log variam entre distribuições. Em alguns sistemas, os logs são consultados principalmente com `journalctl`.

```bash
head -n 5 anotacoes.txt
tail -n 10 anotacoes.txt
grep "erro" aplicacao.log
wc -l anotacoes.txt
sort nomes.txt
```

Para acompanhar novas linhas acrescentadas a um arquivo de log:

```bash
tail -f aplicacao.log
```

Pressione `Ctrl + C` para interromper esse acompanhamento.

Muitas dessas ferramentas aceitam nomes de arquivos como argumentos e também podem ler dados de `stdin`. Isso permite combiná-las com pipes:

```bash
cat nomes.txt | sort
```

Como `sort` pode ler o arquivo diretamente, uma forma mais simples é:

```bash
sort nomes.txt
```

Outro exemplo:

```bash
grep "erro" aplicacao.log | wc -l
```

Esse comando conta quantas linhas do arquivo contêm o texto `erro`.

### Padrões em `grep`

`grep` procura padrões nas linhas de um texto. No uso básico, o padrão é interpretado como uma expressão regular, não necessariamente como uma frase literal.

Para ignorar diferenças entre letras maiúsculas e minúsculas:

```bash
grep -i "erro" aplicacao.log
```

Para incluir os números das linhas correspondentes:

```bash
grep -n "erro" aplicacao.log
```

Para procurar texto literalmente quando ele contém caracteres especiais de expressões regulares, use a opção `-F`:

```bash
grep -F "valor[1]" configuracao.txt
```

### O que é um script?

Um **script** é um arquivo de texto que contém instruções para um interpretador, como Bash. Scripts permitem registrar tarefas e repeti-las sem redigitar cada comando.

Um script Bash pode começar com uma linha chamada **shebang**, que indica qual interpretador deve ser usado:

```bash
#!/usr/bin/env bash
```

Exemplo de script:

```bash
#!/usr/bin/env bash

printf 'Usuário atual: %s\n' "$USER"
printf 'Diretório atual: %s\n' "$PWD"
```

Salve o conteúdo em um arquivo, por exemplo, `informacoes.sh`. Para executá-lo usando Bash:

```bash
bash informacoes.sh
```

Outra forma é conceder permissão de execução e iniciá-lo pelo caminho:

```bash
chmod u+x informacoes.sh
./informacoes.sh
```

O arquivo precisa estar em um formato que o interpretador consiga ler. A permissão de execução não transforma automaticamente qualquer arquivo em um programa válido.

### Parâmetros e variáveis em Bash

Um script pode receber argumentos. Dentro do script:

- `$0` representa o nome usado para iniciar o script;
- `$1`, `$2` e assim por diante representam argumentos posicionais;
- `$#` representa a quantidade de argumentos;
- `"$@"` representa todos os argumentos, preservando cada um como um elemento separado.

Exemplo:

```bash
#!/usr/bin/env bash

printf 'Script: %s\n' "$0"
printf 'Quantidade de argumentos: %s\n' "$#"

for argumento in "$@"; do
    printf 'Argumento: %s\n' "$argumento"
done
```

Uma boa prática é colocar variáveis entre aspas quando usadas como argumentos:

```bash
mkdir -p "$HOME/relatorios"
```

Isso evita que espaços ou caracteres especiais no valor sejam interpretados como separadores ou padrões pelo shell.

### Condições e códigos de saída

Programas normalmente retornam um **código de saída** ao terminar. Por convenção, `0` indica sucesso e valores diferentes de `0` indicam algum tipo de falha ou condição especial.

No Bash, o código do último comando pode ser consultado com:

```bash
echo "$?"
```

Uma condição simples pode verificar se um comando terminou com sucesso:

```bash
if grep -q "Linux" anotacoes.txt; then
    printf 'O texto foi encontrado.\n'
else
    printf 'O texto não foi encontrado.\n'
fi
```

A opção `-q` faz com que `grep` não exiba as linhas correspondentes; o resultado é indicado pelo código de saída.

### Segurança ao executar scripts

Antes de executar um script, leia seu conteúdo e confirme sua origem. Scripts podem criar, alterar ou apagar arquivos e executar programas com as permissões do usuário que os iniciou.

Tenha cuidado especial com scripts executados com `sudo`. Privilégios administrativos aumentam o impacto de comandos incorretos ou maliciosos.

## 3. Edição de arquivos de texto

Arquivos de configuração e scripts podem ser editados com editores gráficos ou de terminal. A escolha depende do ambiente e da tarefa.

### Editores em terminal

`nano` é um editor de terminal considerado simples para iniciantes:

```bash
nano anotacoes.txt
```

O próprio editor mostra atalhos na parte inferior da tela. Em geral, `Ctrl + O` grava o arquivo e `Ctrl + X` fecha o editor.

`neovim`, `vim` e `vi` são editores modais. Eles têm modos diferentes para inserir texto e executar comandos. O modo normal é usado para navegar e realizar ações; para inserir texto, é necessário entrar em um modo de inserção. Como os atalhos variam, consulte uma referência introdutória antes de editar arquivos importantes.

### Cuidados ao editar configurações

Antes de alterar um arquivo de configuração:

1. Identifique para que serve o arquivo.
2. Leia o conteúdo atual.
3. Crie uma cópia de segurança quando a mudança puder afetar o sistema.
4. Altere apenas as linhas necessárias.
5. Confira se o programa aceita a nova configuração.
6. Não edite arquivos do sistema com privilégios administrativos sem necessidade.

Uma cópia simples pode ser criada assim:

```bash
cp configuracao.conf configuracao.conf.backup
```

O caminho e as permissões do arquivo podem exigir privilégios administrativos. Não use `sudo` sem confirmar que o arquivo realmente pertence ao sistema e que a alteração é necessária.

### Codificação e finais de linha

Arquivos de texto podem usar diferentes codificações de caracteres e formatos de final de linha. Isso pode causar problemas quando um arquivo é editado em sistemas diferentes.

Se um script apresentar erros inesperados, verifique se:

- o shebang está correto;
- o arquivo tem permissão de execução, se necessário;
- os finais de linha são compatíveis com o sistema;
- o interpretador indicado está instalado;
- o script não depende de caminhos ou variáveis que só existem em outro computador.