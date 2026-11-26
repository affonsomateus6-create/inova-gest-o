# INOVA — Página de vendas

![Página de vendas do INOVA](imagens/capa.jpg)

Página de vendas do **INOVA**, app de gestão para pequenos negócios: clientes, vendas, fiado, produtos, financeiro e cobranças em um só lugar, direto no celular.

A página é um único arquivo, o `index.html`, sem build e sem dependências. Dá para abrir direto no navegador ou publicar em qualquer hospedagem de site estático.

## Sobre o INOVA

O INOVA ajuda quem toca o próprio negócio a sair do caderno e da planilha. Em vez de anotar fiado à mão, o dono registra cada venda no celular, acompanha quem deve e quanto, e vê o resultado do mês em um painel simples.

Principais telas do app:

- **Início:** faturamento do mês com comparação com o mês anterior, número de vendas, ticket médio, média por dia, melhor dia e produto mais vendido. Tem o botão **Nova Venda**.
- **Clientes:** ranking dos clientes que mais compram (hoje, 7 dias, 30 dias ou período personalizado), busca por nome ou telefone, cadastro de cliente e situação de cada um (por exemplo, "Devendo").
- **Produtos:** produtos mais vendidos, busca por nome ou código, controle de estoque, preço de venda e impressão de etiquetas.
- **Escanear produto:** leitura do produto pelo celular, para a venda sair mais rápido.
- **Cobranças:** chave Pix para cobrança, mensagem de cobrança para WhatsApp com variáveis (nome do cliente, valor devido, chave Pix, nome da loja e data) e QR Code Pix nas vendas.
- **Financeiro e contas:** recebido, vendido, lucro e quanto ainda falta receber, além de contas a pagar e a receber.
- **Equipe:** funcionários, salários, bônus e descontos do mês.
- **Simulador de crescimento:** teste de ideias antes de decidir, como vender mais, mudar um preço ou contratar alguém, com base nos dados do próprio negócio.
- **Outras áreas do menu:** Fornecedores, Cofre, Investimentos, Robô e Ajustes.

## Telas do app

| Início | Clientes | Produtos | Cobranças | Simulador |
| :---: | :---: | :---: | :---: | :---: |
| <img src="imagens/01-inicio.jpg" width="170"> | <img src="imagens/02-clientes.jpg" width="170"> | <img src="imagens/03-produtos.jpg" width="170"> | <img src="imagens/04-cobrancas.jpg" width="170"> | <img src="imagens/05-simulador.jpg" width="170"> |

## Pagamento pelo celular

O INOVA trabalha junto com a **InfinitePay**: o cliente paga pelo celular e a venda já desconta do estoque, sem lançar nada à mão.

## Escanear produto pelo celular

O INOVA tem a função de escanear produto: o dono aponta a câmera do celular e o item entra na venda, sem digitar e sem procurar na lista.

## O que tem na página

- **Topo:** destaque de acessos, selo de **teste grátis por 7 dias**, título principal e os dois planos já com preço, desconto e tudo o que está incluso.
- **Celulares com telas reais do app:** abrem em leque conforme a rolagem da página.
- **Pagamentos:** explica a integração com a InfinitePay, com um fluxo animado em 3 passos.
- **Escanear produto:** bloco com a leitura do produto pelo celular.
- **Por dentro do INOVA:** cards com telas do app.
- **Como funciona:** passo a passo em 3 etapas.
- **Chamada final** com os dois planos.
- **Plataformas:** bloco no final com App Store, Google Play, Web e Windows. Para mudar, procure por `plataformas` no `index.html`.
- **Botão de WhatsApp** fixo no canto da tela para tirar dúvidas.
- **Barra de preço fixa** no celular, com o botão de assinar.

## Planos

| Plano | Preço | Observação |
| --- | --- | --- |
| Essencial | R$ 47,00/mês | Controle de vendas, produtos, clientes, estoque, relatórios, meios de pagamento, histórico e registro de vendas |
| Inicial | R$ 89,00/mês | Tudo do Essencial, mais integração do INOVA com o computador, integração com a InfinitePay, leitor de código de barras e investimentos |
| Avançado | R$ 137,00/mês | Tudo do Inicial, mais cadastro de funcionários, senha para pessoa com acesso restrito, fornecedores, simulador e orçamentos |

Em cada plano, os itens que ele tem a mais em relação ao anterior aparecem em **roxo**, para dar para ver a diferença.

A página tem seletor **Mensal / Semestral (-9%) / Anual (-16%)**. No semestral e no anual, o cartão mostra o **valor total** (por exemplo, R$ 256,62 por 6 meses no Essencial) e o equivalente por mês. Tudo é calculado na própria página a partir do preço mensal.

## Como atualizar

Tudo fica no `index.html`. Abra o arquivo em um editor de texto e procure por:

| O que mudar | O que procurar |
| --- | --- |
| Preços dos planos | `data-base="47"`, `data-base="89"` e `data-base="137"` (valor mensal) |
| Descontos semestral e anual | `DESCONTO` no começo do `<script>` |
| Link dos botões Assinar, Entrar e Testar grátis | `APPLINK` e `APP_URL` no começo do `<script>` (hoje: https://inova-blue.vercel.app/). Os links antigos da Cakto ficam guardados em comentário no mesmo trecho |
| Link do WhatsApp | `w.app/5pufxi` |
| Número de acessos | `+1.000` |
| Link do app (botões Entrar e Testar grátis) | `APP_URL` no começo do `<script>` |

Cada link de pagamento aparece em mais de um botão. Use "Substituir tudo" do editor para trocar todos de uma vez.

## Publicar na Vercel

1. Envie o `index.html` e a pasta `imagens` para a raiz deste repositório. A página funciona só com o `index.html`; a pasta `imagens` serve para este README.
2. Na Vercel, importe o repositório (ou use o projeto já conectado).
3. Não precisa configurar framework, comando de build nem pasta de saída.
4. A cada novo envio na branch `main`, a Vercel publica a versão nova sozinha.

Para o site abrir para qualquer pessoa, desligue o **Vercel Authentication** em Settings → Deployment Protection do projeto.

## Observação

Os outros arquivos deste repositório (zips e `novix.jsx`) não fazem parte da página de vendas e não são usados por ela.
