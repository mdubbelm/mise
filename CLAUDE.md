# CLAUDE.md - Mise

Dit bestand bevat alle context die Claude Code nodig heeft om effectief te werken aan dit project.

---

## Project overzicht

**Naam**: Mise (van "mise en place")
**Type**: Progressive Web App
**Status**: In development
**Tagline**: Jouw persoonlijke receptenbibliotheek

### Beschrijving

Mise is een app voor het beheren en doorzoeken van recepten uit je eigen kookboeken. Met AI-ondersteuning kun je recepten fotograferen en automatisch laten extraheren, porties herberekenen, en slim zoeken op ingrediënten of bereidingstijd.

### Inspiratie
- [Eat Your Books](https://www.eatyourbooks.com/) - Zoeken in kookboeken op ingrediënt
- [HeerlijkZoeken](https://heerlijkzoeken.nl/) - Nederlandse variant

### Wat Mise anders doet
| Feature | Bestaande apps | Mise |
|---------|---------------|------|
| Recepten toevoegen | Handmatig | **Foto → AI extraheert recept** |
| Porties aanpassen | Niet/beperkt | **AI herberekent ingrediënten** |
| Database | Hun index | **Jouw eigen kookboeken** |
| Kosten | Abonnement | **Gratis, eigen data** |

---

## Tech stack

- **Frontend**: Vanilla JS (ES6+), Vite 6
- **Styling**: CSS (custom properties), mobile-first
- **AI**: Claude API (Anthropic) voor OCR en tekst-extractie
- **Storage**: localStorage (MVP), later evt. Supabase
- **Build**: Vite
- **Deployment**: GitHub Pages (gepland)

---

## Development commands

```bash
# Installatie
npm install

# Development server
npm run dev

# Linting
npm run lint

# Tests
npm run test

# Production build
npm run build
```

---

## Features (MVP)

### 1. Kookboeken beheren
- [ ] Boek toevoegen (titel, auteur, foto omslag)
- [ ] Boeken lijst weergeven
- [ ] Boek bewerken/verwijderen

### 2. Recepten toevoegen
- [ ] Handmatig invoeren (titel, ingrediënten, bereiding, tijd)
- [ ] **Foto uploaden → AI extraheert recept**
- [ ] Koppelen aan kookboek + paginanummer
- [ ] Categoriseren (voorgerecht, hoofd, dessert, etc.)
- [ ] Tags (vegetarisch, snel, feestelijk, etc.)

### 3. Slim zoeken
- [ ] Op ingrediënt ("wat kan ik maken met courgette?")
- [ ] Op bereidingstijd ("recepten onder 30 min")
- [ ] Op kookboek
- [ ] Op tags/categorie

### 4. Portie-calculator
- [ ] Origineel aantal personen invoeren
- [ ] Gewenst aantal → AI herberekent ingrediënten

---

## Data model

### Kookboek
```javascript
{
  id: "uuid",
  title: "Ottolenghi Simple",
  author: "Yotam Ottolenghi",
  coverImage: "base64 of url",
  createdAt: "2025-12-05",
  recipeCount: 12
}
```

### Recept
```javascript
{
  id: "uuid",
  bookId: "uuid",           // Koppeling naar kookboek
  pageNumber: 42,           // Pagina in het boek
  title: "Pasta met courgette",
  description: "Snelle doordeweekse pasta",
  servings: 4,              // Origineel aantal personen
  prepTime: 15,             // Voorbereidingstijd in minuten
  cookTime: 20,             // Bereidingstijd in minuten
  totalTime: 35,            // Totale tijd
  ingredients: [
    { amount: 400, unit: "g", name: "spaghetti" },
    { amount: 2, unit: "stuks", name: "courgette" },
    { amount: 3, unit: "el", name: "olijfolie" }
  ],
  instructions: [
    "Kook de pasta volgens de verpakking.",
    "Snijd de courgette in dunne plakjes.",
    "..."
  ],
  category: "hoofdgerecht",  // voorgerecht, hoofdgerecht, dessert, etc.
  tags: ["vegetarisch", "snel", "pasta"],
  sourceImage: "base64",     // Originele foto van recept
  createdAt: "2025-12-05",
  updatedAt: "2025-12-05"
}
```

---

## AI integratie (Claude API)

### Recept extractie uit foto
```javascript
// Prompt template voor Claude
const extractRecipePrompt = `
Analyseer deze foto van een recept en extraheer de informatie in JSON formaat:

{
  "title": "Naam van het recept",
  "servings": 4,
  "prepTime": 15,
  "cookTime": 30,
  "ingredients": [
    { "amount": 400, "unit": "g", "name": "ingredient" }
  ],
  "instructions": ["Stap 1", "Stap 2"],
  "tags": ["vegetarisch", "snel"]
}

Let op:
- Vertaal naar Nederlands indien nodig
- Standaardiseer eenheden (g, ml, el, tl, stuks)
- Schat tijden in als niet vermeld
`;
```

### Portie herberekening
```javascript
const recalculatePrompt = `
Herbereken dit recept van ${original} naar ${desired} personen.
Pas de hoeveelheden logisch aan (niet alles is lineair).

Huidige ingrediënten:
${JSON.stringify(ingredients)}

Geef terug als JSON array met aangepaste amounts.
`;
```

---

## Projectstructuur

```
mise/
├── CLAUDE.md          ← Dit bestand
├── LEARNINGS.md       ← Opgedane kennis
├── README.md          ← Publieke documentatie
├── package.json
├── vite.config.js
├── src/
│   ├── index.html     ← Hoofdpagina
│   ├── main.js        ← Entry point
│   ├── styles.css     ← Stylesheet
│   ├── js/
│   │   ├── app.js           ← Main app class
│   │   ├── storage.js       ← localStorage wrapper
│   │   ├── ai.js            ← Claude API calls
│   │   └── components/      ← UI components
│   │       ├── BookList.js
│   │       ├── RecipeCard.js
│   │       ├── RecipeForm.js
│   │       └── Search.js
│   └── assets/
│       └── icons/
└── public/
```

---

## UI/UX richtlijnen

### Design principes
- **Mobile-first**: Primair gebruik is in de keuken op telefoon
- **Schone interface**: Focus op content, niet op chrome
- **Snelle toegang**: Zoeken moet instant voelen
- **Leesbaar**: Grote tekst voor gebruik tijdens koken

### Kleurenpalet (voorlopig)
```css
:root {
  --color-primary: #2D5A3D;    /* Donkergroen - keuken/natuur */
  --color-secondary: #8B4513;  /* Warm bruin - kookboek */
  --color-accent: #E07B39;     /* Oranje - warmte/eten */
  --color-background: #FDFBF7; /* Warm wit - papier */
  --color-text: #2C2C2C;       /* Donkergrijs */
}
```

---

## Workspace context

Dit project volgt de richtlijnen uit:
- `~/Projecten/CLAUDE.md` - Workspace-brede regels
- `~/Projecten/DESIGN_PRINCIPLES.md` - Design richtlijnen

### Relevante agents
- `_agents/development/frontend-developer.md` - Frontend expertise
- `_agents/design/ux-designer.md` - User experience
- `_agents/design/ui-designer.md` - Visual design

---

## Roadmap

### Fase 1: Foundation (MVP)
- [ ] Basic UI met navigatie
- [ ] Kookboeken CRUD
- [ ] Recepten CRUD (handmatig)
- [ ] localStorage persistence
- [ ] Basis zoekfunctie

### Fase 2: AI Integration
- [ ] Foto upload component
- [ ] Claude API integratie
- [ ] Recept extractie uit foto
- [ ] Portie herberekening

### Fase 3: Polish
- [ ] Geavanceerd zoeken (filters, combinaties)
- [ ] PWA (offline, installeerbaar)
- [ ] Import/export functionaliteit
- [ ] Optioneel: Supabase voor sync

---

**Laatste update**: 2025-12-05
