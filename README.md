# Co(r)existir 2027 — Sol da Meia-noite | Tamandaré Tintas

Página especial de tendências de cores **Suvinil Co(r)existir 2027** para a **Tamandaré Tintas**.

Esta pasta (`site-publicar/`) contém **somente** os arquivos finais necessários para publicação — pronta para **GitHub Pages** e para **WordPress**.

---

## Estrutura desta pasta

```text
site-publicar/
├── index.html          # Página completa (usada pelo GitHub Pages e por subpasta no servidor)
├── assets/             # Imagens, ícones SVG e PDF oficial (usada pelo GitHub Pages e pelo WordPress)
│   ├── docs/           # Corexistir-2027.pdf
│   ├── img/            # Fotos e logos
│   └── svg/            # Amuletos e arte tipográfica
├── wordpress/          # Arquivos exclusivos para incorporar dentro do WordPress
│   ├── wordpress-embed.html
│   └── GUIA-WORDPRESS.md
└── .nojekyll           # Otimização para o GitHub Pages publicar sem processar Jekyll
```

> **Atenção:** A pasta `_referencias-nao-subir/` (fora desta pasta) guarda apenas os materiais brutos de origem e **não deve ser enviada** nem para o GitHub nem para o WordPress.

---

## 1. Como publicar no GitHub Pages (para apresentar aos chefes)

1. Crie um repositório no GitHub (ex.: `revela-2027-tamandare`) — pode ser **Público** para ativar o GitHub Pages gratuitamente.
2. Envie **todo o conteúdo de dentro de `site-publicar/`** para o repositório (pelo site do GitHub em *Add file → Upload files*, pelo GitHub Desktop ou via terminal):
   - `index.html`
   - pasta `assets/`
   - arquivo `.nojekyll`
   - *(opcional: `README.md` e pasta `wordpress/` — não atrapalham o site)*
3. No repositório no GitHub, vá em **Settings → Pages**.
4. Em **Build and deployment → Source**, selecione **Deploy from a branch**.
5. Em **Branch**, escolha `main` e pasta `/ (root)`, depois clique em **Save**.
6. Aguarde ~1 minuto: o GitHub exibirá o link pronto para apresentar, no formato:
   `https://SEU-USUARIO.github.io/revela-2027-tamandare/`

---

## 2. Como publicar no WordPress (`tamandaretintas.com.br`)

Veja o passo a passo completo em [`wordpress/GUIA-WORDPRESS.md`](wordpress/GUIA-WORDPRESS.md):

- **Opção 1 (mais simples — subpasta no servidor):** suba `index.html` + pasta `assets/` para `public_html/revela-2027/`.
- **Opção 2 (dentro de uma página do WordPress / Elementor):** suba a pasta `assets/` para `public_html/wp-content/uploads/revela-2027/assets/` e cole o código de `wordpress/wordpress-embed.html` em um bloco **HTML Personalizado**.
