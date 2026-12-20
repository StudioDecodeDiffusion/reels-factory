# Règles actives (1 page — remplace la lecture de NUIT.md et CERVEAU.md ; mis à jour le 25/10)

**Faits** : exacts et sourcés ; en cas de doute, on retire le chiffre. Aucune fausse citation, aucune accusation non prouvée,
aucun appel à la violence, aucun deepfake ni visage réel généré ou dessiné ; images de presse et extraits YouTube du sujet autorisés (propriétaire, 27/10 : sans crédit, jamais Wikipédia ni hors sujet). Personnages originaux.
**Aucune mention d'IA** (vidéo, miniature, légende) ; seul le crédit de licence des voix reste en fin de légende.

**Ton par compte** : voir « Compte » dans le dossier (actu = acerbe anti-pouvoir ; éco = neutre et pédagogique ;
QSE = expert, référence exacte de la norme ou de l'article ; science = « comment ça marche » + comparatifs ; fun = décalé).
**Aiguillage** : la demande du propriétaire décide du compte et de la plateforme (`agents/REPARTITION.md` si doute).

**Format** : au moins 55 s (plus long n'est pas un défaut ; le plafond technique est 110 s), 12-15 scènes de 3-4 s, dialogue 160-170 mots, voix rapide sans blanc ; une révélation toutes les ~10 s.
Actu 14 h = vidéo phare (contraste pouvoir/gens, question fermée finale) ; autres créneaux = vidéos d'info.
**Accroche** : la thèse critique à l'écran et dans la voix dès la 1re seconde = `titre_miniature` (≤ 8 mots), `mots_choc`
(1-3 mots), `surtitre_miniature` (qui · quand) dans `4_concept.json`.
**Visuel** : style pixeldoc, scènes pd_* (pd_objet, pd_flux, pd_chiffre, pd_versus, pd_jauge, pd_tampon), au moins un
mécanisme animé, titres et étiquettes courts (rien ne doit déborder), variété ≠ dernière vidéo (accroche, fonctionnement,
musique, voix, palette).
**Légende** : 1re ligne accroche + chiffre ; contexte en 2 phrases ; question 👇 ; partage ciblé 📤 ; « Sources : X, Y » ;
4-5 hashtags précis (1 large, 2 entités, 1 d'actu, + hashtag du compte), jamais #viral #fyp.

**Fichiers produits** : 4_concept.json → 5_scenario.json + 6_da.json → 9_precritique.json (go) → 7_spec.json
(`tool spec <ID>` l'assemble, l'agent 8 corrige) → video.mp4, apercu.png → 9_critique.json (publiable) → `tool drop`.

**Rendu de référence (validé par le propriétaire le 04/11, tous les comptes)** : photos réelles du sujet en fond sur ≥ 6 scènes sur 14 (`fond_photo` = URL du dossier, `fond_photo_requete` = recherche précise ; au rendu GitHub cherche sur Bing puis DuckDuckGo, sans Wikipédia ni banque d'images, sans crédit), scènes animées pd_* en alternance, titres adaptés, sous-titres sur bandeau, musique dynamique.

**Croissance decodeactu (20/12/2026) — seul compte actif, 2 vidéos/jour (08:00 et 18:30)** : le constat chiffré est 0 partage sur 55 vidéos, 61 % des vues en J0 et tout joué en 24 h.
- *Sujet* : prendre l'info la plus chaude et la plus partagée du jour (Europe, monde, jeux vidéo, société, économie, fun) ; alterner les rubriques ; le créneau 18:30 = l'actu du jour, le 08:00 = l'info de la nuit ou l'explication d'un sujet qui buzze. Une actu qui touche des millions de gens (cas du record à 1 156 vues) bat toute analyse de fond.
- *Partage* : le plan final propose UN geste unique, ex. « Envoie ça à celui qui… » ou « Dis-moi en commentaire : A ou B ? » ; la légende ouvre par une question tranchée (prise de position, pas de réponse oui/non fade) et se termine par « 📤 Envoie-la à… ».
- *Boucle* : la dernière phrase relance la première (le revisionnage compte dans la portée).
- *Accroche* : image, chiffre ou affirmation choc dans les 1,5 premières secondes, pas de logo ni d'intro ; le texte de la miniature (cover) tient en 5 mots max.
- *Légende* : 1re ligne = mots-clés du sujet (Instagram est aussi un moteur de recherche) ; 3 à 5 hashtags précis (sujet + 1 large comme #actu) ; jamais plus.
- *Commentaires* : l'agent 9 répond à chaque commentaire dans l'heure et propose une réponse qui relance la discussion (les réponses comptent comme interactions).
