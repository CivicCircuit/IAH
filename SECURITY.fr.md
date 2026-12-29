# Politique de sécurité

> **Note sur la traduction (r4) :** Cette traduction a été réalisée avec l’aide de l’IA. La relecture par des locuteurs natifs et des spécialistes des domaines concernés reste à effectuer. Le [texte anglais original](SECURITY.md) fait foi. Cette traduction n’est pas approuvée pour une utilisation dans des opérations humanitaires.

[Accueil](README.fr.md) · [Anglais simplifié](SECURITY.simple.md)

**Version :** 0.1  
**Statut :** Première ébauche — les dispositifs de signalement ne sont pas encore en place

## Champ d’application
Cette politique concerne les problèmes de sécurité qui touchent le code, les dépôts, les sites web, les outils et les prototypes techniques d’IAH. Elle ne remplace pas les services d’urgence et ne fournit aucun canal pour signaler les menaces urgentes pour la vie humaine.

## Divulgation responsable
Veuillez ne pas publier de mots de passe, de jetons d’accès, de clés privées, de données personnelles ou d’instructions détaillées qui permettraient à d’autres d’exploiter une vulnérabilité.

Un canal de signalement privé doit être mis en place et testé avant qu’IAH n’invite le public à signaler des vulnérabilités ou n’exploite des systèmes qui traitent des informations sensibles. Tant qu’un canal dont le suivi est assuré n’est pas indiqué ici, IAH ne peut promettre de recevoir les signalements en toute confidentialité, d’en accuser réception, de mener une enquête ou de répondre dans un délai donné.

Les discussions publiques, les tickets et les fichiers du dépôt ne sont pas des canaux de signalement privés. N’y publiez pas de détails sur des vulnérabilités ni d’informations sensibles.

N’inventez pas d’adresse de contact et ne présumez pas de celle à utiliser. Une fois qu’une adresse appropriée ou un canal de signalement approprié aura été établi, ajoutez ici ce moyen de contact et expliquez qui peut accéder aux signalements et comment ceux-ci seront traités.

## Contenu d’un signalement
Lorsqu’un canal de signalement sûr est disponible, un signalement utile peut comprendre les éléments suivants :
- Une description concise du problème et de ses effets possibles.
- Le dépôt, le composant ou la version que le problème touche.
- Les étapes permettant de reproduire le problème sans accéder aux données d’autrui ni les modifier ni les exposer.
- Toute limite connue ou tout facteur d’atténuation connu.

N’effectuez pas de tests sur des systèmes ou des données sans autorisation. Évitez les actions susceptibles de perturber des services, de détruire des données, de porter atteinte à la vie privée ou de mettre des personnes en danger.

## Principes de réponse et de correction
Dans la mesure où ses capacités le permettent, IAH devrait évaluer les problèmes signalés en fonction de leur gravité et des préjudices possibles, restreindre l’accès aux signalements, éviter toute collecte inutile d’informations sur les personnes qui font un signalement, consigner ses décisions et communiquer les mesures correctives ou les autres résultats lorsque cela peut se faire sans danger.

Si une vulnérabilité grave entraîne un risque inacceptable et qu’aucune mesure d’atténuation adéquate n’est disponible, IAH doit suspendre ou restreindre la fonctionnalité concernée ou la mettre hors ligne. La divulgation publique devrait être coordonnée en tenant compte de la sécurité et ne devrait pas exposer les personnes à des préjudices supplémentaires.

## Limites actuelles
IAH en est à un stade précoce de son développement. Ses travaux actuels portent sur la documentation et la recherche. À ce jour, IAH ne dispose ni d’une équipe dédiée à la sécurité, ni d’un canal de signalement des vulnérabilités dont le suivi est assuré, ni d’un service de réponse aux incidents, ni de délais de réponse garantis. Les travaux qui exigent des mesures de protection qu’IAH ne peut assurer ou des dispositifs de réponse aux incidents qu’elle ne peut mettre en place ne doivent pas être menés. Les systèmes qui traitent des informations sensibles, assurent des fonctions essentielles à la sécurité ou à la sûreté ou présentent par ailleurs des risques élevés ne doivent pas être déployés tant que des dispositifs appropriés de sécurité et de gestion des incidents ne sont pas en place.

Consultez le [Cadre de gouvernance](GOVERNANCE.fr.md) pour connaître les exigences plus générales en matière de protection des personnes et de gestion des risques, et la [page d’accueil](README.fr.md) pour les modalités actuelles de participation.
