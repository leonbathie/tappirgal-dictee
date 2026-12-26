# La dictée de Tappirgal Pulaar et du Clavier Joola

Ces deux claviers pour Android écrivent ce que vous dites, en pulaar du Fuuta Tooro ou en joola. Tout se passe dans le téléphone, sans connexion, et la voix n'en sort pas.

Ce dépôt garde les fichiers dont ils se servent pour cela. Le clavier télécharge le sien une seule fois, la première fois que vous touchez le micro et que vous acceptez. Il n'y a rien à installer d'ici : depuis le 26 décembre 2026, ces fichiers sont chiffrés, et seuls les claviers les ouvrent.

| Fichier | Clavier |
|---|---|
| `dictee-pulaar-1.bin` | Tappirgal Pulaar, à partir de la version 2.14.2 |
| `dictee-joola-1.bin` | Clavier Joola, à partir de la version 1.2.0 |

La dictée se trompe encore, surtout quand plusieurs personnes parlent en même temps ou quand il y a beaucoup d'écho.

## Ce que les modèles doivent aux autres

Le pulaar :

| Source | Ce qu'elle a donné | Licence |
|---|---|---|
| Omnilingual ASR, Meta (`omniASR-CTC-1B`) | le modèle de départ, réduit et réentraîné pour le pulaar | Apache-2.0 |
| Omnilingual ASR Corpus, Meta | la voix et les textes d'une personne | CC-BY-4.0 |
| Kallaama (Gauthier, Ndiaye, Guissé, 2024) | des voix de radio et d'entretiens ; aucun de ses textes | CC-BY-4.0 |
| ARPRIM Saggitorde, Mauritanie | des textes, pour la liste de mots | CC-BY-4.0 |

Le modèle a aussi appris sur des enregistrements relus par des experts, et sur des voix de podcasts, de leçons, de séries et de contes en pulaar du Fuuta Tooro, confiées avec l'accord de ceux qui les diffusent.

Le joola :

| Source | Ce qu'elle a donné | Licence |
|---|---|---|
| Omnilingual ASR, Meta (`omniASR-CTC-1B`, version 2) | le modèle de départ, réduit et réentraîné pour le joola | Apache-2.0 |

Aucun enregistrement n'est publié ici.

Le texte de la licence Apache-2.0 est dans [LICENCE-Apache-2.0.txt](LICENCE-Apache-2.0.txt). CC-BY-4.0 : <https://creativecommons.org/licenses/by/4.0/deed.fr>.

## In English

This repository hosts the files that let two Android keyboards, **Tappirgal Pulaar** and **Clavier Joola**, write Fuuta Tooro Pulaar and Joola as you speak. Recognition runs on the phone, without a connection, and the voice never leaves it. The keyboard downloads its file once, when you first use the microphone and accept. Since 26 December 2026 these files are encrypted, and only the keyboards can open them. The tables above credit the open sources used; both starting models, Meta's `omniASR-CTC-1B` (Apache-2.0), were made smaller and retrained.
