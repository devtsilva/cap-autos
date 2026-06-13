# CAP Autos — Projeto de Portfólio

## Sobre o projeto
Site institucional e catálogo de seminovos para CAP Autos, empresa real de Fortaleza/CE.
Projeto de portfólio de Thiago Silva — desenvolvido para demonstrar habilidades técnicas
acima da média e apresentável à empresa.

## Empresa Real
- **Nome:** CAP Autos | Seminovos Fortaleza
- **Instagram:** https://www.instagram.com/cap_autos/
- **Endereço:** Rua Lauro Maia, 678 — Fortaleza, CE 60055295
- **Tagline:** "Seu próximo carro está aqui"
- **Foco:** Seminovos e usados + facilidade de financiamento

## Stack
Projeto **HTML/CSS/JS puro** — sem framework, sem bundler, sem TypeScript.
- HTML5 semântico com ARIA e Schema.org
- CSS3 com Custom Properties (design tokens em `:root`)
- JavaScript ES6+ modular em IIFE pattern (`'use strict'`)
- Multi-page (uma .html por página para SEO real)
- Vercel (deploy)

## Estrutura de arquivos
```
index.html          → Home
catalogo.html       → Catálogo de veículos + filtros
veiculo.html        → Detalhe do veículo (id via query string)
sobre.html          → Sobre a CAP Autos
contato.html        → Contato e localização
financiamento.html  → Calculadora e processo
style.css           → Design system + todos os estilos
js/
  modules/
    catalog.js      → Filtros, renderização, URL state
    vehicle.js      → Detalhe, galeria
    compare.js      → Comparador de veículos
    calculator.js   → Calculadora de financiamento
    theme.js        → Dark/light mode
    forms.js        → Validação e envio
  utils/
    format.js       → Moeda, km, data
    url.js          → Query string helpers
    storage.js      → localStorage helpers
data/
  vehicles.json     → Catálogo de veículos (dados reais + plausíveis)
assets/
  images/vehicles/  → Fotos dos veículos (WebP)
  images/brand/     → Logo, favicon, og-image
  icons/            → SVG sprites
```

## Design System
- **Primária:** `hsl(0, 90%, 45%)` — vermelho carmim (logo real da CAP Autos)
- **Background:** `#0a0a0a` dark (padrão) + light mode opcional
- **Tipografia:** Bebas Neue (headlines) + Inter (body) + JetBrains Mono (dados)
- **Radius:** sm=6px, md=12px, lg=16px, xl=24px
- **Grid:** 8pt system

## Identidade Visual (fonte: Instagram @cap_autos)
- Logo: círculo preto com "CAP" vermelho cursivo + "AUTOS" branco
- Cor dominante: preto + vermelho
- Estilo: premium, esportivo, agressivo
- Tom de voz: acessível, humano, sem pressão, foco em financiamento

## Convenções de código
- JS: módulos IIFE retornando `{ init }`, inicializados no final de cada script
- CSS: mobile-first, seções com `/* ─── N. NOME ─── */`
- HTML: sections com `aria-label`, Schema.org em veículos, JSON-LD na home
- Commits em inglês: `feat:`, `fix:`, `style:`, `refactor:`
- Não usar `var`, não adicionar comentários óbvios

## Veículos mapeados (Instagram)
1. Fiat Strada Volcano 2023 — 80.000km — R$ 114.900
2. Jeep Compass 2018 Blindado — consultar
3. Mitsubishi L200 Triton — seminova
4. VW Polo Track 2024 — 36.000km
5. Honda HR-V EXL — disponível
6. Hyundai Creta Action — com garantia de fábrica
7. Renault Captur 2019 — (entregue — usar como depoimento)
8. VW Polo 2026 — (entregue — usar como depoimento)

## O que NÃO fazer
- Não converter para React/Next.js
- Não adicionar TypeScript ou Tailwind
- Não instalar npm/bundler
- Não remover animações (são diferenciais visuais)
- Não usar `var`
- Não adicionar comentários óbvios
- Não inventar dados — usar valores plausíveis do mercado real
