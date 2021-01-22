[Documentacao_Projeto.docx](uploads/a13694094886014194df0a1a27d0af51/Documentacao_Projeto.docx)
# 1. Descrição do Projeto
## 1.1 Escopo
O projeto que será desenvolvido se trata de uma aplicação mobile que visa facilitar a troca de livros entre usuários e fomentar a interação e discussões
sobre livros assim como reunir pessoas com um hábito de leitura simular. Este projeto pode ser visualizado como uma aplicação Peer-to-Peer para livros ou uma biblioteca virtual. 

A necessidade de se desenvolver esta aplicação vem da percepção de que muitas pessoas que gostam de livros físicos possuem em suas estantes diversos livros parados os quais muitos não querem desapegar. O aplicativo apresentar uma solução para combater a ociosidade dos livros fazendo com que seja possível emprestá-los para leitores que possuem o interesse.

Cada usuário irá cadastrar no aplicativo os livros que possui em suas estantes e estão disponíveis para empréstimo. O usuário interessado no empréstimo irá fazer a solicitação e como forma de pagamento será utilizado o token da plataforma. O preço do empréstimo em sebinhos será definido pelo usuário emprestador, e o prazo de devolução será de 15 dias.

Outra funcionalidade do projeto será a criação de clubes de livros pelos usuários onde será possível associar pessoas com o gosto de leitura similar para debater sobre determinado livro. Esta funcionalidade visa promover a interação virtual e real entre usuários e estimular o aprendizado sobre determinado tópico. Em clube de livros poderá ser cadastrado uma lista de leitura, datas e o livro que está sendo lido no momento. A comunicação entre usuário será feita por fora do aplicativo através de outros aplicativos de mensagem como telegram.

## 1.2 Requisitos

### 1.2.1 Requisitos Funcionais
- Cadastro de Usuário
- Login / Autenticação no sistema
- Registro de Livros Pessoais (Estante)
- Busca por livro e perfis de usuários
- ~~Busca por cidade e clube~~(v2.0)
- Solicitação de empréstimo
- Registrar devolução de livro
- Notificações do sistema
- ~~Adicionar amigos~~(v2.0)
- Token do sistema (sebinhos)
- ~~Adquirir tokens~~(v2.0)
- Criar clube
- ~~Adicionar membros ao clube~~(v2.0)
- ~~Comentários sobre obras e traduções~~(v2.0)
- Participar de clube

### 1.2.2 Requisitos Não Funcionais
- Smartphone 
- Sistema operacional Android ou IOS
- O celular deverá ter disponível no mínimo uma internet 3g ou conectividade Wi-fi.
- Disponibilidade 24h/7d
- Memória Mínima de 150 mb
- Processador no mínimo 1.4 Ghz

## 1.3 Tecnologias
Para o desenvolvimento do projeto serão usadas as tecnologias Flutter que permite que o produto final seja entregue tanto em IOS quanto para Android e Firebase como servidor e banco de dados. 

# 2. Diagramas de Caso de Uso

![photo5121132482366908410](uploads/2ae9cc3d6fcdaccaf6b5ce5e513c4312/photo5121132482366908410.jpg)

![photo5120630035617785866](uploads/a0a2c3c343cc79c6a5639860efc64a7a/photo5120630035617785866.jpg)

![photo5120630035617785865](uploads/bb47101655c7b2997f10dd9e941df0e3/photo5120630035617785865.jpg)

## 2.1 Descrição dos casos de uso
### 2.1.1 Título:​ Cadastro no sistema 
- Descrição: Usuário irá se cadastrar para começar usar o aplicativo. ​ 
- Ator:​ Usuário, Sistema de Registro
- Pré-condição:
  - Usuário deve ter efetuado o download do aplicativo.
- Fluxo Principal:
  - O caso de uso começa quando o usuário seleciona a opção cadastrar
  - O usuário fornece suas informações pessoais (nome, sobrenome, email, senha)
  - Usuário recebe a informação de que o cadastro foi efetuado.
- Fluxo Alternativo:
  - Após o usuário já está cadastrado ele fornece os dados para login (e-mail e senha ou conta do google)
  - O usuário é logado no sistema caso as informações estejam corretas.
  - Não estando corretas o usuário poderá recuperar senha ou realizar cadastro
- Pós-condição:
  - Sistema deve registrar o cadastro do usuário e logá-lo.
### 2.1.2 Título:​ Logar no sistema
- Descrição: Usuário irá realizar login para receber permissão de uso do sistema.
- Ator:​ Usuário
- Pré-condição:
  - Usuário deve estar cadastrado no aplicativo.
- Fluxo Principal:
  - O caso de uso começa quando o usuário seleciona a opção entrar ou logar
  - O usuário fornece suas informações pessoais (email e senha ou conta do google)
  - Usuário é logado no sistema caso estejam corretas.
  - Não estando correta usuário poderá recuperar senha ou realizar cadastrado.
- Pós-condição:
  - Sistema deve permitir acesso do usuário a plataforma.

### 2.1.3 Título:​ Cadastrar livro à estante
- Descrição: Usuário irá os exemplares de livros que possui em seu acervo físico na sua estante. ​ 
- Ator:​ Usuário, estante  
- Pré-condição:
  - Usuário deve estar cadastrado na plataforma
  - Usuário deve estar logado na plataforma
- Fluxo Principal:
  - O caso de uso começa quando o usuário seleciona a opção cadastrar livro
  - O usuário busca nos livros cadastrados na plataforma o exemplar que queira adicionar a sua estante.
  - Achado o livro, o exemplar é adicionado na sua estante.
  - Não estando cadastrado usuário fornece informações do livro (título, autor, descrição) ou código ISBN.
  - Livro é adicionado a estante.
