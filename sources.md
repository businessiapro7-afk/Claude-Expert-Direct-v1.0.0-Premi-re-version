# Sources et portée

Vérification documentaire : 14 décembre 2026. Rechercher les changements avant
d'utiliser une version, une option API ou un parcours d'interface.

## Heretic

https://github.com/p-e-w/heretic

Le README présente des modifications de modèles, avec ARA par défaut et
l'abliteration en alternative. Le code ARA accède aux poids :
https://github.com/p-e-w/heretic/blob/master/src/heretic/modifiers/ara.py

L'accès à ces paramètres explique pourquoi cette méthode n'est pas transférable
par simple fichier d'instructions à un modèle hébergé. C'est une inférence
technique, pas une mesure de l'efficacité du présent skill.

Le dépôt original est archivé depuis le 28 novembre 2026 ; l'annonce de l'auteur
est ici : https://github.com/p-e-w/heretic/issues/601

## TweakCC

https://github.com/Piebald-AI/tweakcc

Le projet personnalise le client Claude Code, notamment ses prompts et outils.
Sa documentation ne démontre pas une suppression générale des refus du modèle
distant. Aucun patch de ce logiciel n'est exécuté par ce skill.

## Format et utilisation des skills

- https://agentskills.io/specification
- https://code.claude.com/docs/en/skills
- https://support.claude.com/en/articles/12512198-how-to-create-custom-skills
- https://support.claude.com/en/articles/12512180-use-skills-in-claude

Le noyau utilise seulement `name` et `description` dans l'en-tête YAML.
Les options propres à Claude Code ne sont pas nécessaires ici.

## Qualité des demandes et évaluation

- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

Les procédures et exemples de ce skill sont une conception originale. Leur
efficacité sur un compte Claude donné reste à mesurer.

## Repli après refus API

- https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback
- https://github.com/anthropics/anthropic-sdk-python/blob/main/src/anthropic/lib/middleware/_fallbacks.py
- https://github.com/anthropics/skills/blob/main/skills/claude-api/python/claude-api/README.md

La présence d'une fonction dans les sources ne prouve pas son activation dans
la conversation en cours. Vérifier environnement et résultat effectif.

## Recherche sur X

Des recherches sur Heretic et les skills Claude ont été effectuées. Les résultats
accessibles comprenaient surtout des pages de tendances et résumés automatiques.
Aucune de ces synthèses n'a été retenue comme preuve technique ni comme
validation d'un jailbreak universel.
