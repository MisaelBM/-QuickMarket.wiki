# Introdução

O backend do QuickMarket é responsável por gerenciar a lógica de negócios, interagir com o banco de dados, processar requisições do frontend e integrar com serviços externos, como APIs de geolocalização e pagamento. Ele segue uma abordagem RESTful para expor endpoints seguros e eficientes, garantindo escalabilidade e conformidade com padrões de segurança como LGPD. Esta documentação foi ajustada com base nas páginas de Arquitetura, Database, Design e Home do wiki, incorporando detalhes sobre prototipação, fluxos de dados atualizados, estrutura de banco de dados relevante e decisões arquiteturais consistentes

# Requisitos do Backend

- Conectar-se com Banco de Dados (MySQL, conforme definido na documentação de Database).
- Conectar-se com API de Geolocalização (ex.: Google Maps API para cálculos de distância e latitude/longitude).
- Conectar-se com API de Pagamento (PagSeguro ou Mercado Pago, com armazenamento de transações seguras).
- Fornecer APIs RESTful ao Front-end (usando autenticação JWT para sessões seguras).
- Suportar escalabilidade com load balancing e caching (ex.: Redis para sessões).
- Garantir segurança contra SQL Injection, rate limiting e proteção de dados pessoais.

# Tecnologias

O backend é desenvolvido em PHP 8.3 puro para maior controle e simplicidade inicial, com possibilidade de migração para frameworks como Laravel ou Slim no futuro para facilitar roteamento, autenticação e validações. Essa escolha alinha com a maturidade do PHP para aplicações web, compatibilidade com servidores como Apache/Nginx e integração com MySQL.
Outras tecnologias integradas:

- Banco de Dados: MySQL (detalhado na documentação de Database).
- Autenticação: JWT para tokens seguros e sessões.
- ORM: Prepared Statements nativos do PHP (ou Eloquent se migrado para Laravel).
- Ferramentas de Prototipação: Draw.io para fluxogramas e Diagramas UML.

# Prototipação

Antes da implementação, o backend é prototipado usando fluxogramas para mapear fluxos lógicos (ex.: autenticação, criação de pedidos) e Diagramas de Classes UML para modelar entidades como Usuário, Restaurante e Pedido. Isso identifica gargalos precocemente e garante alinhamento com a arquitetura MVC. Ferramentas como Draw.io são usadas por sua integração com Google Drive e acessibilidade.
Exemplo de Diagrama UML (simplificado):

- Classe Usuario: Atributos (id, nome, email); Relações (1:N com Enderecos, Carrinho).
- Classe Pedido: Atributos (id, status, total); Relações (N:1 com Usuario, Restaurante).

# Arquitetura

A arquitetura adota o padrão MVC (Model-View-Controller) para segregação de responsabilidades e escalabilidade, permitindo uma transição futura para microservices (ex.: separando autenticação e pedidos). Isso é consistente com a visão geral na documentação de Arquitetura:

- Model: Gerencia dados e interage com MySQL (ex.: consultas otimizadas para entidades como usuarios, restaurantes).
- View: Respostas JSON para API, sem templates HTML (frontend separado).
- Controller: Processa requisições, valida entradas e coordena Model/View.

Camadas adicionais:

- Autenticação: JWT com expiração (1 hora) e refresh tokens.
- Segurança: Prepared Statements para SQL, middleware para rate limiting.
- Escalabilidade: Suporte a load balancing com PHP-FPM.

# Fluxo de Dados

Alinhado com a documentação de Arquitetura, o fluxo segue o padrão client-server:

1. Uma requisição é feita pelo frontend (ex.: POST /api/login com email/senha).
2. O backend analisa a URL via sistema de rotas (PHP puro ou middleware em framework).
3. O Controller valida entradas, consulta o Model (banco de dados ou cache) e processa o serviço (ex.: geolocalização para listar restaurantes próximos).
4. O backend retorna JSON via View, com status de sucesso ou erro (ex.: HTTP 200 com dados ou 401 para autenticação falha).

Exemplo de Fluxo para Listar Restaurantes:

- Requisição: GET /api/restaurantes?lat=-23.55&lng=-46.63 (com Authorization: Bearer <jwt>).</jwt>
- Processamento: Controller consulta Model de Restaurantes no MySQL, filtra por distância usando geolocalização.
- Resposta: Array JSON de restaurantes com id, nome, descricao e distancia_km.

# APIs

Aqui abaixo estão as APIs que o backend deve disponibilizar ao frontend

- Login de Usuário
- - Verificação no banco de dados se os dados enviados ao Back correspondem aos dados armazenados do usuário.
- Lista de restaurantes com entrega disponível perto da sua localidade
- Lista de menus do restaurante selecionado
- Lista de pratos do menu do restaurante selecionado
- CRUD (Create, Read, Update, Delete) para com o carrinho de compras do usuário
- - Listagem, adição e remoção de itens do carrinho de compras do usuário
- Verificação e iniciação de sessão de usuário
- - Verificação ou Iniciação de uma sessão PHP do usuário
- Lista de formas de pagamento aceitos pelo Restaurante
- Execução do pagamento
- Listar promoções do Restaurante
- Cadastrar pedidos do Restaurante
- Armazenamento de transações de pagamento
- Armazenamento de avaliações de usuários
- Lista de avaliações de usuários
- Lista de cupons disponíveis para uso

**Última atualização**: 15/09/2025  
**Responsável**: Hugo Otávio