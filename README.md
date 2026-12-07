# Doze Store — primeira versão

Site estático responsivo para catálogo de camisas de futebol, com filtros, busca, visualização de produto, sacola e encaminhamento do pedido para o WhatsApp `+55 17 99609-6607`.

## Arquivos
- `index.html`: vitrine da loja.
- `styles.css`: identidade visual preta e laranja.
- `app.js`: catálogo, filtros, sacola e checkout via WhatsApp.
- `admin.html`: painel demonstrativo para cadastro/edição/exclusão de produtos.
- `assets/`: logotipo e fotos recebidas.

## Como testar
Abra `index.html` no navegador. Para administrar o catálogo, abra `admin.html`.

## Atenção sobre o painel
Esta primeira versão salva alterações no `localStorage` do navegador atual. Isso serve para prototipagem e testes, mas **não é um painel multiusuário nem seguro para publicar**. Antes de colocar a administração em produção, conectar Supabase (banco + armazenamento de imagens) e autenticação de administrador. Os preços e tamanhos iniciais foram deixados sem confirmação; o cliente é orientado a consultar disponibilidade pelo WhatsApp.

## Publicação
Pode ser hospedado como site estático na Vercel. Para publicar, envie os arquivos do diretório para um repositório GitHub e importe o repositório na Vercel. Não há credenciais de GitHub/Vercel/Supabase conectadas nesta conversa, então nenhuma publicação foi feita.
