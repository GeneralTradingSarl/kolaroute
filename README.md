<p align="center">
  <a href="https://kolaroute.netlify.app"><img src="images/banniere.webp" alt="Kolaroute marketplace on desktop and phone" width="100%"></a>
</p>

<p align="center">
  <a href="https://kolaroute.netlify.app/connexion#demo"><img src="https://img.shields.io/badge/live_demo-open-ea580c" alt="Open the live demo"></a>
  <a href="https://kolaroute.netlify.app/ecommerce-developer"><img src="https://img.shields.io/badge/Stripe-custom_integration-635bff?logo=stripe&logoColor=white" alt="Custom Stripe integration"></a>
  <img src="https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs" alt="Next.js 16">
  <img src="https://img.shields.io/badge/automated_checks-914-16a34a" alt="914 automated checks">
</p>

# Kolaroute: an e-commerce marketplace with custom payment integration

On one product page, a buyer compares the shop next door (in stock, delivered today) with the factory abroad (cheaper, weeks away), sees the full landed cost before paying, and is protected by escrow. Sellers, couriers and administrators each have their own workspace, on desktop and on phone.

**[Open the live demo](https://kolaroute.netlify.app/connexion#demo)** and enter as buyer, seller, courier or admin in one click, no password. Shops and products are fictional, and the data is reset every night.

**[Hire me for a similar project](https://kolaroute.netlify.app/ecommerce-developer)** · [Case study](https://kolaroute.netlify.app/case-study) · [En français](#en-français)

<table>
  <tr>
    <td width="72%"><img src="images/parcours.gif" alt="Buying journey on desktop: product, basket, checkout"></td>
    <td width="28%"><img src="images/parcours-mobile.gif" alt="The same buying journey on a phone"></td>
  </tr>
</table>

## Payments customised for your business

The payment provider sits behind one interface, so it can be changed without rebuilding the shop. The demo is set up for West Africa, with mobile money through FedaPay. For your version, I connect the provider that fits your market:

| Where you sell | What I integrate |
|---|---|
| **United States and Canada** | Stripe Checkout with cards, Apple Pay, Google Pay and bank debits, subscriptions, sales tax settings |
| **Europe and the United Kingdom** | Stripe with 3D Secure, SEPA debits, local payment methods, VAT on invoices |
| **Asia and the Middle East** | Several currencies, cards and wallets such as Alipay and WeChat Pay where Stripe supports them |
| **Africa** | Mobile money (MTN, Moov, Celtiis) and cards |

Marketplaces can use Stripe Connect for commissions and seller payouts. I also wrote [The Money Path](https://github.com/GeneralTradingSarl/the-money-path), a free 126-page handbook on building and auditing a Stripe integration.

## On a phone

<p align="center"><img src="images/mobile-achat.webp" alt="Buying journey on a phone: home, product, basket, messages, order" width="100%"></p>
<p align="center"><img src="images/mobile-metiers.webp" alt="Seller, courier, affiliate and admin screens on a phone" width="100%"></p>

## Buying

Real screenshots of the running site. Click one to enlarge it.

<table>
  <tr>
    <td width="50%" valign="top"><a href="images/01-accueil.webp"><img src="images/01-accueil.webp" alt="Kolaroute, home, on desktop and phone"></a><br><sub><b>Home.</b> The import catalogue and the shops next door in one place.</sub></td>
    <td width="50%" valign="top"><a href="images/02-fiche-produit.webp"><img src="images/02-fiche-produit.webp" alt="Kolaroute, one page, two offers, on desktop and phone"></a><br><sub><b>One page, two offers.</b> Local shop or factory, and what waiting saves you.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/03-comparatif.webp"><img src="images/03-comparatif.webp" alt="Kolaroute, comparison, on desktop and phone"></a><br><sub><b>Comparison.</b> Up to four products, with the best value marked on each row.</sub></td>
    <td width="50%" valign="top"><a href="images/13-cout-rendu.webp"><img src="images/13-cout-rendu.webp" alt="Kolaroute, landed cost, on desktop and phone"></a><br><sub><b>Landed cost.</b> Freight, customs and VAT for each quantity, before ordering.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/04-panier.webp"><img src="images/04-panier.webp" alt="Kolaroute, basket, on desktop and phone"></a><br><sub><b>Basket.</b> Local shops and a factory together, transport priced before payment.</sub></td>
    <td width="50%" valign="top"><a href="images/05-paiement.webp"><img src="images/05-paiement.webp" alt="Kolaroute, checkout, on desktop and phone"></a><br><sub><b>Checkout.</b> Several suppliers, one payment. With no payment key set, the page says so.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/06-sequestre.webp"><img src="images/06-sequestre.webp" alt="Kolaroute, escrow, on desktop and phone"></a><br><sub><b>Escrow.</b> The money stays held until the buyer has checked the goods (dark theme).</sub></td>
    <td width="50%" valign="top"><a href="images/11-messagerie.webp"><img src="images/11-messagerie.webp" alt="Kolaroute, messages, on desktop and phone"></a><br><sub><b>Messages.</b> Buyer and factory in one thread, with the factory's local time in view.</sub></td>
  </tr>
</table>

## Finding products and suppliers

<table>
  <tr>
    <td width="50%" valign="top"><a href="images/09-rayon.webp"><img src="images/09-rayon.webp" alt="Kolaroute, category, on desktop and phone"></a><br><sub><b>Category.</b> Filters by price, minimum quantity, sample and verified supplier.</sub></td>
    <td width="50%" valign="top"><a href="images/10-boutique.webp"><img src="images/10-boutique.webp" alt="Kolaroute, supplier shop, on desktop and phone"></a><br><sub><b>Supplier shop.</b> Verification, years in business, response time and catalogue.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/16-demandes.webp"><img src="images/16-demandes.webp" alt="Kolaroute, buyer requests, on desktop and phone"></a><br><sub><b>Buyer requests.</b> Describe a need, suppliers answer with quotes.</sub></td>
    <td width="50%" valign="top"><a href="images/17-annuaire.webp"><img src="images/17-annuaire.webp" alt="Kolaroute, supplier directory, on desktop and phone"></a><br><sub><b>Supplier directory.</b> Search by name, or show verified suppliers only.</sub></td>
  </tr>
</table>

## Selling, delivering and managing

<table>
  <tr>
    <td width="50%" valign="top"><a href="images/07-vendeur.webp"><img src="images/07-vendeur.webp" alt="Kolaroute, seller dashboard, on desktop and phone"></a><br><sub><b>Seller dashboard.</b> Products, orders, quote requests and held payments.</sub></td>
    <td width="50%" valign="top"><a href="images/18-vendeur-produits.webp"><img src="images/18-vendeur-produits.webp" alt="Kolaroute, seller products, on desktop and phone"></a><br><sub><b>Seller products.</b> Prices, views and publication in one list.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/19-vendeur-sequestres.webp"><img src="images/19-vendeur-sequestres.webp" alt="Kolaroute, seller payouts, on desktop and phone"></a><br><sub><b>Seller payouts.</b> What is held, what is due and when (dark theme).</sub></td>
    <td width="50%" valign="top"><a href="images/12-livreur.webp"><img src="images/12-livreur.webp" alt="Kolaroute, courier workspace, on desktop and phone"></a><br><sub><b>Courier workspace.</b> Pickups, delivery address and the customer's code.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/14-guide-numerique.webp"><img src="images/14-guide-numerique.webp" alt="Kolaroute, digital products, on desktop and phone"></a><br><sub><b>Digital products.</b> Guides and courses with immediate access after payment.</sub></td>
    <td width="50%" valign="top"><a href="images/15-affiliation.webp"><img src="images/15-affiliation.webp" alt="Kolaroute, affiliate programme, on desktop and phone"></a><br><sub><b>Affiliate programme.</b> What a referral earns, explained before signing up.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/08-admin.webp"><img src="images/08-admin.webp" alt="Kolaroute, back office, on desktop and phone"></a><br><sub><b>Back office.</b> Volumes, latest orders and audit log (dark theme, in French).</sub></td>
    <td width="50%" valign="top"><a href="images/20-admin-litiges.webp"><img src="images/20-admin-litiges.webp" alt="Kolaroute, disputes, on desktop and phone"></a><br><sub><b>Disputes.</b> An administrator decides for the buyer or the seller (dark theme, in French).</sub></td>
  </tr>
</table>

## How it is built

```mermaid
flowchart LR
  B[Browser and phone] --> N[Next.js 16 and React 19]
  N --> D[(Database<br/>Prisma 7, Turso)]
  N --> E[Payment interface]
  E --> F[FedaPay<br/>mobile money, in the demo]
  E -.->|added for your version| S[Stripe or your provider]
  F -->|signed webhook| P[Settlement and escrow]
  S -.-> P
  P --> D
  N --> T[French and English<br/>translation cache]
```

- **914 automated checks** on prices, customs, escrow, access rights and digital products.
- **Security:** a content security policy with a nonce per request, two-factor authentication, rate limits, and an automated test that every server action checks who is calling.
- **Two languages**, light and dark themes, and layouts designed for phones first.

## Want this for your business?

The source code is private. You can ask for a walkthrough, license Kolaroute as the base of your own marketplace, or have me build something else: an online shop, a Stripe integration, or a review of an existing site.

**Ismaël Ladjohounlou** · [general.trading.bot.2025@gmail.com](mailto:general.trading.bot.2025@gmail.com) · [Telegram @botaccount77](https://t.me/botaccount77) · [LinkedIn](https://www.linkedin.com/in/ismaelladjohounlou)

I work remotely, in English and French, with clients in the United States, Europe, Asia and Africa.

---

## En français

**Kolaroute est une place de marché e-commerce avec une intégration de paiement sur mesure.** Sur une même fiche, l'acheteur compare la boutique d'à côté et l'usine à l'étranger, voit le coût complet avant de payer, et son argent reste retenu jusqu'à ce qu'il ait vérifié la marchandise.

La démo encaisse en mobile money par FedaPay. Pour votre version, je branche Stripe, Stripe Connect ou votre prestataire actuel, selon le pays où vous vendez.

- **[Démo en ligne](https://kolaroute.netlify.app/connexion#demo)** : entrez comme acheteur, vendeur, livreur ou administrateur en un clic.
- **[Mes services](https://kolaroute.netlify.app/developpeur-ecommerce)** : intégration Stripe sur mesure, boutiques, places de marché.
- **[Étude de cas](https://kolaroute.netlify.app/etude-de-cas)**.

Le code source est privé. Écrivez-moi pour une présentation, une licence ou un projet : [e-mail](mailto:general.trading.bot.2025@gmail.com) ou [Telegram](https://t.me/botaccount77).

---

<sub>© 2026 Ismaël Ladjohounlou. All rights reserved. The screenshots and texts may not be reused without permission. Catalogue photos: Unsplash. Stripe, Apple Pay, Google Pay, Alipay, WeChat Pay and FedaPay are trademarks of their owners; Kolaroute is not affiliated with them.</sub>
