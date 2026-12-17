# Sorvetini — site

Site da Sorvetini (cardápio + pedidos pelo WhatsApp), publicado no Firebase Hosting.

- Projeto Firebase: `sorvetini-sorvetes`
- Site: https://sorvetini-sorvetes.web.app
- Arquivo do site: `public/index.html` (HTML único)
- Regras do banco: `firestore.rules`

## Atualizar o site
Troque o arquivo `public/index.html` aqui no GitHub. A cada alteração na branch `main`, o GitHub Actions publica sozinho
(workflow em `.github/workflows/deploy.yml`, precisa do segredo `FIREBASE_SERVICE_ACCOUNT`).
