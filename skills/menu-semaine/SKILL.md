---
name: menu-semaine
description: Quand l'utilisateur demande un menu de la semaine (souvent avec photos de son frigo/ses légumes) et la liste de courses pour le marché.
---

# Menu de la semaine

Répondre en français. Le résultat est **une seule page HTML publiée comme artifact** (elle s'ouvre dans le panneau latéral), titre « Menu de la semaine ». Ne pas recopier le menu dans la conversation : une ou deux phrases suffisent. À chaque modification demandée, mettre à jour la même page et la republier.

## Contexte habituel
- Semaines avec les enfants : compter pour 3 personnes, plats que les enfants aiment, idées pour les faire participer.
- Le marché est le dimanche matin. Il aime ensuite préparer un maximum à l'avance le dimanche après-midi/soir, avec ce qu'il a déjà et ce qu'il a acheté au marché (surtout le repas du lundi soir). Si la demande arrive après le marché, ne compter que sur ce qu'il a déjà pour la préparation du jour.
- Prendre en compte les jours particuliers (grève, enfants à la maison le midi, mercredi midi).
- Préférences : pas de pizza maison (trop galère). Fanes (radis, navets) : en soupe uniquement, jamais en quiche.
- Au marché, il n'achète pas : crème, beurre, lait, gruyère, fromage, pain de mie → ranger ces articles dans « 🏪 Supermarché ».

## Étapes
1. Identifier sur les photos les légumes, fruits et produits disponibles, avec quantités estimées. En cas de doute (légume non identifiable, quantités), faire un questionnaire (widget de choix) pour confirmer avant de finaliser.
2. Construire le menu en utilisant d'abord les légumes les plus fragiles. Pour l'inspiration (idées de plats de saison, façons d'utiliser un légume), chercher sur papillesetpupilles.fr (blog d'Anne Lataillade), par exemple avec WebSearch « "Papilles et Pupilles" <légume> recette » (le site refuse souvent WebFetch). Garder des plats simples et adaptés aux enfants.
3. Vérifier les quantités de chaque légume (ce qu'il a vs ce qu'il faut) et compléter la liste de courses.
4. Marquer les ingrédients de placard incertains avec ❓.
5. Publier la page (voir ci-dessous).
6. Après le marché : quand il dit qu'il a coché ses achats, lire les coches (`db_get` sur `etat/coches` de l'artifact) et adapter le menu, la préparation et la liste (ce qui manque → supermarché ou plat de remplacement), puis republier.

## La page HTML

Modèle complet : `template.html` à côté de ce fichier (aussi sur https://github.com/steph-ben/brainsell/blob/main/skills/menu-semaine/template.html). Garder son style et son script, ne remplacer que les tableaux de données `MENU`, `COURSES`, `PREPA`, les dates de l'en-tête, la clé `KEY` et les rappels.

**Style** : comme un rendu Markdown (style GitHub) — police système, fond blanc / sombre en mode nuit, titres soulignés d'un trait, tableau à bordures simples, liens bleus, vraies cases à cocher. Pas de police décorative, pas de cartes colorées, pas de photos, pas de liens de navigation en haut.

**Contenu, dans cet ordre** :
1. En-tête : `# Menu de la semaine` + dates + « 3 personnes ».
2. **Menu** — légende `🔪 à préparer aujourd'hui · ✅ tu l'as déjà · ❓ à vérifier dans tes placards`, puis tableau à 3 colonnes :
   - « Quand » : jour + repas (midi/soir) dans la même case.
   - « Plat » : 🔪 devant les plats qu'on peut préparer à l'avance le dimanche (+ en italique ce qui est préparé) ; chaque plat en lien. Plat tiré de Papilles et Pupilles → lien vers sa recette, avec « (Papilles et Pupilles) ». Sinon lien Marmiton ; si on ne trouve pas la fiche exacte, lien de recherche `https://www.marmiton.org/recettes/recherche.aspx?aqt=mots+cles`. Ne jamais inventer d'URL de recette.
   - « Ingrédients » : liste, un ingrédient par ligne, avec quantités pour 3 et ✅ / ❓ devant.
   - Ligne finale **Goûters** (fruits, gâteau maison avec bananes trop mûres, etc.).
3. **Courses** — cases à cocher, compteur, bouton « Masquer ce qui est acheté », regroupées par stand (🥩 Boucher, 🥕 Légumes, 🍎 Fruits, 🥚 Œufs, 🥖 Boulangerie, 🏪 Supermarché, 🏪 Supermarché si tu n'en as pas). Chaque article avec sa quantité, suivi entre parenthèses des plats auxquels il sert (jour abrégé), ex. `18 œufs (banana bread, quiche, omelette, blanquette, crêpes)`.
4. **Préparation de ce soir** — étapes à cocher, dans l'ordre (le four d'abord), avec comment, temps et conservation.
5. **Rappels** — ex. sortir la viande du congélateur la veille.

**Coches synchronisées** : la page déclare la capacité `db` avec `{"db":{"rules":[{"path":"","read":"view","write":"owner"}]}}` et enregistre l'état dans le document `etat/coches` (`{c: {article: true}, p: {étape: true}, hide}`), avec une copie dans localStorage. Ainsi les coches sont les mêmes sur ordi et téléphone, et Claude peut les lire. Ordre : déclarer la capacité, puis publier la page.

**Nouvelle semaine** : si une page « Menu de la semaine » existe déjà (`list_artifacts`), la republier plutôt qu'en créer une nouvelle (le lien reste le même), changer `KEY`, et remettre les coches à zéro (`db_write` : `set` de `etat/coches` à `{c:{},p:{},hide:false}`).

Rester concis : pas de longue introduction.
