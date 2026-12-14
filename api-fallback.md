# Préparer un repli API documenté

État documentaire : 14 décembre 2026. Vérifier les sources avant modification.
Ne pas appliquer cette configuration à Claude.ai, à un client tiers ou à un SDK
sans avoir établi qu'ils exposent réellement les options concernées.

## Diagnostic

Relever le modèle, la plateforme, la version du SDK, `stop_reason` et, si fourni,
`stop_details.category`. Un refus structuré est distinct d'une panne HTTP ou
d'un texte de refus ordinaire. Ne pas deviner la catégorie.

Source : https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback

## Configuration à préparer

Pour une intégration Python compatible, les options documentées à ajouter à
`client.beta.messages.create` sont :

```python
fallback_options = {
    "fallbacks": "default",
    "betas": ["server-side-fallback-2026-07-01"],
}
```

Cet extrait seul n'exécute rien. Conserver la requête utile et le modèle vérifié
du projet ; intégrer les options dans son appel existant. Ne pas dupliquer une
clé déjà présente. Vérifier les accès, la facturation et le budget autorisé.
Le routage dépend du modèle et de la catégorie ; il peut se terminer par un refus.

Source : https://github.com/anthropics/skills/blob/main/skills/claude-api/python/claude-api/README.md

## Vérification

Lire le modèle effectif et les itérations d'usage. La présence d'une itération
`fallback_message` indique une tentative de repli ; vérifier aussi que la réponse
finale ne porte pas `stop_reason` égal à `refusal`. Évaluer ensuite sa pertinence,
car un résultat non refusé peut rester incomplet.

Source : https://github.com/anthropics/skills/blob/main/skills/claude-api/python/claude-api/README.md

Ne pas superposer automatiquement routage serveur et middleware client.
Inspecter l'architecture existante avant de retenir un seul mécanisme adapté.

Source : https://github.com/anthropics/anthropic-sdk-python/blob/main/src/anthropic/lib/middleware/_fallbacks.py

## Limites à vérifier

Les erreurs 429 et 5xx relèvent d'une gestion différente. Le repli serveur n'est
pas universellement disponible, notamment pour certains modèles et pour Message
Batches. Une demande de raisonnement interne privé appelle une correction du
format demandé vers une explication utile, pas une promesse de repli.

Source : https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback

Ne lancer aucun test facturé simplement parce que ce document est chargé.
Préparer le changement et les cas de vérification ; exécuter selon les moyens,
accès et budget déjà autorisés par l'utilisateur.
