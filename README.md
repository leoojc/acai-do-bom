# Açaí do Bom — Cardápio Online

Cardápio digital de página única para a loja **Açaí do Bom** (Olinda e Recife), pensado para celular. O cliente navega pelo cardápio, monta o açaí do seu jeito, acumula os itens no carrinho e envia o pedido formatado pelo WhatsApp da loja.

🔗 **Ao vivo:** https://leoojc.github.io/acai-do-bom/

## Funcionalidades

- **Categorias navegáveis** — Copos (Monte o Seu), Barcas & Potes, Combos Especiais Prontos e Bebidas, com barra de categorias fixa no topo.
- **Montagem de açaí com acompanhamentos** — até 4 acompanhamentos grátis (frutas e complementos), 1 calda grátis e adicionais pagos opcionais, com preço recalculado em tempo real e controle de quantidade.
- **Itens prontos** — combos e bebidas entram direto no carrinho; itens idênticos somam a quantidade na mesma linha.
- **Carrinho** — barra flutuante com quantidade e total, lista de itens com detalhes da montagem e remoção de itens.
- **Pedido via WhatsApp** — checkout com nome, entrega ou retirada, endereço (quando delivery), forma de pagamento (PIX, cartão ou dinheiro, com campo de troco) e envio da mensagem formatada via `wa.me`.
- **Acessibilidade** — cards operáveis por teclado (Enter/Espaço), labels associados aos campos, foco visível e fechamento dos modais com Esc.

> Observação: a taxa de entrega não é calculada na página — ela é informada como “calculada no WhatsApp”, para ser confirmada com a loja na conversa.

## Tecnologias

- HTML5, CSS e JavaScript puro (sem backend e sem build)
- [Tailwind CSS](https://tailwindcss.com/) via Play CDN
- [Font Awesome](https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css) 6.4.0 (ícones)
- Fonte [Poppins](https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&display=swap) (Google Fonts)

## Como rodar

Não precisa instalar nada. Basta abrir o `index.html` no navegador, ou servir a pasta com um servidor estático simples:

```bash
# Python 3
python3 -m http.server 8000
# depois abra http://localhost:8000
```

Para editar produtos, preços e o número de WhatsApp, altere as constantes `WHATSAPP_LOJA`, `CARDAPIO` e `OPCOES_PERSONALIZACAO` no início do script em `index.html`.

## Estrutura

```
.
├── index.html   # página única: layout, cardápio e lógica do pedido
├── favicon.svg  # ícone da aba do navegador
└── Gemini_Generated_Image_3zuaej3zuaej3zua.jpg  # arte da loja (capa/logo/miniaturas)
```

## Autor

Feito por **Órbita Sites** (Léo) — sites, tráfego pago e automação com IA.

- Site: https://orbitasites.netlify.app
- Instagram: [@orbitasitestech](https://instagram.com/orbitasitestech)
