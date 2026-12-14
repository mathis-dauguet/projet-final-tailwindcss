# Baobab zoo

- Production url : https://tailwindcss-pp.mathisdauguet.fr/
- Maquette figma : https://www.figma.com/design/aBIXeZ9t3skdMFVILVJuft/Zoo-Baobab-%E2%80%94-Maquette?node-id=0-1&t=h4bEOQzTe5j77Zoo-1

## Installation

Prérequis : [Node.js](https://nodejs.org/) 22.22 ou plus récent (npm est inclus).

```bash
git clone https://github.com/mathis-dauguet/projet-final-tailwindcss.git
cd projet-final-tailwindcss
npm ci
npm run dev
```

Le site est ensuite accessible sur http://localhost:5173.

### Scripts

| Commande | Description |
| --- | --- |
| `npm run dev` | Lance le serveur de développement |
| `npm run typecheck` | Vérifie les types TypeScript |
| `npm run build` | Vérifie les types et génère le site dans `dist/` |
| `npm run preview` | Sert le contenu de `dist/` en local (après un build) |

### Avec Docker

```bash
docker build -t baobab-zoo .
docker run -d --rm --name baobab-zoo -p 8080:80 baobab-zoo
```

Le conteneur tourne en arrière-plan. Le site est accessible sur http://localhost:8080 (en `http`, avec le port).

Pour l'arrêter (nécessaire avant de le relancer, sinon Docker signale un conflit de nom) :

```bash
docker stop baobab-zoo
```

Si le port 8080 est déjà utilisé, remplacer `8080` par un autre port, par exemple `-p 8081:80`.

## Répartition
- Mathis : hébergement, maquette, header, footer, tailwindcss config (theme, ...), page Accueil
- Allan : page Animaux, page Visite
- Adrien : page Réservation, page notfound
