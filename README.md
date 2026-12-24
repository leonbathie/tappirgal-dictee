# Dictée en pulaar de Tappirgal

Le clavier **Tappirgal Pulaar** pour Android écrit le pulaar du Fuuta Tooro pendant que vous parlez. Tout se passe dans le téléphone, sans connexion, et la voix n'en sort pas.

Ce dépôt garde le fichier qui sait le pulaar. Le clavier le télécharge une seule fois, la première fois que vous touchez le micro et que vous acceptez. Il n'y a rien à installer d'ici.

| Dans `dictee-1.zip` | Ce que c'est |
|---|---|
| `petit.onnx` | le modèle : le son entre, les lettres sortent |
| `mots.bin` | les mots, et ceux qui se suivent d'ordinaire |
| `symboles.txt` | les 34 symboles que rend le modèle |

La dictée se trompe encore, surtout quand plusieurs personnes parlent en même temps ou quand il y a beaucoup d'écho.

## Ce que le modèle doit aux autres

| Source | Ce qu'elle a donné | Licence |
|---|---|---|
| Omnilingual ASR, Meta (`omniASR-CTC-1B`) | le modèle de départ, réduit et réentraîné pour le pulaar | Apache-2.0 |
| Omnilingual ASR Corpus, Meta | la voix et les textes d'une personne | CC-BY-4.0 |
| Kallaama (Gauthier, Ndiaye, Guissé, 2024) | des voix de radio et d'entretiens ; aucun de ses textes | CC-BY-4.0 |
| ARPRIM Saggitorde, Mauritanie | des textes, pour la liste de mots | CC-BY-4.0 |

Le modèle a aussi appris sur des enregistrements relus par des experts, et sur des voix de podcasts, de leçons, de séries et de contes en pulaar du Fuuta Tooro, confiées avec l'accord de ceux qui les diffusent. Aucun de ces enregistrements n'est publié.

Le texte de la licence Apache-2.0 est dans [LICENCE-Apache-2.0.txt](LICENCE-Apache-2.0.txt). CC-BY-4.0 : <https://creativecommons.org/licenses/by/4.0/deed.fr>.

## In English

This repository hosts the file that lets the **Tappirgal Pulaar** keyboard for Android write Fuuta Tooro Pulaar as you speak. Recognition runs on the phone, without a connection, and the voice never leaves it. The keyboard downloads the file once, when you first use the microphone and accept. The table above credits the open sources used; the starting model, Meta's `omniASR-CTC-1B` (Apache-2.0), was made smaller and retrained for Pulaar.
