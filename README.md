# ✦ Lumina — Guidance personnalisée & réassurance

> Plateforme de guidance symbolique mêlant astrologie basée sur des données réelles et gestion émotionnelle douce.

---

## ✨ Présentation

Lumina aide une personne à :
- Comprendre sa période actuelle via les données astrologiques du jour
- Obtenir une lecture personnalisée croisée avec son état émotionnel
- Recevoir des conseils concrets, doux et non culpabilisants
- Se sentir rassurée et comprise — sans jamais être trompée

**Ce que Lumina ne fait PAS :** diagnostics médicaux, prédictions certaines, pseudo-thérapie.

---

## 🏗️ Stack technique

- **Framework** : Next.js 14 (App Router)
- **Langage** : TypeScript
- **Styles** : Tailwind CSS + CSS custom properties
- **Animations** : CSS natif + canvas (étoiles)
- **Données astro** : AstrologyAPI.com (avec fallback local)
- **Stockage** : localStorage (100% côté client, aucun serveur)

---

## 🚀 Lancement local

### 1. Cloner et installer

```bash
git clone <repo>
cd astro-guidance
npm install
```

### 2. Configurer les variables d'environnement

```bash
cp .env.example .env.local
```

Éditez `.env.local` :

```env
# Optionnel — sans ces clés, le site fonctionne en mode fallback
ASTRO_API_USER_ID=votre_user_id
ASTRO_API_KEY=votre_clé_api
```

> Pour obtenir une clé : https://astrologyapi.com (plan gratuit disponible)

### 3. Lancer en développement

```bash
npm run dev
```

Le site est disponible sur **http://localhost:3000**

### 4. Build production

```bash
npm run build
npm start
```

---

## 🔮 Source des données astrologiques

### API principale : AstrologyAPI.com

**Pourquoi ce choix ?**
- API REST simple, bien documentée
- Endpoints stables pour positions planétaires, phases lunaires, rétrogrades
- Plan gratuit disponible pour les tests
- Authentification Basic Auth

**Endpoints utilisés :**
- `POST /v1/planets/tropical` — positions planétaires
- `POST /v1/moon_phase` — phase lunaire du jour

### Fallback local (sans clé API)

En l'absence de clé configurée, Lumina utilise des calculs locaux :
- **Phase lunaire** : algorithme de John Conway (précision ±1 jour)
- **Signe solaire** : calcul exact basé sur les dates de changement de signe
- **Signe lunaire** : approximation par rotation (~2.5j/signe)
- **Rétrogrades** : périodes approximatives pré-calculées

Le mode fallback est **entièrement fonctionnel** et produit des analyses cohérentes.

---

## 📁 Structure du projet

```
src/
├── app/                    # Pages Next.js (App Router)
│   ├── page.tsx            # Landing page
│   ├── questionnaire/      # Questionnaire multi-étapes
│   ├── resultat/           # Page de résultat
│   ├── suivi/              # Historique local
│   ├── methode/            # À propos / méthode
│   ├── mentions/           # Mentions légales
│   └── api/astro/          # API route données astro
│
├── components/
│   ├── ui/                 # Atoms (Button, Card, Badge...)
│   ├── layout/             # Header, Footer, PageWrapper
│   ├── landing/            # Sections landing page
│   ├── questionnaire/      # Steps + Shell orchestrateur
│   ├── resultat/           # 6 blocs de résultat
│   └── suivi/              # Historique
│
├── lib/
│   ├── astro/              # Service astro + éphémérides + interpréteur
│   ├── scoring/            # Score émotionnel + safety check + builder
│   ├── content/            # Banques de conseils et messages
│   └── utils/              # Zodiac, storage, dates
│
└── types/                  # Interfaces TypeScript
```

---

## 🎨 Design System

| Token | Valeur | Usage |
|---|---|---|
| `--color-bg` | `#0D0812` | Background |
| `--color-deep` | `#500916` | Accents sombres |
| `--color-primary` | `#E8185A` | CTA, highlights |
| `--color-cream` | `#F5EDE6` | Texte principal |
| `--color-gold` | `#D4AF37` | Accents premium |

**Typographies :**
- Titres : `Playfair Display` (Google Fonts)
- Corps : `Inter` (Google Fonts)

---

## ☁️ Déploiement sur Vercel

### Option 1 : Via CLI

```bash
npm install -g vercel
vercel
```

### Option 2 : Via interface Vercel

1. Connectez votre repo sur [vercel.com](https://vercel.com)
2. Dans **Settings > Environment Variables**, ajoutez :
   - `ASTRO_API_USER_ID`
   - `ASTRO_API_KEY`
3. Déclenchez un déploiement

### Variables d'environnement sur Vercel

```
ASTRO_API_USER_ID = [votre user ID AstrologyAPI]
ASTRO_API_KEY     = [votre clé API AstrologyAPI]
```

> Sans ces variables, Vercel déploiera en mode fallback — entièrement fonctionnel.

---

## 🛡️ Sécurité émotionnelle

Lumina intègre une logique de `safetyCheck` :

| Niveau | Déclencheur | Comportement |
|---|---|---|
| `normal` | Stress < 60 | Parcours standard |
| `moderate` | Stress 60–79 | Ton renforcé soutien, encart prudence |
| `high` | Stress ≥ 80 ou stress = 5/5 | Alerte visible, ressources d'aide, ton très prudent |

---

## 📋 Checklist de lancement

- [ ] `npm install` ✓
- [ ] `.env.local` configuré (ou accepter le mode fallback)
- [ ] `npm run dev` → test local
- [ ] Vérifier le questionnaire end-to-end
- [ ] Vérifier la page résultat
- [ ] Vérifier la page suivi
- [ ] `npm run build` → pas d'erreur
- [ ] Déploiement Vercel

---

## 📝 Licence

Usage privé. Tous droits réservés.

---

*Lumina — Guidance symbolique & réassurance émotionnelle responsable.*
