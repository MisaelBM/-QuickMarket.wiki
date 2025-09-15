# 1. Design
O design do QuickMarket é centrado no usuário, com foco em simplicidade, acessibilidade e estética moderna. Inspirado em apps de delivery como iFood, ele combina funcionalidade com apelo visual.

### 1.1 Paleta de Cores
A paleta reflete dinamismo e confiança, com cores vibrantes e semânticas.

#### 1.1.1 Cores Primárias
- **Verde (#BFE446)**: Usado em botões de ação (ex.: “Adicionar ao Carrinho”) e destaques.
- **Azul (#2196F3)**: Navegação, links e ícones interativos.
- **Branco (#FFFFFF)**: Fundo principal para contraste limpo.

#### 1.1.2 Cores Secundárias
- **Verde Escuro (#B8D943)**: Fundos de cards e seções secundárias.
- **Amarelo (#FAF222)**: Avisos e promoções.
- **Preto (#141414)**: Textos principais para legibilidade.

#### 1.1.3 Cores Semânticas
- **Vermelho (#E1312C)**: Mensagens de erro (ex.: “Pagamento recusado”).
- **Laranja (#F2A031)**: Avisos (ex.: “Restaurante fechado”).
- **Verde (#BFE446)**: Sucesso (ex.: “Pedido confirmado”).
- **Azul (#2196F3)**: Informações (ex.: “Entrega em 30 min”).
- **Cinza (#D8D4CD)**: Textos secundários e bordas.

### 1.2 Tipografia
- **Fontes**:
  - **Helvetica**: Títulos e cabeçalhos, por sua clareza e peso visual.
  - **Lato**: Corpo do texto, por sua legibilidade e estética moderna.
- **Hierarquia**:
  - **H1**: 31px Bold (line-height: 1.6) → Ex.: Título da Home.
  - **H2**: 25px Semi-Bold (1.6) → Ex.: Nome do restaurante.
  - **H3**: 22px Semi-Bold (1.6) → Ex.: Categorias de pratos.
  - **H4**: 20px Medium (1.6) → Ex.: Subtítulos em modais.
  - **Body**: 16px Regular (1.6) → Ex.: Descrição de pratos.
  - **Body Small**: 14px Regular (1.7) → Ex.: Notas secundárias.
  - **Legenda**: 11px Regular (1.7) → Ex.: Informações de rodapé.
  - **Overline**: 9px Medium (1.7) → Ex.: Labels de formulário.

**Exemplo de Uso**:
```css
h1 {
  font-family: Helvetica, sans-serif;
  font-size: 31px;
  font-weight: bold;
  line-height: 1.6;
  color: #141414;
}
```

### 1.3 Páginas e Fluxos
Cada página foi projetada para um propósito específico, com fluxos detalhados para garantir usabilidade.

- **Home**:
  - **Função**: Exibir restaurantes recomendados, busca por localização/categoria, banners de promoções.
  - **Fluxo**: Usuário entra → Busca por CEP → Lista de restaurantes próximos → Clique em restaurante → Menu.
- **Lista de Restaurantes**:
  - **Função**: Filtros por categoria, avaliações, distância; ordenação por relevância.
  - **Fluxo**: Usuário filtra por “Pizzas” → Ordena por “Mais próximos” → Seleciona restaurante.
- **Menu do Restaurante**:
  - **Função**: Exibir cardápio categorizado, horários e avaliações.
  - **Fluxo**: Usuário seleciona prato → Modal com detalhes → Adiciona ao carrinho.
- **Detalhes do Prato**:
  - **Função**: Mostrar descrição, ingredientes, opções de personalização (ex.: “Sem cebola”).
  - **Fluxo**: Usuário adiciona ao carrinho → Confirma quantidade.
- **Carrinho de Compras**:
  - **Função**: Resumo do pedido, edição de itens, aplicação de cupons.
  - **Fluxo**: Usuário revisa → Ajusta quantidade → Aplica cupom → Prossegue para checkout.
- **Edição de Endereço**:
  - **Função**: Permitir atualização de endereço de entrega.
  - **Fluxo**: Usuário edita CEP → Sistema valida via Google Maps API → Confirma endereço.
- **Checkout**:
  - **Função**: Finalizar pedido com opções de pagamento.
  - **Fluxo**: Usuário seleciona PIX → Gera QR code → Confirma pagamento.
- **Gerenciamento de Cartão de Crédito**:
  - **Função**: Adicionar/remover cartões com validação segura.
  - **Fluxo**: Usuário insere dados do cartão → API PagSeguro valida → Salva tokenizado.
- **Perfil do Usuário**:
  - **Função**: Exibir histórico, endereços salvos, configurações.
  - **Fluxo**: Usuário acessa histórico → Reordena pedido anterior.
- **Admin Dashboard**:
  - **Função**: Gerenciar restaurantes, usuários e relatórios (acesso restrito).
  - **Fluxo**: Admin aprova novo restaurante → Visualiza relatório de vendas.

### 1.4 Acessibilidade
- **Contraste**: Atende WCAG 2.1 (mínimo 4.5:1 para textos).
- **Responsividade**: Layouts adaptáveis para telas de 320px a 1920px.

***

**Última atualização**: 15/09/2025  
**Responsável**: Hugo Otávio