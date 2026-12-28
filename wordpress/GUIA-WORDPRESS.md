# Como publicar o Co(r)existir 2027 no WordPress (Tamandaré Tintas)

A pasta `site-publicar/` contém tudo pronto e organizado para uso em **`www.tamandaretintas.com.br`**, sem conflitos com o tema atual do WordPress.

## Arquivos entregues

- `index.html` — Página completa e autônoma (ideal para GitHub Pages, abrir no computador ou publicar em uma subpasta dedicada no servidor).
- `wordpress/wordpress-embed.html` — Versão pronta para colar dentro do WordPress (Bloco **HTML Personalizado** ou Widget **HTML** do Elementor).
- `assets/` — Todas as imagens oficiais Suvinil, logos (Tamandaré Tintas e Suvinil), ícones vetoriais dos 5 amuletos e o PDF completo `Corexistir-2027.pdf`.

---

## Opção 1 — Recomendada: Subpasta dedicada no servidor

Essa opção garante **zero interferência** do cabeçalho/CSS do tema WordPress e entrega o endereço limpo:
`https://www.tamandaretintas.com.br/revela-2027/`

1. Acesse o Gerenciador de Arquivos do seu cPanel/hospedagem ou conecte via FTP.
2. Dentro de `public_html/`, crie a pasta `revela-2027`.
3. Envie para dentro de `public_html/revela-2027/`:
   - `index.html`
   - toda a pasta `assets/` (mantendo as subpastas `img`, `svg` e `docs`).
4. Pronto! Basta acessar `https://www.tamandaretintas.com.br/revela-2027/` e linkar essa URL no menu ou nos banners da home.

---

## Opção 2 — Incorporar em uma Página do WordPress (Elementor ou Gutenberg)

Se preferir exibir a página dentro do layout nativo do WordPress (por exemplo, mantendo o menu/rodapé do site):

1. Envie a pasta `assets/` para:
   `public_html/wp-content/uploads/revela-2027/assets/`
2. No painel do WordPress, crie uma nova **Página** (ex.: *Cor do Ano 2027*), escolha o modelo **Largura Total / Canvas** (ou *Elementor Canvas* se quiser tela cheia).
3. Adicione um bloco **HTML Personalizado** (ou widget **HTML** no Elementor).
4. Abra o arquivo `wordpress/wordpress-embed.html`, copie todo o conteúdo e cole no bloco.
5. Caso tenha salvo a pasta `assets/` em outro endereço, altere apenas a linha:
   ```js
   window.RV27_ASSETS_BASE = window.RV27_ASSETS_BASE || '/wp-content/uploads/revela-2027/assets/';
   ```
6. Salve e publique.

> **Dica de compatibilidade:** Todo o CSS desta página está isolado dentro de `#revela-2027-root` e todo o JavaScript roda em escopo fechado (IIFE), evitando quebrar o menu, as fontes ou o WooCommerce do seu WordPress.

---

## Como atualizar nos próximos anos (2028, 2029...)

Mantenha esta mesma pasta como **modelo anual** (ex.: duplique como `revela-2028-tamandare/`). No código, basta atualizar os blocos `COLORS`, `PALETTES`, `TIMELINE` e substituir os arquivos dentro de `assets/`.
