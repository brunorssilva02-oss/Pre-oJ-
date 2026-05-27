# PreçoJá
Pesquisa um produto. O app mostra preços em várias lojas. Exibe: Menor preço Histórico de preços Economia potencial Alertas de queda de preço
Estrutura

Frontend:

Flutter (Android e iPhone com um único código)

Backend:

Node.js + Express

Banco:

PostgreSQL ou Supabase

Hospedagem:

Plano gratuito do Supabase
Plano gratuito da Vercel/Render
id
nome
marca
categoria
imagem
ean
id
produto_id
loja
preco
url
data_coleta
id
usuario_id
produto_id
preco_desejadoFase 3 — Telas
Home
Barra de pesquisa
Produtos populares
Ofertas do dia
Resultado
Lista de lojas
Ordenação por menor preço
Produto
Imagem
Histórico
Alertas
Perfil
Favoritos
Alertas cadastrados
Arquitetura
Flutter App
     |
 REST API
     |
 Node.js
     |
 PostgreSQL
Funcionalidades futuras
Histórico de preços

Gráfico:

R$4000 |
R$3800 |
R$3600 |
R$3400 |

Permite saber se o preço está realmente baixo.

Alerta de preço

Usuário define:

"Avise quando chegar em R$ 3.200"

Sistema envia push notification.

Cashback

Parcerias de afiliados.

Exemplo:

Amazon
Mercado Livre
Magazine Luiza

Cada clique pode gerar comissão.

Monetização
Afiliados

Receita por venda.

Anúncios

Google AdMob.

Plano Premium

R$ 9,90/mês:

Alertas ilimitados
Histórico completo
Comparações avançadas
Estrutura de APIs
GET /produtos
GET /produto/:id
GET /produto/:id/precos
POST /alerta
GET /ofertas
Fluxo do usuário
Pesquisa produto
        ↓
Consulta API
        ↓
Busca preços
        ↓
Ordena menor preço
        ↓
Exibe economia
        ↓
Usuário compra
Como obter os preços

Você precisará de uma fonte de dados:

APIs de afiliados de marketplaces.
Feeds de parceiros.
Integração direta com lojas.
Web scraping apenas quando permitido pelos termos do site e pela legislação aplicável.
Versão mais simples para lançar rápido

Primeira versão:

Pesquisa de produto
Comparação de preços
Favoritos
Alertas
