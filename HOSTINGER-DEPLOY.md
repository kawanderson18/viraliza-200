# 🚀 Guia de Publicação na Hostinger (`public_html`)

Todos os arquivos da página low-ticket **VIRALIZA.IA** estão prontos para subir direto na **Hostinger (hPanel)** — seja no seu domínio principal (`seudominio.com.br`) ou em uma subpasta (`seudominio.com.br/pack-ia/`).

---

## 📁 O que vai para a pasta `public_html` da Hostinger

Após o build (`npm run build`), a pasta **`dist/`** contém todos os arquivos prontos:

```text
dist/
├── index.html                  # Página principal completa (HTML + CSS + JS embutidos, ultrarrápida)
├── config.js                   # Edite seu link Kiwify/Kirvano/Hotmart, WhatsApp, Pix e Pixels AQUI!
├── .htaccess                   # Força HTTPS, ativa compressão GZIP e cache rápido na Hostinger
├── favicon.svg                 # Ícone neon na aba do navegador
├── obrigado.html               # Página de Obrigado (configure como URL de retorno do checkout)
├── politica-privacidade.html   # Política de Privacidade (LGPD — exigida por Meta/TikTok Ads)
├── termos-de-uso.html          # Termos de Uso e Garantia de 7 dias
├── robots.txt                  # Configuração para buscadores
├── sitemap.xml                 # Mapa do site
└── images/
    ├── estilo-pixar-3d.jpg
    ├── estilo-ghibli.jpg
    ├── estilo-anime.jpg
    └── estilo-quadrinho.jpg
```

---

## ⚡ Passo a Passo na Hostinger (3 minutos)

1. Acesse o painel da **Hostinger (hPanel)** → **Sites** → clique em **Gerenciar** no seu domínio.
2. No menu lateral, clique em **Arquivos** → **Gerenciador de Arquivos**.
3. Abra a pasta **`public_html`** (se quiser publicar em uma subpasta, crie por exemplo `public_html/oferta`).
4. Apague o arquivo padrão `default.php` da Hostinger (se existir).
5. Faça upload de **todos os arquivos de dentro da pasta `dist/`** (ou envie o arquivo `.zip` gerado e clique em **Extrair** dentro de `public_html`).
   - ⚠️ Certifique-se de que o arquivo `.htaccess` também esteja dentro de `public_html`.
6. Ative o **SSL (HTTPS)** em **Segurança → SSL** no hPanel.

---

## 💳 Como Conectar seu Checkout (Kiwify, Kirvano, Hotmart, Cakto, Greenn)

Você **não precisa recompilar o projeto**! Basta abrir o arquivo **`config.js`** direto no Gerenciador de Arquivos da Hostinger e editar:

```js
window.VIRALIZA_CONFIG = {
  brandName: 'VIRALIZA.IA',
  externalCheckoutUrl: 'https://pay.cakto.com.br/68aodfw_1553602', // <-- Link Cakto já configurado!
  basePrice: 27.0,
  oldPrice: 97.0,
  orderBumpPrice: 12.9,
  whatsappNumber: '5511999999999',
  supportEmail: 'suporte@seudominio.com.br',
  metaPixelId: 'SEU_PIXEL_META_AQUI',
  tiktokPixelId: 'SEU_PIXEL_TIKTOK_AQUI',
};
```

- ✅ **UTMs preservadas automaticamente**: se um visitante chegar por anúncio (`?utm_source=facebook&utm_campaign=...`), os botões de compra repassam todas as UTMs automaticamente para o link do checkout!
- ✅ **Sem gateway externo ainda?** Deixe `externalCheckoutUrl: ''` vazio e o site usará o checkout interativo embutido com Pix Copia e Cola + Order Bump (+R$ 12,90).
- ✅ **Página de Obrigado**: na sua plataforma (Kiwify/Hotmart/Kirvano), configure a URL de página de obrigado como `https://seudominio.com.br/obrigado.html`.
