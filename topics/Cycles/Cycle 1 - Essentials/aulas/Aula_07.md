
## 1. O que significa segurança?

Segurança em computação envolve proteger sistemas, contas e dados contra acesso, alteração, interrupção ou divulgação não autorizados.

Nenhum sistema é automaticamente seguro em todas as situações. A segurança depende da configuração, dos programas instalados, da forma como o sistema é usado e das ameaças que se pretende reduzir.

O Linux oferece recursos importantes de controle de acesso, mas isso não significa que todo sistema Linux seja invulnerável. Atualizações, permissões corretas e hábitos cuidadosos continuam sendo necessários.


## 2. O princípio do menor privilégio

O **princípio do menor privilégio** recomenda dar a cada usuário ou programa apenas as permissões necessárias para realizar sua tarefa — e não mais do que isso.

No uso cotidiano, `iseiko` e `gathddu` devem trabalhar com suas contas comuns, sem usar a conta `root` continuamente. Quando uma tarefa administrativa realmente exigir privilégios elevados, o `sudo` pode ser usado, se a conta estiver autorizada.

Esse princípio também se aplica a programas e serviços. Se um serviço não precisa acessar todos os arquivos do sistema, ele deve funcionar com permissões limitadas sempre que possível.

Reduzir privilégios diminui o impacto de erros e limita o que um programa comprometido poderia fazer.


## 3. Usuários, grupos e permissões

As permissões definem quem pode ler, alterar ou executar arquivos e diretórios. Elas ajudam a proteger informações pessoais e arquivos importantes do sistema.

Por exemplo, arquivos pessoais de `iseiko` não precisam ser acessíveis a `gathddu` se não houver uma razão para compartilhá-los. Quando há necessidade de colaboração, o acesso pode ser concedido de forma intencional, por exemplo, usando um grupo apropriado ou permissões específicas.

Ao consultar permissões com:

```bash
ls -l
```

você verá informações sobre o proprietário, o grupo associado e as permissões para proprietário, grupo e outros usuários.

Antes de alterar permissões:

- confirme qual arquivo ou diretório será afetado;
- conceda somente o acesso necessário;
- evite permissões amplas sem compreender o efeito;
- tenha cuidado especial com alterações recursivas e arquivos do sistema.

Permissões incorretas podem expor dados ou impedir que programas funcionem. Em particular, conceder escrita a “outros” em arquivos importantes pode permitir que usuários não autorizados os alterem.


## 4. Uso cuidadoso de `sudo`

`sudo` permite executar um comando com privilégios administrativos, de acordo com a configuração do sistema. Deve ser usado somente quando a operação precisar de privilégios elevados.

Antes de usar `sudo`:

- Leia o comando completo.
- Confirme o arquivo, dispositivo ou configuração que será afetado.
- Entenda as opções e o efeito esperado.
- Não execute comandos de fontes desconhecidas sem verificá-los.

Evite copiar comandos administrativos sem compreender o que fazem. Um comando destrutivo executado com privilégios elevados pode afetar todo o sistema e os dados de outros usuários.


## 5. Atualizações e correções

Atualizações podem corrigir falhas de segurança, erros e problemas de compatibilidade. Manter o sistema atualizado é uma prática importante, especialmente quando o computador está conectado à rede.

A forma de atualizar depende da distribuição. Em sistemas baseados em Debian ou Ubuntu, por exemplo, o gerenciador de pacotes APT é usado para consultar e instalar atualizações. Fedora e Arch Linux usam ferramentas diferentes.

Consulte as instruções oficiais da sua distribuição e leia as mudanças propostas antes de confirmar atualizações importantes. Em ambientes de produção, servidores ou sistemas críticos, as atualizações devem ser planejadas e testadas conforme a necessidade.

> Atualizar é importante, mas não elimina todos os riscos. Também é necessário manter cópias de segurança e usar fontes confiáveis para instalar programas.


## 6. Instalação de programas e fontes confiáveis

Programas podem executar ações com as permissões da conta que os iniciou. Por isso, instalar e executar software de fontes desconhecidas pode colocar o sistema e os dados em risco.

Boas práticas incluem:

- preferir os repositórios oficiais da distribuição;
- conferir a origem de pacotes baixados diretamente;
- evitar scripts que pedem privilégios administrativos sem explicar o que fazem;
- não instalar programas apenas porque um site ou uma mensagem desconhecida recomendou;
- remover programas que não são mais necessários, quando apropriado.

Um pacote assinado ou hospedado em um repositório conhecido pode oferecer mecanismos de autenticidade, mas ainda é importante verificar se a fonte é a esperada.


## 7. Senhas e proteção de contas

Cada pessoa deve usar sua própria conta. Compartilhar a mesma conta dificulta identificar quem realizou uma ação e pode expor os arquivos pessoais de todos que usam aquela conta.

Use senhas únicas e difíceis de adivinhar, especialmente para contas administrativas e serviços acessíveis pela rede. Não compartilhe senhas em mensagens, arquivos públicos ou comandos que possam ficar registrados no histórico do terminal.

Quando disponível, use autenticação multifator em serviços online. A autenticação multifator complementa a senha com uma segunda forma de comprovar a identidade.

Bloquear a sessão quando você se afasta do computador também ajuda a reduzir o risco de acesso físico não autorizado.


## 8. Segurança física, backups e recuperação

Segurança não se limita a impedir ataques pela rede. A perda, falha ou dano de um dispositivo também pode causar indisponibilidade ou perda de dados.

Mantenha cópias de segurança dos arquivos importantes em um local separado do dispositivo principal. Sempre que possível, verifique se os backups podem ser restaurados.

Um backup armazenado apenas no mesmo disco que os dados originais pode ser perdido junto com eles. Sincronização de arquivos também não é necessariamente backup: alterações ou exclusões podem ser replicadas para todos os dispositivos sincronizados.

Antes de mudanças importantes, como particionar discos ou editar configurações críticas, faça backup e tenha um plano de recuperação.


## 9. Segurança ao usar a rede

Quando um computador oferece serviços pela rede, como acesso remoto, esses serviços podem ser acessados por outros dispositivos. Mantenha ativos apenas os serviços necessários e configure cada um de acordo com a documentação oficial.

Em uma introdução à segurança, alguns cuidados importantes são:

- usar redes confiáveis sempre que possível;
- manter serviços e programas atualizados;
- não abrir portas ou habilitar acesso remoto sem necessidade;
- proteger contas usadas para acesso remoto;
- evitar executar comandos recebidos de fontes desconhecidas;
- desconfiar de mensagens que pressionam você a instalar algo ou revelar credenciais.

Firewall, SSH e configuração de rede serão estudados com mais detalhes em outros tópicos.


## 10. Hábitos básicos de segurança

Antes de instalar software ou executar um comando administrativo, pergunte a si mesmo:

- Sei de onde veio esse comando ou programa?
- Entendo o que ele vai fazer?
- Ele precisa realmente de privilégios administrativos?
- Estou usando a conta correta?
- Tenho cópia de segurança dos dados importantes?
- Consigo desfazer ou recuperar a mudança se algo der errado?

Essas perguntas não substituem ferramentas técnicas, mas ajudam a evitar muitos erros comuns.
