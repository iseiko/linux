# Tópico 31 — Configuração de rede e serviços básicos

Uma distribuição com suporte a rede precisa configurar interfaces, endereços IP, rotas e resolução de nomes. Também precisa iniciar os serviços necessários e proteger os pontos de acesso oferecidos pela máquina.

O kernel fornece a pilha de rede e os drivers, mas programas de espaço de usuário configuram interfaces e coordenam conexões. Ferramentas como `iproute2` permitem inspecionar e alterar configurações de rede; clientes DHCP e gerenciadores de rede podem automatizar parte desse trabalho.

## Interfaces de rede

Uma interface de rede representa uma conexão disponível ao sistema, física ou virtual. Nomes comuns incluem `enp0s3`, `eth0` e `wlan0`, mas a nomenclatura depende do sistema.

Para listar interfaces:

```bash
ip link show
```

Para consultar endereços IP:

```bash
ip address show
```

A interface `lo` é o loopback, usado para comunicação local dentro da própria máquina. O endereço IPv4 `127.0.0.1` costuma ser associado a ele.

Uma interface pode estar administrativamente ativa ou inativa e ainda assim não ter conectividade. O estado do link, a configuração de endereço e as rotas são aspectos relacionados, mas diferentes.

Em um laboratório, uma interface pode ser habilitada com:

```bash
sudo ip link set enp0s3 up
```

Substitua `enp0s3` pelo nome real obtido no seu sistema. Alterações manuais feitas com `ip` normalmente não persistem após reinicialização e podem conflitar com NetworkManager ou outros gerenciadores.

## Endereços IP e sub-redes

Um endereço IP identifica uma interface em uma rede. A notação CIDR associa ao endereço um prefixo que indica a parte da rede. Por exemplo, `/24` corresponde a uma máscara IPv4 comum de `255.255.255.0`.

Em uma configuração estática, o administrador define o endereço apropriado para a rede. Exemplo ilustrativo:

```bash
sudo ip address add 192.168.1.100/24 dev enp0s3
```

Use apenas valores compatíveis com a rede de laboratório. Um endereço já usado por outro dispositivo pode causar conflito; um endereço fora da sub-rede pode impedir a comunicação.

## Rotas e gateway

A tabela de rotas indica por onde enviar tráfego destinado a diferentes redes. Uma **rota padrão** é usada quando não existe uma rota mais específica. Em uma rede doméstica, ela normalmente aponta para o roteador local.

Para consultar rotas:

```bash
ip route show
```

Um exemplo de rota padrão é:

```bash
sudo ip route add default via 192.168.1.1
```

Esse endereço é apenas ilustrativo; o gateway correto depende da rede. Uma rota incorreta pode interromper o acesso a redes externas.

## DHCP

O **DHCP** (*Dynamic Host Configuration Protocol*) permite que um cliente obtenha automaticamente configurações de rede, como endereço IP, prefixo, gateway e servidores DNS.

A solicitação é atendida por um servidor DHCP, frequentemente configurado no roteador da rede local. O cliente pode renovar a concessão periodicamente.

Em sistemas que incluem BusyBox, `udhcpc` pode ser usado como cliente DHCP:

```bash
sudo udhcpc -i enp0s3
```

O nome da interface deve corresponder ao sistema. O cliente pode executar scripts que alteram rotas e configuração de DNS; examine a configuração antes de usá-lo em um sistema customizado.

## DNS

O DNS traduz nomes de domínio em endereços IP. A resolução pode envolver bibliotecas do sistema, serviços locais e servidores DNS configurados.

`/etc/resolv.conf` é usado em muitas configurações para indicar servidores DNS, mas frequentemente é gerenciado automaticamente por NetworkManager, DHCP ou outro serviço. Editá-lo diretamente pode ter efeito temporário ou ser sobrescrito.

Um exemplo ilustrativo de conteúdo é:

```text
nameserver 1.1.1.1
nameserver 8.8.8.8
```

Os endereços são exemplos de resolvedores públicos; escolha servidores apropriados à sua rede e política. Em sistemas customizados, defina qual componente será responsável por manter a configuração de DNS.

## Diagnóstico básico

Para verificar interfaces, endereços e rotas:

```bash
ip link show
ip address show
ip route show
```

Para testar conectividade IP, pode-se usar `ping`, se estiver instalado e se a rede permitir ICMP:

```bash
ping -c 3 192.168.1.1
```

Falha no `ping` não prova necessariamente que a rede esteja indisponível; o tráfego ICMP pode ser filtrado. Para separar problemas, confira primeiro link e endereço, depois rota, e por fim resolução DNS.

## Serviços básicos

Um serviço é um programa ou conjunto de processos que oferece uma função contínua, como acesso remoto ou sincronização de horário.

SSH permite acesso remoto seguro quando configurado corretamente. Antes de iniciar um servidor SSH:

- confirme que o acesso remoto é realmente necessário;
- use autenticação e contas adequadas;
- mantenha o software atualizado;
- restrinja o acesso conforme a rede e a política;
- não exponha o serviço à internet sem compreender os riscos.

Outros serviços, como sincronização de tempo ou DNS local, também precisam ser escolhidos e configurados de acordo com a finalidade da distribuição.

## Firewall

