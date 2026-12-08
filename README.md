# Chaîne de transmission numérique BPSK / QPSK / 8-PSK sur canal AWGN

Modélisation sous **MATLAB / Simulink** d'une chaîne de transmission numérique en bande de base, et comparaison des performances des modulations **BPSK, QPSK et 8-PSK** en présence de bruit blanc gaussien additif (AWGN).

Mini-projet du Master Microélectronique & Radiofréquence, Faculté des Sciences de Tétouan (2025/2026), réalisé en équipe de trois : **Hajar Hamdoun**, El Mostapha Aalalay et Abdelmounaim El Aoumi, sous l'encadrement du Pr. Soufian El Adraoui. La conception des modèles, les simulations et l'analyse des résultats ont été réparties entre les trois membres.

**Outils :** MATLAB / Simulink R2025b · Communications Toolbox

## Objectifs

- Comprendre la structure d'une chaîne de transmission numérique.
- L'implémenter sous Simulink pour trois modulations de phase.
- Mesurer le taux d'erreur en fonction de Eb/N0 et le comparer à la théorie.
- Observer l'effet du bruit sur les diagrammes de constellation.

## Structure de la chaîne

![Structure de la chaîne](figures/structure_chaine.jpg)

**Source binaire** (Random Integer Generator) → **modulateur M-PSK** (codage de Gray) → **canal AWGN** → **démodulateur M-PSK** → **calcul du taux d'erreur** (Error Rate Calculation), avec diagramme de constellation et analyseur de spectre.

| Modulation | M | Bits/symbole | Phase initiale |
|---|---|---|---|
| BPSK | 2 | 1 | 0 |
| QPSK | 4 | 2 | π/4 |
| 8-PSK | 8 | 3 | π/8 |

<p align="center"><img src="figures/simulink_qpsk.png" width="75%"></p>

## Méthodologie de simulation

- 10 000 symboles par trame, durée de simulation de 30 trames (3 × 10⁵ échantillons)
- Eb/N0 variant de 0 à 10 dB par pas de 1 dB
- Taux d'erreur enregistré dans le workspace puis tracé en échelle logarithmique avec la courbe théorique
- Constellations relevées à 0, 5 et 10 dB

## Résultats

### Taux d'erreur en fonction de Eb/N0

<p align="center">
  <img src="figures/ber_bpsk.png" width="32%">
  <img src="figures/ber_qpsk.png" width="32%">
  <img src="figures/ber_8psk.png" width="32%">
</p>

<p align="center"><img src="figures/ber_comparaison.png" width="60%"></p>

- **BPSK** : la simulation suit la courbe théorique Q(√(2Eb/N0)) ; à 6 dB, BER ≈ 2,4 × 10⁻³.
- **QPSK** : transmet 2 bits par symbole, donc le double du débit, avec en théorie la même probabilité d'erreur par bit que la BPSK.
- **8-PSK** : les symboles sont plus rapprochés (45° d'écart), ce qui la rend nettement plus sensible au bruit.

### Constellations

![Constellations à 0, 5 et 10 dB](figures/constellations.jpg)

À 0 dB les symboles sont indiscernables ; à 10 dB les nuages sont bien séparés pour les trois modulations, mais restent plus proches en 8-PSK.

## Conclusion

| Modulation | Bits/symbole | Débit | Robustesse au bruit |
|---|---|---|---|
| BPSK | 1 | Faible | Très forte |
| QPSK | 2 | Moyen | Forte |
| 8-PSK | 3 | Élevé | Faible |

Lorsque l'ordre de modulation augmente, la distance minimale entre symboles diminue et la probabilité d'erreur augmente : c'est le compromis débit / robustesse.

## Analyse a posteriori

En reprenant le projet après sa réalisation, l'écart entre simulation et théorie observé pour la QPSK et la 8-PSK a pu être expliqué : le modulateur et le démodulateur travaillent sur des **entiers** (symboles), donc le bloc *Error Rate Calculation* compte les **erreurs de symbole** (SER) et non les erreurs de bit (BER). Avec le codage de Gray, une erreur de symbole n'affecte le plus souvent qu'un seul bit, d'où BER ≈ SER / k. C'est pourquoi seule la BPSK (k = 1) coïncide avec la théorie.

Vérification sur la QPSK : avec p = Q(√(2Eb/N0)), le SER théorique vaut 1 − (1 − p)². À 0 dB, il donne 0,151 et à 5 dB 0,0119, ce qui correspond aux valeurs simulées (≈ 0,15 et ≈ 0,012).

**Correction à apporter (non réalisée) :** insérer des blocs *Integer to Bit Converter* après la source et après le démodulateur, ou passer le modulateur et le démodulateur en entrée/sortie binaire, puis relancer les simulations pour obtenir le BER réel.

## Contenu du dépôt

```
├── simulink/   Modèles Simulink : BPSK_AWGN.slx, QPSK_AWGN.slx, 8PSK_AWGN.slx
├── docs/       Présentation du projet (PDF)
└── figures/    Schémas, courbes de taux d'erreur et constellations
```

Ouvrir un modèle dans MATLAB R2025b ou plus récent (Communications Toolbox requise), puis lancer la simulation.

## Auteure

**Hajar Hamdoun** — Master Microélectronique & Radiofréquence
[LinkedIn](https://linkedin.com/in/hajar-hamdoun) · hamdounhajar1@gmail.com
