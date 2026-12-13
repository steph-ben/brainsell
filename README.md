# brainsell

Mes compétences (skills) pour Claude.

## Skills

| Skill | À quoi ça sert |
|---|---|
| [menu-semaine](skills/menu-semaine/SKILL.md) | Menu de la semaine avec les enfants à partir de photos du frigo : tableau des repas, liste de courses à cocher, préparation du dimanche, le tout dans une page HTML. |
| [grilling](skills/grilling/SKILL.md) | Interrogatoire méthodique sur un plan ou une décision : questions numérotées par séries, chacune avec une réponse recommandée, jusqu'à ce que tout soit tranché. Repris de [mattpocock/skills](https://github.com/mattpocock/skills) (licence MIT). Se lance avec « grill me ». |

## Installer un skill

**Sur Claude (web, desktop, mobile)**
1. Télécharger le dossier du skill (par ex. `skills/menu-semaine/`) et le compresser en ZIP.
2. Dans Claude : Customize > Skills > « + » > « Create skill » > « Upload a skill », puis choisir le ZIP.

**Sur Claude Code**
Copier le dossier dans `~/.claude/skills/` :

```sh
cp -r skills/menu-semaine ~/.claude/skills/
```
