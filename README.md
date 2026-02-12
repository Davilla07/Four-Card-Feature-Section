# Frontend Mentor - Solução do componente de quatro cards de recursos

Esta é uma solução para o [desafio Four Card Feature Section do Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-7V65V1qB8). Os desafios do Frontend Mentor ajudam você a aprimorar suas habilidades de codificação construindo projetos realistas.

## Sumário

- [Visão geral](#visão-geral)
  - [Captura de tela](#captura-de-tela)
  - [Links](#links)
- [Meu processo](#meu-processo)
  - [Ferramentas utilizadas](#ferramentas-utilizadas)
  - [O que aprendi](#o-que-aprendi)
  - [Desenvolvimento futuro](#desenvolvimento-futuro)
  - [Recursos úteis](#recursos-úteis)
- [Autor](#autor)

## Visão geral

### Captura de tela

| Mobile | Tablet | Desktop |
|--------|--------|---------|
| ![layout-mobile-screenshot.jpg](./layout-mobile-screenshot.jpg) | ![layout-tablets-screenshot.jpg](./layout-tablets-screenshot.jpg) | ![layout-desktop-screenshot.jpg](./layout-desktop-screenshot.jpg) |

### Links

- URL da solução: [https://github.com/Davilla07/Four-Card-Feature-Section.git](https://github.com/Davilla07/Four-Card-Feature-Section.git)
- URL do site ao vivo: [https://davilla07.github.io/Four-Card-Feature-Section/](https://davilla07.github.io/Four-Card-Feature-Section/)

## Meu processo

### Ferramentas utilizadas

- HTML5 semântico
- Variáveis CSS (Custom Properties)
- Flexbox
- CSS Grid Layout
- Design responsivo (media queries)
- Workflow mobile-first
- Unidades relativas (rem, vw)
- Google Fonts (Poppins)
- CSS Reset
- Metodologia BEM (parcial)
- CSS Grid para layouts complexos

### O que aprendi

Este projeto foi um marco na minha jornada de **aplicação de CSS Grid Layout**. Aqui estão os principais aprendizados:

**1. Implementação completa de CSS Grid para layouts complexos**

Consegui criar um layout responsivo com Grid para diferentes tamanhos de tela:

```css
/* Tablet - 768px */
.cards-container {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
}

/* Desktop - 1440px */
.cards-container {
  grid-template-columns: repeat(6, 1fr);
  grid-auto-rows: minmax(120px, auto);
  gap: var(--spacing-2g);
}
```
**Por que isso importa:**
- Resolve problemas complexos de layout que seriam difíceis com Flexbox
- Permite posicionamento preciso de elementos
- Facilita a criação de layouts assimétricos (como o design original)

**2. Uso avançado de Grid para posicionamento específico**
Usei a propriedade grid-column e grid-row para posicionar elementos de forma precisa:
```css
.card:nth-child(1) {
  grid-column: 1 / 3;
  grid-row: 1 / 3;
}

.card:nth-child(4) {
  grid-column: 5 / 7;
  grid-row: 1 / 3;
}
```
**Como funciona:**
- grid-column: 1 / 3 = ocupa da coluna 1 até a 3
- grid-row: 1 / 3 = ocupa da linha 1 até a 3
- Permite criar layouts assimétricos com precisão

**3. Sistema de variáveis CSS para espaçamentos**
Criei um sistema consistente de variáveis para espaçamentos:
```css
:root {
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-2g: 1.75rem;
  --spacing-xl: 2rem;
  --spacing-x2: 3rem;
}
```
**Vantagens:**
- Facilita a manutenção do projeto
- Garante consistência em todo o layout
- Permite ajustes globais com uma única mudança

**4. Mobile-first com media queries estratégicas**
Implementei um fluxo mobile-first com breakpoints bem definidos:
```css
/* Mobile (padrão) */
.general-card-container {
  max-width: 375px;
}

/* Tablet */
@media (min-width: 768px) {
  .general-card-container {
    max-width: 768px;
  }
}

/* Desktop */
@media (min-width: 1440px) {
  .general-card-container {
    max-width: 1440px;
    padding: var(--spacing-md) 12rem;
  }
}
```
**Benefícios:**
- Melhor performance em dispositivos móveis
- Redução de código duplicado
- Facilita a manutenção do layout


## Desenvolvimento futuro ##

**Pontos fortes do projeto:**
✅ CSS Grid Layout - Implementação completa para layouts complexos
✅ Design responsivo - Layout que se adapta perfeitamente de mobile a desktop
✅ Variáveis CSS bem organizadas - Sistema consistente de espaçamento e cores
✅ Estrutura semântica - HTML bem estruturado com classes significativas
✅ Mobile-first - Fluxo de desenvolvimento correto

**Áreas para aprimorar nos próximos projetos:**
🔧 Estados interativos - Implementar hover e focus para todos os cards
🔧 Acessibilidade - Melhorar contraste de cores para usuários com deficiência visual
🔧 Performance de imagens - Adicionar loading="lazy" para otimização
🔧 Metodologia BEM - Padronizar nomes de classes para melhor escalabilidade
🔧 CSS Grid avançado - Explorar grid-template-areas para layouts mais complexos


**Próximos conceitos a dominar:**
- CSS Grid avançado - Para layouts complexos com grid-template-areas
- Metodologia BEM - Para nomeação consistente e escalável de classes CSS
- Pré-processadores CSS (SASS) - Para variáveis avançadas, mixins e funções
- Bootstrap - Para prototipagem rápida e componentes responsivos
- Tailwind CSS - Para desenvolvimento ágil com utilitários
- Transições e animações CSS - Para micro-interações e feedback visual
- Acessibilidade avançada - ARIA labels, contraste de cores, navegação por teclado

**Recursos úteis**
- MDN Web Docs - CSS Grid - Guia completo sobre Grid Layout
- CSS-Tricks - Complete Guide to Grid - Referência definitiva para Grid
- Google Fonts - Poppins - Fonte usada no projeto
- CSS Units - PX vs EM vs REM - Entendendo unidades relativas
- WebAIM - Acessibilidade com Teclado - Diretrizes para navegação com teclado
- CSS Grid Generator - Ferramenta para visualizar layouts Grid

## Autor ##
- Frontend Mentor - @Davilla07
- GitHub - @Davilla07