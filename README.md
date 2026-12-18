# Agentic Commerce Builders: Who's Building What

A curated, neutral map of the companies, products and open protocols behind **agentic commerce**:
AI agents that discover, compare and buy products on a shopper's behalf.

Each entry says what is being built, its status, and links to the builder's own announcement
or documentation wherever possible.

**Last updated:** 17 December 2026

**Status key:** 🟢 Live · 🟡 Limited rollout, beta or pilot · 🔵 Announced

## Contents

- [Emerging shopping apps](#emerging-shopping-apps)
- [Protocols and standards](#protocols-and-standards)
- [Payments](#payments)
- [Retailers and commerce platforms](#retailers-and-commerce-platforms)
- [How the layers fit together](#how-the-layers-fit-together)
- [Big Tech shopping agents](#big-tech-shopping-agents)
- [Signals to watch](#signals-to-watch)
- [Contributing](#contributing)
- [About](#about)

## Emerging shopping apps

Independent apps built around AI shopping help: styling, discovery, price checks and checkout.

| Builder | What they're building | Status |
|---|---|---|
| **NineE** | A shopping app where you create your own [AI shopping agent](https://www.ninee.ai) once, then ask in plain words to discover and compare products across fashion, beauty, electronics, home and more. You buy directly from each brand's own store, and it's free for shoppers. | 🟢 Web, iOS, Android |
| **Glance** | [Glance](https://glance.com/us/blogs/glanceai), an AI shopping app backed by InMobi that shows shoppable looks on you, built from a selfie, across phones, lock screens and TVs, with native PayPal checkout. | 🟢 US, iOS, Android |
| **Alta** | [Alta](https://altadaily.com/), an AI stylist and digital closet that builds daily outfits from the clothes you own, previews them on an avatar and suggests items to fill gaps. | 🟢 iOS, web |
| **Daydream** | [Daydream](https://daydream.ing), a fashion shopping app covering 10,000+ brands. Its Daydream Agent (Nov 2026) plans outfits, shows try-ons and buys with the shopper's approval, in the app or by text message. | 🟢 US, iOS |
| **Onton** (formerly Deft) | [Onton](https://onton.com), AI search and visualization for furniture and home decor, with plans to expand into apparel and electronics. | 🟢 Web |
| **Phia** | [Phia](https://phia.com), which compares new and secondhand fashion prices as you shop, flags overpriced items and suggests cheaper alternatives. | 🟢 iOS, Chrome, web |
| **Whering** | [Whering](https://whering.co.uk), a digital wardrobe and outfit planner with AI styling help and a marketplace for ethical, rental and pre-loved brands. | 🟢 |
| **Wizard** | [Wizard](https://wizard.com/press/2026-02-11-wizard-launches-ai-shopping-agent-purpose-built-for-ecommerce), an independent AI shopping agent co-founded by Marc Lore and Melissa Bridgeford, with product discovery, recommendations and native checkout. Public launch Feb 2026. | 🟢 |

## Protocols and standards

The open rules that let agents, merchants and payment providers work together.

| Protocol | What it covers | Who runs it |
|---|---|---|
| [**ACP**](https://agenticcommerce.dev) (Agentic Commerce Protocol) | Checkout and secure payment credentials between agents and businesses. Open source (Apache 2.0). | Co-developed by Stripe and OpenAI; Stripe's docs also name Meta as a co-creator |
| [**UCP**](https://ucp.dev) (Universal Commerce Protocol) | The full journey: discovery, cart, checkout, identity linking and orders. Open source (Apache 2.0). | Co-developed by Google and Shopify. Tech Council: Google, Shopify, Etsy, Target, Wayfair, Amazon, Meta, Microsoft, Salesforce, Stripe |
| [**AP2**](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/) (Agent Payments Protocol) | Signed "mandates" that record what a user authorized an agent to buy, including when the user isn't present. | Created by Google, donated to the FIDO Alliance (Apr 2026) |
| **Verifiable Intent** | A tamper-proof record of user-approved agent actions, compatible with AP2. | Mastercard and Google, donated to the FIDO Alliance |
| [**Trusted Agent Protocol**](https://developer.visa.com/capabilities/trusted-agent-protocol) | Cryptographic signals so merchants can recognize approved agents with commerce intent. | Visa |
| [**x402**](https://www.coinbase.com/developer-platform/discover/launches/x402) | Stablecoin payments built into HTTP's "402 Payment Required" status, for agents paying machines directly. | Created by Coinbase; x402 Foundation co-founded with Cloudflare |
| **MPP** (Machine Payments Protocol) | Lets businesses accept payments from agents, across cards, stablecoins and buy now, pay later. | Stripe |
| **Personal Agent Protocol** | A proposed standard for trustworthy commerce agents. | Meta and Sierra (announced Oct 2026) |
| [**MCP**](https://modelcontextprotocol.io) (Model Context Protocol) | Connects agents to tools and data. Walmart's Agent Gateway and Shopify's Shop MCP use it. | Agentic AI Foundation (Linux Foundation) |
| [**A2A**](https://aaif.io/about) (Agent2Agent) | Lets agents from different companies talk to each other. | Agentic AI Foundation (Linux Foundation) |

## Payments

The networks, processors and wallets that let agents pay safely.

| Builder | What they're building | Status |
|---|---|---|
| **Acquirers and processors** | Adyen, Antom, Checkout.com, Fiserv, Global Payments, J.P. Morgan Payments, PayPal and Stripe are among the 140+ first participants in [Visa Agentic Ready](https://investor.visa.com/news/news-details/2026/Visa-Expands-Agentic-Ready-to-Help-Scale-Trusted-AI-Commerce-Globally/default.aspx) for merchants and acceptance (Nov 2026). | 🟡 Testing |
| **American Express** | Agentic Commerce Experiences, with ChatGPT Wallet as its first integration. | 🟡 US |
| **Coinbase** | [x402](https://www.coinbase.com/developer-platform/discover/launches/x402) (May 2025), an open protocol for instant stablecoin payments over HTTP that agents can use to pay for APIs and content. Backed by the x402 Foundation, co-founded with Cloudflare. | 🟢 |
| **Mastercard** | [Agent Pay](https://www.mastercard.com/news/press/2025/april/mastercard-unveils-agent-pay-pioneering-agentic-payments-technology-to-power-commerce-in-the-age-of-ai/) and Agentic Tokens for registered agents (Apr 2025), with Verifiable Intent. [Agent Connect](https://www.mastercard.com/us/en/business/artificial-intelligence/mastercard-agent-connect.html) (Sept 2026) links merchants, agents and payment providers through a single integration, from catalog discovery to payment. | 🟢 Agent Pay · 🔵 Agent Connect |
| **PayPal** | [Agentic Commerce Services](https://paypal.ai/): **Agent Ready** for accepting agent payments and **Store Sync** for making catalogs discoverable to AI assistants. Powers checkout in Perplexity, Copilot and Glance, and supports both ACP and UCP through Braintree. | 🟢 US |
| **Stripe** | [Agentic Commerce Suite](https://stripe.com/use-cases/agentic-commerce): one integration to make products discoverable, handle checkout and accept agent payments. Also Shared Payment Tokens, Link and the Machine Payments Protocol (MPP). Co-developed ACP and sits on the UCP Tech Council. | 🟢 US |
| **Visa** | [Visa Intelligent Commerce](https://www.visa.com/en-us/solutions/intelligent-commerce), including Intelligent Commerce Connect (Apr 2026), a single on-ramp for agent builders and merchants, and the [Trusted Agent Protocol](https://developer.visa.com/capabilities/trusted-agent-protocol) (Oct 2025, built with Cloudflare), which helps merchants tell trusted agents from bots. | 🟢 |

## Retailers and commerce platforms

The stores and platforms opening their catalogs and checkouts to agents.

| Builder | What they're building | Status |
|---|---|---|
| **Commerce.com** (formerly BigCommerce) | Rebranded in 2025 around agentic commerce. Its Feedonomics unit structures and syndicates product data for AI search and agents, and the platform adopted Stripe's Agentic Commerce Suite. | 🟢 |
| **Etsy, Target, Wayfair** | Founding members, alongside Google and Shopify, of the [UCP Tech Council](https://github.com/Universal-Commerce-Protocol/ucp) that steers the protocol. | 🟢 |
| **Salesforce** | [Agentforce Commerce](https://www.salesforce.com/news/stories/agentforce-commerce-announcement/): Shopper Agents for brands' own storefronts, AI-native product search, and catalog syndication to AI channels such as ChatGPT and, through UCP, others. Sits on the UCP Tech Council. | 🟢 |
| **Shopify** | Co-developer of UCP. [Agentic Storefronts](https://help.shopify.com/en/manual/online-sales-channels/agentic-storefronts), on by default for eligible stores, list products in ChatGPT, Google AI Mode and Gemini, Copilot and Meta. The [Fall '26 Edition](https://www.shopify.com/news/fall-26-edition-merchant) added `shop.md`, a shopping skill for any agent, the Shop MCP at shop.dev, and Shop Pay inside personal agents. | 🟢 |
| **Walmart** | [Agent Gateway](https://corporate.walmart.com/news/2026/10/Making-It-Possible-for-Agents-to-Shop-on-Behalf-of-Customers), an MCP server that lets approved agents shop Walmart and Sam's Club, plus **Agent Profiles** with customer-set approvals and spending limits. Announced Oct 2026. | 🟡 Beta |
| **Wix, Squarespace, WooCommerce, commercetools** | Ecommerce platforms bringing Stripe's [Agentic Commerce Suite](https://stripe.com/newsroom/news/agentic-commerce-suite) to their merchants, so stores can sell through multiple AI agents. | 🟡 Rolling out |

## How the layers fit together

A single agent-led purchase usually touches every layer:

1. **Agent:** a shopper asks an assistant (ChatGPT, Gemini, Muse, Copilot, Alexa, Glance) to find something, in a chat app or through a device assistant such as Siri or Qira.
2. **Protocol:** the agent queries merchants' catalogs and carts through UCP, ACP or MCP.
3. **Store:** the retailer or platform (Shopify, Walmart, Salesforce, a Stripe-powered store) returns live products, prices and stock.
4. **Payment:** a tokenized credential (Visa, Mastercard, PayPal, Stripe, Google Pay, Shop Pay) pays without exposing card details, with the shopper approving.
5. **Merchant of record:** in most setups the retailer still owns the order, fulfillment, returns and customer relationship.

## Big Tech shopping agents

The assistants from the largest AI, platform and device companies, and what each can do at checkout.

| Builder | What they're building | Status |
|---|---|---|
| **Amazon** | [Alexa for Shopping](https://www.aboutamazon.com/news/retail/alexa-for-shopping-ai-assistant), which replaced Rufus in May 2026. Its **Buy for Me** feature can purchase products from other brands' websites. Amazon keeps its own store closed to outside agents (see [Signals](#signals-to-watch)). | 🟢 US |
| **Anthropic** | Claude Duet, a proactive agent that can make purchases, supports Shop Pay checkout, including for brands not on Shopify ([Shopify Fall '26 Edition](https://www.shopify.com/news/fall-26-edition-merchant)). Mastercard is also offering merchants Anthropic's commerce agent blueprint. | 🟢 |
| **Google** | [Universal Cart](https://blog.google/products-and-platforms/products/shopping/google-shopping-cart/), a single cart across retailers in Search and the Gemini app, with deal tracking and checkout powered by UCP. UCP checkout runs in AI Mode and Gemini, and is coming to YouTube, Canada, Australia and later the UK. | 🟢 US |
| **Meta** | [Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/), a personal AI agent launched Sept 2026 that can shop and check out with Link by Stripe, the first agent covered by Link's purchase protections. Shop Pay support followed. | 🟢 US, UK |
| **Microsoft** | [Copilot Checkout](https://about.ads.microsoft.com/en/solutions/technology/agentic-commerce) (Jan 2026) lets shoppers buy inside Copilot without leaving the chat, with PayPal, Shopify and Stripe as partners. Merchants stay the merchant of record. | 🟢 US |
| **OpenAI** | [ChatGPT Wallet](https://openai.com/index/introducing-chatgpt-wallet/) (Nov 2026) lets ChatGPT's "dot" agents pay through merchants' existing checkouts with tokenized cards, with the shopper approving each purchase. Built with American Express, Chase, Mastercard and Visa. It replaces Instant Checkout (Sept 2025), which OpenAI scaled back in March 2026. | 🟡 US, ChatGPT Pro |
| **Perplexity** | [Instant Buy](https://newsroom.paypal-corp.com/2025-11-PayPal-and-Perplexity-Launch-Instant-Buy) (Nov 2025) completes purchases inside Perplexity's chat using PayPal, with the retailer as merchant of record. | 🟢 US |
| **Apple** | Siri AI app actions in iOS 27 let apps, including shopping apps, take requests directly from Siri. Glance integrated in Sept 2026. | 🟡 Beta |
| **Lenovo and Motorola** | [Qira](https://www.lenovo.com/us/en/qira/), a personal AI that works across Lenovo PCs and tablets and Motorola phones. Shopping requests are handled through Glance (announced Oct 2026). | 🔵 |

## Signals to watch

- **Open vs closed stores.** Amazon began blocking third-party agents such as Muse from shopping its site in Sept 2026, while Walmart opened its Agent Gateway weeks later ([TechCrunch](https://techcrunch.com/2026/10/21/while-amazon-blocks-ai-agents-walmart-rolls-out-the-welcome-mat/)).
- **Checkout inside the chat vs on the store.** OpenAI scaled back native checkout and now pays through merchants' own checkouts, while Google, Microsoft and Perplexity keep checkout inside their assistants.
- **Protocol consolidation.** ACP and UCP overlap. UCP's Tech Council doubled to ten members in April 2026, and PayPal and Stripe support both.
- **Agents beyond chat apps.** Shopping is spreading into system assistants (Siri, Qira), lock screens and TVs.
- **Payment trust.** Agent payments rely on tokens, per-purchase approval and agent verification. Standards bodies such as the FIDO Alliance are now involved, and stablecoin rails like x402 are growing alongside cards.
- **Holiday 2026 data.** [Salesforce](https://www.salesforce.com/news/press-releases/2026/12/03/cyber-week-results-2026/) estimates AI and agents influenced about $77.5 billion of $352.4 billion in global Cyber Week online sales. [Adobe](https://news.adobe.com/news/2026/12/us-cyber-monday-hits-record) measured AI traffic to US retail sites up 91% year over year on Cyber Monday.

## Contributing

Know a builder that's missing, or spot something out of date? Contributions are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md). Please link to official sources and keep descriptions neutral.

## About

This list is maintained by NineE, an [AI shopping agent](https://www.ninee.ai) you create for
yourself to discover, compare and decide across fashion, beauty, electronics, home and more, then
buy directly from each brand's own store. NineE is free for shoppers on web, iOS and Android.

Entries are checked against each builder's own announcements. Published industry maps, including
NineE's editorial "Agentic Commerce Companies: Who's Building What" and Glance's "Who Leads Agentic
Commerce", were used as starting points.

## License

[CC0 1.0](LICENSE). You can copy, adapt and share this list, no permission needed.
