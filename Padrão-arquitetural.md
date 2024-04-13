 # Padrão arquitetural # 

Link do nosso Documento Arquitetural
https://drive.google.com/file/d/1zwfC86_bdiUo9zkSCo21OqidHU-Ac41D/view?usp=sharing

***

Link da nossa imagem arquitetural
https://drive.google.com/file/d/1Y8qKCxMx0zAZhWrK_m1Ly6EVsIJ5C27D/view?usp=sharing

***

1. Introdução
Este documento descreve a arquitetura proposta para um sistema de
jogo de perguntas, com o objetivo de fornecer uma estrutura robusta e
escalável para suportar as funcionalidades necessárias. O software em
questão é projetado para oferecer uma experiência envolvente e interativa
aos usuários, permitindo que participem de um jogo de perguntas e respostas
com a possibilidade de ganhar prêmios em dinheiro.
O objetivo principal do software é criar um ambiente virtual que simule
um popular jogo de perguntas (Show do milhão), onde os usuários podem
testar seus conhecimentos e habilidades respondendo a uma série de
perguntas de múltipla escolha. O foco deste software será voltado ao
entretenimento e engajamento do usuário, desafio intelectual, segurança e
integridade dos dados, gerenciamento de contas e dados do usuário,
escalabilidade e manutenibilidade, recompensas e incentivos (ao ser obtido o
“dinheiro” do acerto das questões), entre outras.
2. Frontend (JavaScript/React/HTML/CSS)
• Componentes React:
o Organização do frontend em componentes React reutilizáveis.
o Separar componentes para diferentes partes da aplicação, como
criação de conta, login, jogo de perguntas, perfil do usuário, etc.
o Gerenciar o estado da aplicação usando o React Context ou Redux
para armazenar informações globais, como dados do usuário logado,
estado do jogo atual, etc.
• Estilo (CSS):
o Utilização de CSS para estilização dos componentes e páginas.
o Pode-se considerar o uso de bibliotecas como Material-UI, Bootstrap,
ou Styled Components para facilitar a estilização e manutenção.

• Comunicação com Backend:
o Implementar chamadas assíncronas para o backend usando o fetch
API ou axios para enviar e receber dados do servidor.
o Implementar chamadas assíncronas para o backend usando o fetch
API ou axios para enviar e receber dados do servidor.

3. Backend (C#)

• Camada de Aplicação (Application Layer):
o Implementar uma estrutura baseada em MVC (Model-View-Controller)
ou similares para separar a lógica de negócios da interface do usuário
e da camada de dados.
o Criar controladores que respondam às requisições HTTP provenientes
do frontend e coordenem as operações de negócio.
o Utilizar serviços para encapsular a lógica de negócio e manter a
separação de preocupações.
• Camada de Serviços (Services Layer):
o Implementar serviços que encapsulem a lógica de negócio específica
do jogo de perguntas, como gerenciamento de contas, gerenciamento
de perguntas, mecânica do jogo, etc.
o Esses serviços podem ser injetados nos controladores e reutilizados
em diferentes partes da aplicação.
• Acesso a Dados (Data Access Layer):
o Implementar classes de acesso a dados usando Entity Framework
Core para interagir com o banco de dados SQL Server.
o Mapear entidades de banco de dados para classes de modelo usando
o ORM (Object-Relational Mapping) do Entity Framework Core.
• Segurança:
o Implementar autenticação e autorização usando JWT (JSON Web
Tokens) para proteger rotas e operações sensíveis.
o Validar e sanitizar dados de entrada para prevenir vulnerabilidades
como SQL Injection e Cross-Site Scripting (XSS).

4. Banco de Dados (SQL Server)
• Modelo de Dados:
o Definir um modelo de dados que represente entidades como usuários,
perguntas, respostas, partidas jogadas, etc.

o Criar tabelas, relacionamentos e índices necessários para garantir a
integridade e performance dos dados.
• Stored Procedures e Triggers:
o Utilizar stored procedures e triggers para encapsular lógica de banco
de dados complexa e garantir consistência e segurança dos dados.

5. Fluxo de Funcionamento

• O frontend envia requisições HTTP para o backend através de endpoints
RESTful.
• O backend processa as requisições, interage com o banco de dados
quando necessário e retorna respostas adequadas para o frontend.
• O frontend atualiza dinamicamente sua interface com base nas respostas
recebidas do backend, garantindo uma experiência de usuário interativa e
responsiva.

6. Considerações Finais

• Será ultilizado princípios de design orientado a objetos, como SOLID, para
garantir um código limpo e modular.
• Será implementado testes unitários e de integração para garantir a
qualidade e robustez do sistema.
• Será monitorado e otimizado o desempenho da aplicação, especialmente
em relação ao acesso ao banco de dados e interações frontend-backend.
• Com este modelo arquitetural, é fornecido uma base sólida para a
implementação do jogo de perguntas, utilizando tecnologias modernas e
boas práticas de desenvolvimento. A estrutura proposta permite
escalabilidade, manutenção e extensibilidade da aplicação ao longo do
tempo.