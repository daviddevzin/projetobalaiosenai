# Balaio — Marketplace local

Protótipo acadêmico de um marketplace voltado à divulgação de lojas e à compra de produtos do comércio local de **Lagarto, Sergipe**. A proposta é aproximar consumidores e pequenos lojistas em uma experiência digital simples.

> **Status:** protótipo demonstrativo de front-end. Não é um marketplace em produção e não realiza vendas, pagamentos ou entregas reais.

![Logo do Balaio](logo-balaio.png)

## Sobre o projeto

O Balaio foi desenvolvido como parte de um projeto acadêmico do SENAI. A ideia é demonstrar como um marketplace local poderia funcionar, oferecendo uma visão para quem compra e outra para quem administra uma loja.

## Funcionalidades demonstradas

### Experiência do cliente
- Navegação por lojas e categorias.
- Visualização de produtos e detalhes.
- Seleção de quantidade e, quando aplicável, tamanho.
- Sacola e fluxo demonstrativo de finalização de pedido.
- Escolha entre entrega e retirada.
- Consulta de pedidos e acompanhamento de status.
- Conversas demonstrativas relacionadas aos pedidos.

### Experiência do lojista
- Painel inicial da loja.
- Visualização e alteração demonstrativa do estoque.
- Lista de pedidos recebidos.
- Atualização das etapas dos pedidos.
- Perfil e informações da loja.

### Outros recursos
- Alternância entre os modos de cliente e lojista.
- Interface pensada para telas de dispositivos móveis.
- Dados de exemplo para lojas, produtos e pedidos.

## Tecnologias utilizadas

- **HTML5** — estrutura das telas.
- **CSS3** — estilos, layout e adaptação visual.
- **JavaScript (Vanilla)** — navegação, renderização das telas e simulação das interações.
- **SVG** — ícones utilizados na interface.

O protótipo está concentrado em um arquivo HTML, com estilos e scripts internos. As imagens e o logotipo ficam na raiz do repositório.

## Como executar

Não é necessário instalar dependências para visualizar o protótipo.

1. Clone o repositório:
   ```bash
   git clone https://github.com/daviddevzin/projetobalaiosenai.git
   ```
2. Entre na pasta do projeto.
3. Abra o arquivo `index.html` em um navegador atualizado.
4. Na tela inicial, escolha a demonstração de cliente ou de lojista.

Também é possível baixar o projeto pelo GitHub e abrir o `index.html` diretamente.

## Limitações conhecidas

Este projeto tem finalidade acadêmica e demonstrativa. No estado atual:

- Os dados são mantidos em memória durante a navegação; ao recarregar a página, as alterações da demonstração são perdidas.
- Cadastro, login e análise de cadastro não estão conectados a um serviço real.
- O chat utiliza respostas simuladas por JavaScript, sem atendimento humano ou servidor.
- Não existe integração com banco de dados, gateway de pagamento, mapas ou serviço de entrega.
- Valores, lojas, produtos, endereços e pedidos são dados fictícios de demonstração.

**Privacidade:** não informe CPF, senhas, dados bancários ou qualquer informação pessoal real durante os testes. Use somente dados fictícios.

## Próximas melhorias possíveis

- Separar HTML, CSS e JavaScript em arquivos próprios.
- Organizar imagens e demais recursos em pastas.
- Corrigir e revisar regras de CSS e padronizar as fontes.
- Persistir dados em uma API e em um banco de dados.
- Implementar autenticação e autorização com segurança.
- Integrar pagamentos e entregas somente em um ambiente próprio para testes.
- Criar testes para os principais fluxos de compra e gestão de pedidos.

## Contexto

Projeto desenvolvido em equipe como exercício acadêmico e protótipo de uma ideia de marketplace local. O código e as funcionalidades apresentados representam uma demonstração inicial, não uma solução comercial pronta.

---

Desenvolvido por **David Danilo e equipe**.
