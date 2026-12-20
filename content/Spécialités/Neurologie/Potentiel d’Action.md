---
publish: true
aliases:
  - PA
created: 2026-10-18T18:04:39.758Z
modified: 2026-11-25T17:20:45.764Z
tags:
  - neuro
  - physio
  - S3
  - S2
---

L’[[Influx Nerveux]] est un signal/activité électrochimique transmise le long de l’[[Neurone|axone]] (fibre nerveuse). Il est formé par la succession de **plusieurs potentiels d’actions (PA)** à une fréquence.
# Caractéristiques
- Loi du **tout ou rien**: “Pas de bras pas de chocolat”
	→ Le PA n’apparaît que si le stimulus **dépasse** le seuil critique ($- 50mV$)
	→ Le stimulus est de faible intensité ou il est **liminaire** (efficace)
	→ Si le stimulus est efficace la réponse est **toujours maximale** ($40mV$) et l’**amplitude constante** (pour un même neurone)
	
- Le PA se **propage**: de la zone gâchette à la terminaison axonale.
	→ Trajet **unidirectionnel antérograde**
	→ L’amplitude est constante quelque soit le trajet = **sans décrément**
- Périodes **réfractaires**: période d’inexcitabilité

# Mécanisme
## I. Mise en place
![[Ressources/Attachements/Pasted image 20261020195651.png|583]]
Réception d’un ou plusieurs [[Potentiel Post Synaptique]] des différentes [[Neurone|synapses]]. Par sommation des différents PPS on aura soit:
- **Naissance** du PA (activation): si PPS**E** $\gt$ PPS**I** **et** le résultat **dépasse** le seuil critique = dépolarisation **efficace**
- **Pas de PA**: si PPS**I** $\gt$ PPS**E** **ou** si PPS**E** $\gt$ PPS**I** mais que la dépolarisation est **inefficace**.
*(voir fiche PPS)*
## II. Propagation
![[Ressources/Attachements/potentiel_action.jpg|558]]
Le neurone déclenche le **PA** en 4 étapes:
1. **Dépolarisation**: ouverture des canaux $Na^+$ Voltage dépendants
	→ Entrée massive, brutale de $Na^+$ en IC = **inversion** de la polarité.
	→ Au **pic** du PA, l’inactivation des canaux $Na^+$ est maximale.
	→ MIC (+) et MEC (-)
2. **Repolarisation**: Inactivation graduelle des canaux $Na^+$ et ouverture des canaux $K^+$ voltage dépendants
	→ Sortie de $K^+$ = baisse du potentiel membranaire
	→ MIC progressivement (-)
3. **Hyperpolarisation**: Fermeture lente des canaux $K^+$
	→ Le $K^+$ continue à sortir et le PM continue de baisser en dessous du PR
	→ MIC très (-) et MEC (+)
4. Retour au potentiel de repos (**PR**):
	Assuré par la **fermeture complète** des canaux $K+$ Voltage dépendants et la conductance de fuite du potassium (leaky channels)
	→ MIC (-) et MEC (+)
## III. Périodes réfractaires
![[Ressources/Attachements/Pasted image 20261018231912.png|552]]
Les **périodes réfractaires** sont les périodes ou l’excitabilité de la membrane neuronale baisse ou est perdue. Ils dépendent de l’état des canaux ioniques:
1. Période réfractaire **Absolue** ($\lt 1ms$): Le neurone est complétement **inexcitable**
	En fin de dépolarisation, l’inactivation des canaux $Na^+$ est maximale, et les canaux $K^+$ s’ouvrent progressivement.
	$\implies$L’excitation est impossible
2. Période réfractaire **Relative** ($5-10ms$): **Partiellement** excitable
	En PRR, Les canaux $K+$ s’inactivent progressivement, et le seuil est plus élevé.
	$\implies$Le neurone peut être restimulé **SI** le deuxième stimulus est plus intense que le premier.

Le rôle des périodes réfractaires est de garantir une propargation **unidirectionnelle antérograde**:
Sur un axone [[Myéline|myélinisé]], les canaux ionique voltage dépendant (K+, Na+) sont concentrés dans les nœuds de Ranvier. Pendant que le 1er NR se dépolarise, la ZG subit déjà les autres phases.
$\implies$ 2 zones successives ne sont **pas au même PM**, et crée entre eux un **dipôle local**.
- Si le nœud précèdent est en PR absolue, alors il est **inexcitable** et l’onde de dépolarisation ne peut pas revenir en arrière.
- Si il est en PR relative, le stimules doit être plus intense, hors l’amplitude du PA est **constante**.

> [!info] Intensité du stimulus
> Quand on touche une partie du corps, on peut percevoir les différence de pressions du touché. C’est possible car la différence se traduit par un stimulus d’**intensité différente**. L’intensité est codée dans le cortex pariétal et dans la zone gâchette, elle dépend du nombre (et donc de la **fréquence**) des PA.
> Idem pour la voie motrice, où la **force de contraction** dépend de la fréquence des PA.
> NB: Un stimulus intense ne cause pas un plus “grand” PA, puisque l’amplitude est constante.