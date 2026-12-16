# GB Clean — website de demonstração

Website estático (HTML, CSS e JavaScript num único `index.html`), sem build, sem backend e sem dependências externas.

## Estrutura

```
index.html                    Página completa (CSS e JS incorporados)
assets/logo-gbclean-original.png  Logótipo original (recortado da foto de perfil do Instagram)
assets/favicon.svg            Favicon com o símbolo da cadeira
robots.txt                    Bloqueia indexação (demonstração)
_headers                      Cloudflare Pages: X-Robots-Tag noindex
```

## Publicação

- **Cloudflare Pages**: ligar o repositório, sem comando de build, diretório de saída `/` (raiz).
- **GitHub Pages**: publicar a branch principal a partir da raiz.

## Antes de passar a oficial

1. **WhatsApp**: o número oficial não estava visível no perfil público do Instagram (sem sessão iniciada aparece apenas «wa.me/351…»).
   Depois de o confirmar com a GB Clean, preencher a constante `WHATSAPP` no início do `<script>` do `index.html`
   (formato internacional sem `+`, por exemplo `351XXXXXXXXX`). O botão passa automaticamente a abrir o WhatsApp com a mensagem escrita.
   Enquanto estiver vazio, o formulário copia a mensagem e abre a conversa no Instagram (`ig.me/m/_gbclean_`).
2. **Logótipo**: substituir `assets/logo-gbclean-original.png` pelo ficheiro original em alta resolução (ou SVG) fornecido pela empresa.
3. **Indexação**: remover `<meta name="robots">`/`googlebot`, o `robots.txt` e a linha `X-Robots-Tag` do `_headers`.
4. Rever textos de serviços, processo e FAQ com a GB Clean (não foram inventados preços, horários, números nem testemunhos).

## Notas técnicas

- Tipografia com fontes do sistema (Bodoni 72/Didot em iPhone e Mac; Bodoni MT/Palatino no Windows), portanto zero pedidos externos.
- O preloader é controlado só por CSS (máx. 2 s) e não depende do carregamento de recursos. Só aparece uma vez por sessão.
- `prefers-reduced-motion` desativa o preloader, o scroll horizontal e as animações contínuas.
- As ilustrações são SVG próprios. A animação de limpeza do hero está identificada como representação ilustrativa.