- Fluxo: alternativo:
  - O livro não está cadastrado
  - O usuário informa o ISBN do livro
  - O novo livro é cadastrado na plataforma 
- Pós-condição:
  - Sistema deve adicionar o livro a estante.

### 2.1.4 Título:​ Solicitar Empréstimo.
- Descrição: Recebedor irá solicitar ao Emprestador um empréstimo de um livro. ​ 
- Ator:​ Recebedor, Emprestador
- Pré-condição:
  - Recebedor e Emprestador devem estar cadastrados na plataforma
  - Recebedor deve estar logado na plataforma
  - Livro deve estar em estado disponível
- Fluxo Principal:
  - O caso de uso começa quando o Recebedor seleciona a opção pedir emprestado.
  - O Recebedor irá optar por utilizar os sebinhos (moeda) para solicitação de empréstimo
  - O Emprestador receberá uma notificação sobre a solicitação de empréstimo.
  - O Emprestador poderá aceitar o empréstimo ou não.
  - Após o aceite, recebedor confirmará o recebimento do livro físico.
  - Sebinhos são debitados da conta do recebedor.
  - Livro é alterado para o modo “emprestado”.
  - O empréstimo é aberto no sistema
  - Após 15 dias o empréstimo é renovado ou o livro é devolvido.
- Fluxo Alternativo:
  - O caso de uso começa quando o usuário recebedor seleciona a opção pedir emprestado.
  - O recebedor irá optar por trocar por um livro da estante do emprestador.
  - O emprestador receberá uma notificação sobre a solicitação de empréstimo.
  - O emprestador poderá aceitar o empréstimo ou não.
  - Após o aceite, recebedor e emprestador irão confirmar o recebimento dos livros trocados.
  - Livro são alterados para o modo “emprestado”.
  - O empréstimo é aberto no sistema
  - Após 15 dias o empréstimo é renovado ou os livros são devolvidos.
- Pós-condição:
  - Sistema deve enviar notificação de empŕéstimo.
  - Sistema deve alterar o status do livro na estante e criar um empréstimo no perfil do usuário.

### 2.1.5 Título:​ Registrar devolução.
- Descrição: Usuário que efetuou empréstimo registra a devolução do livro ao sistema e avalia o usuário que pediu emprestado.
- Ator:​ Recebedor, Emprestador
- Pré-condição:
  - Emprestador e Recebedor devem estar cadastrado na plataforma
  - Emprestador e Recebedor devem estar logado na plataforma
  - Usuário deve ter realizado um empréstimo.
- Fluxo Principal:
  - O caso de uso começa quando o Emprestador seleciona a opção registrar devolução.
  - O empréstimo criado pelo sistema é encerrado.
  - O livro tem o seu status alterado para disponível.
  - O Recebedor é avaliado no sistema de estrelas, haverá a opção de comentar sobre o empréstimo e estado do livro.
- Pós-condição:
  - Sistema deve alterar status do livro.
  - Sistema deve encerrar o empréstimo.
  - Sistema deve registrar avaliação e comentários.

### 2.1.6 Título:​ Criar clube de livro.
- Descrição: Usuário irá criar clube de livros. ​ 
- Ator:​ Usuário
- Pré-condição:
  - Usuário deve estar cadastrado na plataforma
  - Usuário deve estar logado na plataforma
- Fluxo Principal:
  - O caso de uso começa quando o usuário seleciona a opção criar clube
  - Usuário fornece informações como nome, descrição, local de encontro.
  - Clube é criado.
- Pós-condição:
  - Sistema deve registrar o clube para que seja encontrado por outros usuários.

### 2.1.7 Título: Participar de clube do livro.
- Ator: Usuário
- Pré-condição:
  - Usuário deve estar cadastrado na plataforma
  - Usuário deve estar logado na plataforma
  - Clube existir no sistema
- Fluxo Principal:
  - O caso de uso começa quando o usuário seleciona a opção participar de clube.
  - Usuário é adicionado ao clube pelo sistema.
- Pós-condição:
  - Sistema deve registrar que um novo usuário foi adicionado ao clube.

## 3 Diagrama de Classes de Análise
![photo5121132482366908411](uploads/14006e7ded3d6337ad0b2895de5e2639/photo5121132482366908411.jpg)

## Diagramas de Seqüencia
![photo5121053742731470874](uploads/e4cbd7664ded189c0666bdb484c03a15/photo5121053742731470874.jpg)

![photo5120630035617785868](uploads/82ee95392cad109f44f240d29dade338/photo5120630035617785868.jpg)

## 5. Diagramas de Estado
### 5.1 Diagrama de Estado do Objeto Livro
![photo5121132482366908414](uploads/8ee5941f810a8cec7ea1b198130af97f/photo5121132482366908414.jpg)

### 5.2 Diagrama de Estado do Objeto Empréstimo
![photo5120630035617785869](uploads/57ed332e3138343bfa97053b84a5bfb7/photo5120630035617785869.jpg)

## 6. Diagrama de Atividade
![photo5121132482366908412](uploads/b2b04ea74cf267f8fd3857eeec26cfa1/photo5121132482366908412.jpg)
![photo5121132482366908413](uploads/042a72b1608173c7b5b412b045c6e26e/photo5121132482366908413.jpg)
![photo5121053742731470873](uploads/617e77c8271ac04741af9ab1c991f9c0/photo5121053742731470873.jpg)

