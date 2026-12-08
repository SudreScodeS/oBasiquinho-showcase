
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14213D,100:7B2233&height=170&section=header&text=O%20Basiquinho&fontColor=ffffff&fontSize=42&fontAlignY=38&desc=Sistema%20de%20pedidos%20para%20hamburgueria%20artesanal&descAlignY=60&descSize=16" width="100%"/>

<img src="https://img.shields.io/badge/c%C3%B3digo-privado%20%C2%B7%20sob%20solicita%C3%A7%C3%A3o-7B2233?style=flat-square&logo=github"/>

</div>

Site de **pedidos online para uma hamburgueria artesanal**: o cliente monta o pedido, paga por PIX e acompanha a entrega; a loja gerencia tudo por um painel admin. Também roda como **app Android** (Capacitor).

## ✨ Funcionalidades
| Módulo | O que faz |
|---|---|
| 🍔 **Cardápio e carrinho** | Cardápio com combos, carrinho persistente e sugestão de sobremesa antes de fechar o pedido |
| 💸 **Checkout com PIX** | QR Code e código copia-e-cola gerados no site, com envio de comprovante |
| 🛵 **Entrega e retirada** | Delivery via Uber Moto (frete cotado pela loja) ou retirada no balcão, com busca de endereço por CEP |
| 🔔 **Acompanhamento** | Status do pedido em tempo real, notificações push e confirmação de recebimento |
| 🧑‍🍳 **Painel admin** | Pedidos, cardápio e combos, estoque do dia, clientes, promoções, relatórios, notificações e configurações da loja |
| 📱 **App Android** | Mesma base de código empacotada com Capacitor, com notificações nativas |
| 🔒 **Segurança** | Sessão JWT httpOnly, rate limit, comprovantes fora da pasta pública (acesso autenticado) e RLS no banco |

## 🧰 Stack
<p align="center"><img src="https://skillicons.dev/icons?i=ts,nextjs,react,tailwind,postgres,prisma&theme=dark"/></p>
<p align="center"><sub>Next.js 15 · React 19 · TypeScript · Tailwind v4 · PostgreSQL (Neon) + Prisma · Auth.js · Zod · Web Push · Resend · Capacitor · Render · Cloudflare</sub></p>

## 👨‍💻 Meu papel
Desenvolvi o sistema do início ao fim: front-end e back-end, modelagem do banco com Prisma, autenticação, checkout com PIX, painel admin, notificações, segurança (rate limit e RLS), testes e deploy no Render.

---
📫 **Código disponível sob solicitação:** v.sudresilva@gmail.com · [LinkedIn](https://www.linkedin.com/in/victor-sudre/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7B2233,100:14213D&height=90&section=footer" width="100%"/>
