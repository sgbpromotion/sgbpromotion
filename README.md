SGB Promotion - Site Next.js (prêt pour Vercel)

Contenu:
- Next.js + Tailwind CSS
- Bilingue FR / AR (FR par défaut)
- Contact form via FormSubmit.co -> contact@sgbpromotion.com
- Google Maps iframe pour l'adresse
- Logo optimisé en /public/logo.png et favicon

Déploiement rapide sur Vercel:
1. Crée un compte sur https://vercel.com et connecte ton GitHub (ou tu peux importer local).
2. Crée un nouveau projet -> Import Project -> Upload (ou connecter repo).
3. Si tu téléverses l'archive ZIP, Vercel détectera Next.js automatiquement.
4. Définis le domaine personnalisé (sgbpromotion.com) dans Vercel -> Domains.
5. Configure les enregistrements DNS (point A / CNAME) comme demandé par Vercel ou ton registrar.
6. Pour l'email, Zoho est déjà configuré: vérifie les enregistrements MX chez ton registrar.

Notes:
- Pour traductions plus avancées and SEO, tu can integrate next-i18next or the built-in Next.js i18n.
- Pour changer les textes, édite les fichiers dans /pages et /components.
