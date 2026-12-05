# Veille scientifique arXiv

Landing page et interface de chat pour un assistant de veille scientifique. L’utilisateur pose une question en français ou en anglais; le workflow recherche des articles sur arXiv et répond en français avec une synthèse thématique et des références vérifiables.

## Contenu du dépôt

- `index.html` : landing page et configuration du chatbot n8n.
- `style.css` : styles adaptatifs de la landing page.

Le workflow n8n n’est pas inclus dans ce dépôt. La page charge le client de chat n8n et les polices depuis des CDN; une connexion Internet est donc nécessaire.

## Prérequis

- Un navigateur récent.
- Python 3 pour lancer un serveur local, ou une extension de serveur local dans votre éditeur.
- Un workflow n8n configuré et actif pour utiliser le chatbot.

Il n’y a pas d’étape de compilation ni de dépendances npm à installer pour la landing page.

## Installation et lancement local

1. Clonez le dépôt et ouvrez son dossier :

   ```powershell
   git clone https://github.com/ayoubDevT/workflow-Arxiv-mini-projet-Yafouze-Douyry.git
   cd workflow-Arxiv-mini-projet-Yafouze-Douyry
   ```

2. Lancez un serveur HTTP local :

   ```powershell
   py -m http.server 5500
   ```

   Si la commande `py` n’est pas disponible, utilisez `python -m http.server 5500`.

3. Ouvrez [http://localhost:5500](http://localhost:5500) dans votre navigateur.

Lancer la page via un serveur HTTP plutôt qu’en ouvrant directement `index.html` permet au module JavaScript du chatbot de fonctionner correctement.

## Configuration du chatbot

Dans `index.html`, le chatbot est initialisé avec `createChat`. La propriété `webhookUrl` doit pointer vers le webhook de chat du workflow n8n actif.

La page fournie utilise le webhook hébergé du projet. Pour connecter un autre workflow, remplacez cette URL par votre propre URL de webhook. Si la page est publiée en ligne, le webhook doit être accessible depuis le navigateur des visiteurs; un webhook local ne sera pas joignable depuis une page hébergée.

Le workflow utilise des configurations de modèle différentes selon l’environnement :

- **En local : Ollama**, pour exécuter le workflow avec un modèle local.
- **Sur l’hébergement : OpenAI**, pour l’exécution du workflow hébergé.

La sélection du modèle se configure dans le workflow n8n, pas dans la landing page. Le workflow doit également disposer de son déclencheur de chat, de la mémoire conversationnelle et de l’outil de recherche arXiv. L’API de recherche arXiv est publique; l’accès au modèle OpenAI peut nécessiter la configuration d’identifiants dans n8n.

## Exemple d’utilisation

Dans le chat situé en bas à droite de la page, envoyez par exemple :

> Fais une synthèse thématique sur l’utilisation du RAG en santé. Utilise cinq articles si possible.

L’assistant prépare une recherche arXiv en anglais, récupère les articles correspondants et organise les résultats en thèmes. La réponse est conçue pour inclure une introduction, une synthèse par thème, une section « Limites et pistes », des références numérotées et la requête de recherche utilisée. Les références permettent de retrouver les articles sur arXiv et, lorsqu’ils sont disponibles, leurs PDF ou DOI.

Vous pouvez ensuite poser une question complémentaire dans la même conversation, par exemple :

> Parmi ces thèmes, lequel semble le plus étudié dans les articles trouvés ?

La mémoire du workflow conserve temporairement le contexte de la conversation afin de traiter ce suivi. Si la recherche ne retourne aucun article, l’assistant doit le signaler et suggérer d’autres mots-clés.

## Limites connues

- La recherche repose sur arXiv uniquement.
- La synthèse s’appuie sur les résumés disponibles, pas sur le texte intégral des articles.
- arXiv héberge des prépublications; les articles ne sont pas tous évalués par les pairs.
- La mémoire de conversation est temporaire et l’historique n’est pas conservé durablement.

## Sources

- [API arXiv](https://info.arxiv.org/help/api/index.html)
- [Client de chat n8n](https://www.npmjs.com/package/@n8n/chat)
