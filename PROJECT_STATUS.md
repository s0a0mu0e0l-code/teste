# PROJECT STATUS

## Projeto
Plataforma para Pizzarias

## Objetivo
Desenvolver uma plataforma multi-pizzaria para que várias pizzarias independentes possam administrar seus cardápios, equipes e pedidos em ambientes separados.

## Arquitetura aprovada

### Modelo da plataforma
- Várias pizzarias independentes na mesma plataforma.
- Cada pizzaria terá cardápio, pedidos, funcionários, horários e configurações próprios.
- Os dados de cada pizzaria deverão ser isolados e protegidos no servidor.
- Uma página central para descoberta de pizzarias poderá ser adicionada futuramente.

### Tecnologias
- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- PostgreSQL
- Prisma
- Auth.js
- Polling inicialmente para atualização dos pedidos.

### Tipos de usuários
- Cliente: consultar cardápios, realizar pedidos e acompanhar pedidos.
- Funcionário: visualizar pedidos e atualizar status.
- Dono da pizzaria: administrar sua pizzaria, cardápio, horários e funcionários.
- Superadministrador: administração global, prevista para o futuro.

Um usuário poderá ter vínculos e funções diferentes em pizzarias diferentes. As permissões deverão ser verificadas no servidor.

### Entidades iniciais do banco de dados
- User
- Pizzeria
- Membership
- Category
- Product
- ProductOption
- Order
- OrderItem
- Address
- Payment

Os pedidos deverão preservar os nomes, opções e preços dos produtos no momento da compra.

### Funcionalidades do MVP

#### Área do cliente
- Página pública de cada pizzaria.
- Cardápio com categorias, produtos, tamanhos e adicionais.
- Carrinho e checkout.
- Pedidos como convidado ou com conta.
- Entrega ou retirada.
- Dinheiro, Pix combinado com a pizzaria ou pagamento na retirada.
- Acompanhamento do pedido.

#### Painel da pizzaria
- Login e permissões.
- Dashboard de pedidos.
- Visualização e atualização de status.
- Cadastro e edição de categorias e produtos.
- Configuração de horários.
- Gerenciamento de funcionários.

#### Fora do MVP inicial
- Pagamento online integrado.
- Marketplace centralizado.
- Aplicativo próprio.
- Programa de fidelidade.
- Relatórios avançados.
- Superadministrador completo.

### Status dos pedidos
- Recebido
- Confirmado
- Em preparação
- Pronto
- Saiu para entrega (quando aplicável)
- Entregue

Cancelamento será tratado separadamente, com motivo registrado.

## Ordem de implementação aprovada
1. Planejar estrutura de pastas, módulos e rotas.
2. Configurar PostgreSQL e Prisma.
3. Criar usuários, pizzarias e vínculos.
4. Implementar isolamento multi-pizzaria e permissões.
5. Implementar autenticação.
6. Desenvolver o cardápio público.
7. Desenvolver carrinho e checkout.
8. Implementar pedidos e painel.
9. Implementar acompanhamento dos pedidos.
10. Realizar testes e ajustes.

## Estado atual
- [x] Repositório GitHub criado.
- [x] Estrutura inicial do projeto criada.
- [x] Primeiro commit realizado.
- [x] Stack inicial identificada.
- [x] Arquitetura multi-pizzaria definida.
- [x] Escopo inicial do MVP planejado.
- [ ] Estrutura de pastas implementada.
- [ ] Banco de dados configurado.
- [ ] Autenticação implementada.
- [ ] Funcionalidades implementadas.
- [ ] Testes.
- [ ] Publicação.

## Regras de trabalho
- Manter o código organizado.
- Documentar alterações importantes.
- Não apagar funcionalidades sem autorização.
- Proteger os dados de cada pizzaria no servidor.
- Não considerar uma etapa concluída sem verificar seu funcionamento.
- Atualizar este arquivo após mudanças relevantes.
- Apresentar mudanças estruturais antes de executá-las.

## Próxima etapa
Analisar a estrutura existente e definir a organização de pastas, módulos e rotas. Apresentar o plano de mudanças antes de alterar arquivos.

## Última atualização
29/12/2026