# Pimp My Font

Appli web pour fabriquer sa propre police (.ttf) à partir de lettres dessinées à la main.

- Version 0.7.0 : parcours simplifié (en-tête et menu sur une ligne sur téléphone, choix de départ visibles sans défiler, menu à 4 étapes aux libellés clairs), écran final centré sur la police (.ttf) avec l’aide à l’installation juste dessous, compteurs par groupe de lettres et repère « l’essentiel » (a–z, A–Z, 0–9), invitation au compte seulement après une première police, marges de sécurité pour écrans à encoche.
- Version 0.6.1 : corrections du contrôle qualité (avertissement clair sur le mot de passe oublié, mot de passe effacé de la mémoire après ouverture de la clé, contraste du badge, crédits de config.js).
- Version 0.6.0 : **compte facultatif et synchronisation** ordinateur ↔ téléphone (pseudo + mot de passe, polices chiffrées de bout en bout dans le navigateur, code de récupération), bouton « Rechercher les mises à jour » et recherche automatique chaque jour, capitales accentuées (À, É, Ô…) mises à l’échelle pour que l’accent reste dans le cadre.
- Version 0.5.6 : parcours en 4 étapes numérotées (barre de navigation + message d’étape + bouton « étape suivante »), chaque choix d’accueil crée une NOUVELLE police (papier ou numérique), lettres étroites aérées (I, i, l, 1), épaisseur du feutre estimée à l’import papier et reprise par le stylo, écriture attachée détectée.
- Version 0.5.5 : la lettre fantôme est réduite pour les capitales accentuées et les cédilles, afin de rester dans le carré.
- Version 0.5.4 : lettre fantôme (Helvetica du PDF, orange très clair, option) dans chaque carré, quadrillage plus dense, points début/fin placés à côté de la lettre fantôme (largeur propre à chaque lettre) ; une fiche vierge ne produit aucune lettre à l’import (testé).
- Version 0.5.3 : repères de la fiche en orange vif (comme le logo ; seul le noir est lu), petite flèche sous le caractère modèle (la case à remplir est à sa droite), option « Écriture attachée : largeur propre à chaque lettre » (traits d’attache coupés à la même longueur).
- Version 0.5.2 : les 4 points début/fin de la fiche sont reculés de 7 mm par rapport aux bords du carré (test sur 4 pages écrites en attaché : liaisons plus courtes et plus naturelles).
- Version 0.5.1 : fiche A4 refaite (repères bleus bien visibles, grands caractères à copier, 4 points début/fin pour l’écriture attachée, vrai logo et lien en pied de page, fiche noir et blanc en secours) ; lecture « noir seulement » (bleu, rouge et gris clair ignorés, lumière chaude ou sombre corrigée) ; lettres qui dépassent signalées ⚠ ; approche négative pour l’écriture attachée.
- Version 0.5.0 : **version papier** (fiche A4 en PDF, import d’une photo ou d’un scan avec redressement automatique, découpage des cases, repassage précis), 129 caractères dont les accents, choix « numérique / papier » à l’accueil.
- Version 0.4.1 : l’appli s’appelle désormais Pimp My Font (tes polices déjà enregistrées sont conservées).
- Version 0.4.0 : habillage rétro 70’s (jaune, orange), logo original, trois modes de tracé (appuyer et glisser, **maintenir Entrée**, sans clic), indicateur « stylo levé / tu traces », correctif du tracé au stylet.
- Version 0.3.0 : installation sur l’écran d’accueil (manifest, service worker, hors ligne).
- Version 0.2.0 : atelier avec repères pointillés et lettre fantôme, stabilisation, versions par lettre, lissage, recadrage automatique, export .ttf, historique, corbeille, aperçu.
- Sans compte, tout reste sur l’appareil. Avec un compte (facultatif), les polices sont chiffrées dans le navigateur avant l’envoi ; aucun traceur. Fichier `config.js` : adresse du projet Supabase et clé publiable (publique par conception).
- À venir : alternance des versions dans une seule police.

Conçu par Tom Rougeaud, avec l’aide de l’IA (Claude Sonnet 5.5, Anthropic).
Licence de l’appli : CC BY-NC 4.0. Polices intégrées : voir LICENCES-POLICES.txt (SIL OFL 1.1).
