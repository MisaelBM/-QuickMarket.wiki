# Introdução



# Requisitos do Backend

- Conectar-se com Banco de Dados
- Conectar-se com API de Geolocalização
- Conectar-se com API de Pagamento
- - Pagseguro ou Mercado Pago
- Fornecer APIs ao Front-end

# Tecnologias

Optamos pelo uso do PHP puro para desenvolver o código do backend

# Fluxo de Dados

1. Uma requisição é feita pelo frontend para o backend.
2. O backend analisa a URL da requisição por meio do sistema de rotas para executar o serciço dorrespondente.
3. Com a requisição aceita, o backend executa o serviço especificado, seja consulta no banco de dados ou outra.
4. O back retorna a solicitação, seja bem sucedido ou falha.

# Arquitetura

A arquitetura utilizada para o desenvolvimento e criação do backend foi a **MVC** (Model - View - Controller), devido à facilidade de escalar o código e segragação de serviços (microserviços).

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