Um firewall controla tráfego de rede conforme regras definidas. O kernel Linux oferece mecanismos de filtragem; ferramentas de espaço de usuário configuram as regras. Sistemas podem usar `nftables`, `iptables` ou ferramentas de nível mais alto.

Uma configuração incorreta pode bloquear conexões legítimas ou permitir tráfego indesejado. Não aplique regras de firewall sem entender interfaces, direção do tráfego e política desejada. Teste as regras em uma máquina virtual e mantenha uma forma de recuperar o acesso.


# Tópico 32 — Gerenciamento de pacotes customizado

Um gerenciador de pacotes permite instalar, atualizar, consultar e remover programas de forma organizada. Criar um gerenciador para uma distribuição própria envolve mais do que extrair arquivos: é preciso definir formato, metadados, dependências, repositórios, integridade e atualização.

## Decisões de projeto

Antes de implementar o gerenciador, defina:

- qual problema ele deve resolver;
- quais arquiteturas e sistemas de arquivos serão suportados;
- onde os pacotes e o banco de dados local ficarão;
- como versões e dependências serão representadas;
- como os arquivos serão instalados e removidos;
- como os pacotes e repositórios serão autenticados.

Para um projeto didático, pode-se começar com um formato simples de arquivo compactado e um manifesto que descreva nome, versão, arquitetura, dependências e arquivos. Isso não deve ser apresentado como seguro para produção sem mecanismos adequados de validação e assinatura.

## Organização dos pacotes

Um pacote precisa ser identificável e reproduzível. Uma convenção de nome pode incluir nome do software, versão e arquitetura, por exemplo:

```text
nome-versao-arquitetura.pkg
```

O pacote pode conter os arquivos destinados à árvore do sistema e metadados separados. A instalação deve preservar permissões, proprietários, links e arquivos especiais de acordo com a política da distribuição.

Não permita que caminhos internos do pacote sejam extraídos sem validação. Um arquivo malicioso pode conter caminhos absolutos ou componentes `..` e tentar escrever fora do diretório de instalação.

## Banco de dados local

O gerenciador precisa registrar os pacotes instalados. Um registro pode armazenar:

- nome e versão;
- arquitetura;
- origem;
- dependências;
- lista de arquivos instalados;
- informações de integridade.

A lista de arquivos é importante para remover um pacote sem apagar arquivos de outros pacotes. Ela também permite detectar conflitos quando dois pacotes tentam instalar o mesmo caminho.

O banco de dados deve ser atualizado de forma consistente. Uma interrupção durante a instalação não deve deixar o sistema em um estado que pareça concluído, mas esteja parcialmente instalado.

## Dependências e versões

Uma dependência declara que um pacote precisa de outro pacote ou de uma versão mínima para funcionar. Um modelo simples pode representar dependências por nome e faixa de versão.

O gerenciador deve detectar:

- dependências ausentes;
- dependências circulares;
- conflitos entre versões;
- remoções que quebrariam outros pacotes;
- atualizações incompatíveis.

Resolver dependências pode ficar complexo. Documente as limitações do projeto e não alegue que um gerenciador suporta resolução completa se ele apenas instala pacotes em uma ordem fornecida.

## Repositórios e atualizações

Um repositório é uma coleção organizada de pacotes e metadados. O cliente pode baixar um índice e localizar versões disponíveis.

O índice deve ser associado a um mecanismo de integridade e autenticidade. HTTPS protege a conexão durante o transporte, mas não substitui necessariamente a verificação criptográfica dos metadados e pacotes.

Atualizações devem considerar:

- compatibilidade de arquitetura;
- versões e dependências;
- integridade dos arquivos baixados;
- tratamento de falhas;
- possibilidade de recuperação;
- mudanças em arquivos de configuração.

A substituição de arquivos do sistema deve ser atômica sempre que possível ou ter uma estratégia para recuperar o estado anterior.

## Assinaturas e confiança

Uma assinatura digital permite verificar que um pacote ou índice foi produzido por quem controla uma chave confiável e que o conteúdo não foi alterado depois da assinatura.

A distribuição precisa definir como as chaves públicas são entregues e atualizadas, como chaves comprometidas são revogadas e como a confiança inicial é estabelecida. Não inclua chaves privadas de assinatura no sistema distribuído.

Checksums detectam alterações quando o valor esperado é confiável, mas um checksum baixado do mesmo local comprometido que o pacote não prova a autenticidade do fornecedor.

## Scripts de instalação

Scripts executados durante instalação ou remoção podem modificar o sistema e, normalmente, rodam com privilégios elevados. Eles aumentam a complexidade e o risco.

Prefira operações declarativas quando possível. Se scripts forem necessários:

- mantenha-os curtos e revisáveis;
- valide entradas e caminhos;
- trate falhas explicitamente;
- evite baixar ou executar conteúdo adicional sem verificação;
- documente efeitos e requisitos;
- teste instalação, atualização e remoção em máquinas virtuais descartáveis.

## Automatização e reprodutibilidade

Automatizar builds ajuda a produzir pacotes consistentes. Registre versões do código-fonte, ferramentas, opções de build e dependências. O mesmo processo deve produzir resultados verificáveis e documentados.

Uma pipeline de build pode gerar pacotes, metadados e checksums, mas a publicação deve ocorrer somente depois de testes e validações. Mantenha as chaves de assinatura fora dos ambientes de build não confiáveis.