# Vitrine da Bioeconomia

Página de cadastro da Vitrine da Bioeconomia (Verobio e AssoBio), em Belém.

Os cadastros vão para uma planilha do Google por um Apps Script, que confere
cada campo, limita o volume de envios e ignora cadastros repetidos.

## Anti-robô (Cloudflare Turnstile)

A página não leva mais nenhuma senha. Ao enviar, ela manda o código do desafio do
Cloudflare Turnstile e o Apps Script confere esse código com a Cloudflare antes de gravar.

- `CONFIG.siteKey` (no `index.html`): chave **pública** do widget. Pode ficar no código.
- `TURNSTILE_SECRET` (Propriedades do script, no Apps Script): chave **secreta**. Nunca vai para o repositório.
- Enquanto `siteKey` estiver vazia, o envio fica bloqueado de propósito.
