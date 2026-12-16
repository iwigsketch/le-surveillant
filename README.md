# Le Surveillant

Appli anti-scroll : ton téléphone fait le mouchard, ton ordi te crie dessus.

## Comment ça marche
1. Ouvre le site sur ton **ordi** → clique sur « C'est mon ordi ». Un code de 8 caractères s'affiche (ex. K7QF-M2XP). Monte le son.
2. Ouvre le même site sur ton **téléphone** → tape le code → « C'est mon téléphone ».
3. Pose le téléphone sur le bureau, page ouverte (désactive la mise en veille auto).
4. Si tu quittes la page du téléphone pour scroller, l'ordi passe au rouge, siffle, te sermonne et affiche un meme.

## Vie privée
Aucun compte, aucune donnée personnelle. Seul l'état du téléphone (« posé » ou « parti ») passe par
un service public gratuit (ntfy.sh), chiffré avec le code de séance. Le code lui-même n'est jamais envoyé.
Les polices viennent de Google Fonts (ton navigateur les télécharge, comme sur la plupart des sites).
Rien n'est enregistré, à part le niveau de sévérité choisi, gardé dans ton navigateur.

## Fichiers
- `index.html` : toute l'appli
- `gifs/` : les memes animés (en vidéo WebM + MP4 pour que ça charge vite)
