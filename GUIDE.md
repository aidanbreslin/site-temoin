# Site témoin — mise en ligne (environ 20 min)

## 1. GitHub (stocke le site)
1. Crée un compte sur github.com.
2. Clique sur « + » → « New repository ». Nom : site-temoin. Clique sur « Create repository ».
3. Clique sur « uploading an existing file » et glisse TOUT le contenu du dossier (index.html, robots.txt, les dossiers content et images). Clique sur « Commit changes ».
4. Le fichier .pages.yml est caché sur Mac, il ne part donc pas avec le reste. Clique sur « Add file » → « Create new file », nomme-le exactement .pages.yml, colle le contenu de pages-config.txt, puis clique sur « Commit changes ».

## 2. Cloudflare Pages (met le site en ligne, gratuit)
1. Crée un compte sur dash.cloudflare.com.
2. Va dans « Workers & Pages » → « Create » → onglet « Pages » → « Connect to Git ». Autorise GitHub, puis choisis site-temoin.
3. Framework preset : None. Build command : vide. Build output directory : vide ou « / ». Clique sur « Save and Deploy ».
4. Tu obtiens un lien du type site-temoin.pages.dev. Ouvre-le : le site doit s'afficher.

## 3. Pages CMS (l'espace d'édition)
1. Va sur app.pagescms.org → « Sign in with GitHub ». Autorise l'accès au dépôt site-temoin.
2. Ouvre site-temoin → « Contenu du site ».
3. Test : change « 07:00 » du lundi en « 08:00 » → « Save ».
4. Attends environ 1 minute, puis recharge site-temoin.pages.dev : le lundi doit afficher 08:00.

## Si quelque chose bloque
- Pages CMS affiche une erreur de configuration : envoie une capture à Claude.
- En secours, tu peux toujours modifier content/site.json directement sur GitHub (icône crayon), et le site se met à jour pareil.
