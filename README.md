# 🛡️ BREACHRANGE

Mini-lab de pentest web pédagogique — un environnement isolé pour s'entraîner à identifier et exploiter des vulnérabilités classiques (OWASP), avec de vraies protections simulées à contourner.

**[→ Voir le lab en ligne](#)** *(à compléter avec le lien GitHub Pages)*

---

> ## 🚧 Projet en cours d'amélioration
>
> **BREACHRANGE est activement en train d'évoluer pour devenir un véritable terrain d'entraînement, concret et progressif** : monter en compétence sur les techniques d'attaque et de défense web, et pouvoir s'exercer en toute sécurité, sans jamais toucher à un système réel. De nouveaux modules, un onglet **Cours** (ressources, notions clés, techniques à connaître) et des mises à jour régulières sont prévus.

---

## À propos

BREACHRANGE est un projet personnel construit pour approfondir la compréhension pratique des vulnérabilités web les plus courantes. Plutôt que de se contenter de lire la théorie OWASP, chaque module reproduit une faille dans un bac à sable 100% client-side, avec un filtre ou une protection réaliste à contourner — pas un champ ouvert qui se résout au premier essai.

Aucun serveur réel n'est impliqué : tout le comportement "backend" (filtres, tokens, rate limiting) est simulé en JavaScript côté navigateur. Le projet est donc safe à déployer publiquement et à partager.

## Modules disponibles

| # | Module | Difficulté | Concept |
|---|--------|-----------|---------|
| 01 | **Reflected XSS** | Moyen | Contourner un filtre WAF à passe unique (blacklist de motifs) |
| 02 | **SQL Injection** | Moyen | Contourner un filtre de mot-clé par duplication de motif |
| 03 | **IDOR** | Difficile | Falsifier un token de session base64 non signé (décodage/ré-encodage) |
| 04 | **Brute-force** | Moyen | Contourner un rate limiting par IP via rotation d'adresse simulée |
| 05 | **Security Headers** | Théorie | Checklist des en-têtes HTTP essentiels (CSP, HSTS, X-Frame-Options...) |

Chaque module résolu délivre un flag et loggue l'exploit dans une console en temps réel, façon CTF.

## 📚 Onglet Cours (nouveau)

Le site embarque désormais un onglet **Cours**, accessible depuis la barre de navigation, qui regroupe les notions à connaître pour chaque type de faille : concepts clés, méthodo d'exploitation, bonnes pratiques de remédiation, et liens vers des ressources externes de référence (OWASP, PortSwigger Web Security Academy, TryHackMe, HackTheBox...). L'objectif est de pouvoir alterner entre théorie et pratique sans quitter le lab.

## Pourquoi ce projet

- Comprendre une faille en l'exploitant soi-même plutôt qu'en la lisant uniquement dans un cours
- S'entraîner à des techniques de bypass réalistes : filtrage à passe unique, tokens non signés, rate limiting naïf

## Stack technique

- HTML / CSS / JavaScript vanilla — aucune dépendance, aucun build
- Aucun backend, aucune base de données réelle
- Ouvrable directement dans n'importe quel navigateur (`index.html`)

## Lancer le lab en local

```bash
git clone https://github.com/k-9-user/breachrange.git
cd breachrange
```

Puis ouvrir `index.html` directement dans un navigateur — aucune installation nécessaire.
`

## Auteur

**Kheira** — [github.com/k-9-user](https://github.com/k-9-user)

---

*Projet réalisé à but pédagogique uniquement. Aucune des techniques présentées ne doit être utilisée contre un système sans autorisation explicite.*
