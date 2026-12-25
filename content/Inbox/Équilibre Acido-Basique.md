---
publish: true
created: 2026-12-20T17:20:10.045Z
modified: 2026-12-25T18:52:52.526Z
tags:
  - physio
  - urgence
  - acidose
  - alcalose
  - S3
  - S1
---

Pour le bon fonctionnement du corps (enzymes, cellules etc…), la quantité d’[[Acide]] et de [[Base]] du sang doivent respecter un équilibre: le sang doit rester **faiblement basique** (voir [[pH]]).
$$pH_{\text{sang}} = 7,40 \pm 0,02$$
> [!info]- Rappel: pH, Acide et Base
> - Le pH est le logarithme inverse de la concentration en ion $H^+$ (donc ion **oxonium** $H_3O^+$ dans l’eau) d’une solution: $pH = -\log{[H_3O^+]}$
> - Un **acide** est une molécule capable de **céder** un/plusieurs **protons**, donc un ion 𝐻+:
> 	L’**Acide Carbonique** ($H_2CO_3$) est un acide: $H_2CO_3 \rightleftharpoons HCO^-_3 + H^+$
> - Une **base** est une molécule capable d’**accepter** un/plusieurs **proton**, donc un ion 𝐻+:
> 	 	L’ion **Bicarbonate** ($HCO^-_3$) est une base: $HCO^-_3 + H^+ \rightleftharpoons H_2CO_3$

Le $pH$ sanguin dépend de la **charge acide** de l’organisme: elle peut être **apportée** (alimentaire) ou **produite** (métabolique).
# I. Production Acide
Dans l’organisme, la **production physiologique d’acides** résulte en majorité du catabolisme cellulaire (**déchets métaboliques**):
1. **Acide Carbonique** ($H_2CO_3$), le déchet du métabolisme **aérobie** (respiration cellulaire)
2. Acides **organiques**, principalement l’**acide lactique**, déchet du métabolisme **anaérobie** (cellule sans mitochondrie comme les GR, effort anaérobique, etc…), métabolisé par le foie
3. Acides **minéraux**, produits par le **catabolisme protidique** (acide sulfurique, phosphorique etc…), non métabolisés, éliminés par le rein.
## Acide Carbonique
L’acide carbonique ($H_2CO_3$) est le **principal acide** produit par l’organisme.
Il permet le rejet du $CO_2$ (résidu du métabolisme aérobie, ex: combustion des glucides, lipides etc…) dans les poumons:
1. Dans les **tissus**, le $CO_2$ produit par les mitochondries diffuse dans le sang et entre dans les **globules rouges**, où il se lie à l’eau pour former l’**acide carbonique**: $H_2O + CO_2 \rightleftharpoons H_2CO_3$
2. Il se **dissocie immédiatement** en ion **bicarbonate** et en **proton** : $H_2CO_3 \rightleftharpoons HCO_3^- + H^+$.
3. Le **bicarbonate** passe ensuite dans le **plasma** pour être transporté (tandis que le **proton** est tamponné par l'**hémoglobine**).
4. Dans les **capillaires pulmonaires**, l’ion bicarbonate redevient acide carbonique, qui relâche le $CO_2$ (expiré par les alvéoles) et de l’eau.
$$H_2O + CO_2 \rightleftharpoons H_2CO_3 \rightleftharpoons HCO_3^- + H^+$$
La production de $H_2CO_3$ est proportionnelle à celle du $CO_2$, ainsi on a:  $[H_2CO_3] = 0,03 \cdot PaCO_2$

> [!info]- Rappel: Loi d’Henderson-Hasselbalch
> $[A^-]\cdot[H^+] = K_a\cdot[AH]$
> Avec $K_a$: Constante de dissociation du couple Acide/Base
>
>On developpe:
> $\Leftrightarrow [H^+] = K_a \cdot \frac{[AH]}{[A^-]}$
> $\Leftrightarrow -\log{[H^+]} = -\log{K_a} +\log{\frac{[A^-]}{[AH]}}$
> 
> Par convention, $-\log{[H^+]}=pH$ et $-\log{K_a}=pK_a$, on a donc:
> $\implies pH = pK_a +\log{\frac{[A^-]}{[AH]}}$

En considérant le couple $[H_2CO_3]/[HCO_3^-]$ (cf. [[pH|Couple Acide/Base]]), on a, dans le plasma (selon la loi d’Henderson-Hasselbach **à apprendre++**):
$$pH = 6,1 +\log{\frac{[HCO_3^-]}{0,03 \cdot PaCO_2}}$$
À l’état normal, on a:
- $[HCO_3^-]_{\text{plasma}} = 20 \pm 2\ mmol/L$
- $PaCO_2 = 40 \pm 2\ mmHg/L$

$\implies pH_{\text{plasma}} = 7,40 \pm 0,02$
>**Remarque**: le $pH_{intracellulaire} \approx 7$, il est plus bas puisque c’est la cellule qui produit l’acide.

Le $pH$ varie dans des limites très étroites malgré la production quotidienne importante et continue d’acides: il est donc **régulé** par des **mécanismes compensateurs**.
# II. Régulation
L’équilibre acido-basique est régulé par **4 systèmes**:
- Les **tampons**: neutralisent les acides dans le plasma **instantanément**
- Les **poumons**: éliminent le $CO_2$ en quelque **minutes**
- Les **reins**: éliminent les $H+$ en ammonium et regénère/réabsorbe le bicarbonate en **24 à 48h**
- Le **foie**: ammoniogenèse, uréogenèse, métabolisme du lactate
## 1. Tampons
Les tampons sont des molécules capables de **limiter les variations** du $pH$ induites par une charge acide ou basique.

Ils fonctionnent comme des « **éponges à protons** » qui captent les ions $H^+$ en excès ou en libèrent lorsqu'ils manquent: ils transforme un acide/base forte en une espèce **plus neutre**.

Le système tampon intervient **immédiatement** dans le **sang**, bien avant la régulation pulmonaire ou rénale.
Le **principal tampon** de l’organisme est le système **bicarbonate**, le couple $H_2CO_3/HCO_3^-$:
$$H_2O + CO_2 \rightleftharpoons H_2CO_3 \rightleftharpoons HCO_3^- + H^+$$
En cas d’**excès** de **charge acide** (ex: lactate en effort), soit $pH \searrow$ :
1. L’acide libère une grande quantité d'ions $H^+$ libres dans le sang, ce qui menace de faire chuter le $pH$.
2. Les ions **bicarbonates** ($HCO_3^-$) captent immédiatement les $H^+$ pour former de l'**acide carbonique** ($H_2CO_3$).
3. L'acide carbonique se dissocie en $CO_2$ (expiré par les **poumons**) et en eau ($H_2O$).
$\implies$ **Déviation** de la réaction **à gauche** avec élimination pulmonaire du $CO_2$.

En cas d’**excès** de **charge basique** (ex: perte d’acides en vomissements), soit $pH \nearrow$ :
1. La concentration en ions $H^+$ libres diminue, ce qui menace de faire monter le $pH$.
2. L'**acide carbonique** ($H_2CO_3$) se dissocie et libère des $H^+$ et des ions **bicarbonates** ($HCO_3^-$).
$\implies$ **Déviation** de la réaction **à droite** avec élimination de $HCO_3^-$ par le rein.

Le tampon bicarbonate est un système **ouvert**, puisque le $CO_2$ et le bicarbonate **quittent l’organisme**.
## 2. Poumons
Les poumons permettent l’**élimination** du $CO_2$: la partie acide du tampon $H_2CO_3/HCO_3^-$.
C’est un système de régulation **rapide**, il agit quelque **minutes** après la variation.

Il met en jeu les **chémorécepteurs** sensibles au variations du $pH$ situés au niveau de l’**aorte**, des **carotides** et du **IVème ventricule**.

> [!info]- Rappel: Ventilation Alvéolaire
> Seul le **débit** (ou ventilation) **alvéolaire** (= portion du volume d’air courant qui atteint les alvéoles) **participe** aux échanges gazeux.
> ![[Ressources/Attachements/Pasted image 20261225172907.png|500]]
> Selon la **loi des gaz alvéolaires** (à apprendre), on a:
> $$P_ACO_2 \approx P_aCO_2 = V_{CO_2}/V_A$$
> $P_ACO_2$ : Pression **alvéolaire** en $CO_2$
> $P_aCO_2$ : Pression **artérielle** en $CO_2$ (normal: $35-45\ mmHg$)
> $V_{CO_2}$ : Production de $CO_2/min$
> $V_A$ : Ventilation (ou débit) alvéolaire
> 
> $\implies$ La $P_aCO_2$ est inversement proportionnelle à la $V_A$:
> - **Hypoventilation alvéolaire** $= P_aCO_2 \nearrow =$ **Hypercapnie** ($>45\ mmHg$)
> - **Hyperventilation alvéolaire** $= P_aCO_2 \searrow =$ **Hypocapnie** ($<35\ mmHg$)

En cas d’**excès** de **charge acide**, on aura un $pH \searrow$ avec une surproduction de $CO_2$.
La baisse du $pH$ est détectée par les **chémorécepteurs** qui vont **stimuler** les centres nerveux de la ventilation, entrainant une **hyperventilation alvéolaire** pour éliminer le $CO_2$.
$\implies$**Polypnée d’acidose**, c’est un respiration ample et rapide (frq normale $\approx 15 \text{ cycles}/min$)

En cas de **baisse** de **charge acide**, on aura un $pH \nearrow$ avec une baisse de production de $CO_2$.
L’augmentation du $pH$ est détectée par les **chémorécepteurs** qui vont **inhiber** les centres nerveux de la ventilation, entrainant une **hypoventilation alvéolaire** pour “retenir” le $CO_2$.

>**NB**: Seul la ventilation **alvéolaire** augmente l‘élimination du $CO_2$!
## 3. Reins
Le rein permet la **réabsorption** du **bicarbonate** ($HCO_3^-$) dans le sang, et son **élimination** dans les urines.
C’est un système de régulation **retardée**, il agit dans les **24 à 48h** après la variation.

En cas d’**excès** de **charge acide**, on aura un $pH \searrow$ avec une consommation du $HCO_3^-$.
$\implies$Le rein **réabsorbe** et **régénère** le $HCO_3^-$, et secrète des protons dans l’urine sous forme d’ammonium ($NH_4^+$) par **ammoniogenèse** : donc excrète une urine acide.

En cas de **baisse** de **charge acide**, on aura un $pH \nearrow$ avec une augmentation relative du $HCO_3^-$.
$\implies$Le rein laisse échapper une partie du $HCO_3^-$ dans les urines produisant une urine alcaline.
## 4. Foie
Le foie intervient dans la régulation à travers **2 systèmes**:
- **Uréogenèse**: le foie transforme l’**ammonium** ($NH_4^+$) neurotoxique en **urée** ($CO(NH_2)_2$) en **consommant** des **bicarbonates**
	$\implies$En cas d’excès de **charge acide**, on aura un $pH \nearrow$ et l’**uréogenèse (-)**
- **Ammoniogenèse**: c’est le **catabolisme** du glutamate (A.A) qui aboutit à la formation d’**ammonium** ($NH_4^+$) et de **bicarbonate**
- Métabolisme des **acides organiques**: le foie métabolise/recycle le **lactate** (du métabolisme anaérobie) en glucose
# III. Anomalies
Les modifications du $pH$ **altèrent** l’activité **métabolique** cellulaire.
Certains systèmes sont plus sensibles à ces perturbations que d’autres: **cardiocirculatoire**, **neuromusculaire** et **digestif** (acidose = $\searrow$ contractilité cardiaque et musculaire, nausées, vomissements, etc…).

Les **troubles** de l’équilibre acido-basique sont des anomalies secondaires à une **modification de la charge acide**:
- **Acidose** = **excès** de charge acide et donc le $pH\searrow$ 
- **Alcalose** = **perte** de charge acide et donc le $pH \nearrow$

> [!warning] Point Clinique
> Cliniquement, on évalue l’équilibre acido-basique par les **3** valeurs du **$pH$**, de la **$P_aCO_2$** et des **bicarbonates ($HCO_3^-$)**. 
> $\implies$ Un $pH \searrow$ ($< 7,38$) est une **acidémie** $\neq$ **acidose** ! 
> 
> _(l'acidose est le processus qui tend à faire baisser le pH ; elle peut exister même avec un pH normal, on parle d’acidose compensée)._

On peut classer les anomalies ou perturbations en **3 types**:
- Elementaires
- Mixtes
- Complexe

## Perturbation Elementaires
- **perturbation elementaire**: anomalie initialle ne vient pas du pH mais **depend des variation de bicarbonate et de $PaCO_2$**
- perturbation equilibre acide base, augmentation des deux donc pH normal
- bicarbonate modifié = troubles élementaire **métabolique** (ex: acidose/alcalose métabolique)
- $PaCO_2$ modifié = troubles élementaires **respiratoire** (ex: acidose/alcalose respiratoire)
- $\implies$ pH normal il peut quand même avoir alcalose et acidose!
- **alcalose** = augmentation de bicar $\neq$ augm pH, c’est un effet secondaire (devient alcalose métabolique associé à une alcalémie)
- **alcalémie** = augmentation de $pH$; **acidémie** = …

|          | $HCO_3^-$   | $PaCO_2$     |       |
| -------- | ----------- | ------------ | ----- |
| Acidose  | $\searrow$  | $\nearrow$   | Mixte |
| Alcalose | $\nearrow$  | $\searrow$   | Mixte |
|          | Métabolique | Respiratoire |       |
$HCO_3^-$ et $PaCO_2$ normaux = Pas de perturbation acido basique
## P. mixte
- Acidose mixte = acidose métabolique + respiratoire
- idem pour alcalose mixte
## P. complexe
- Alcalose métabolique + alcidose respiratoire (et vice-versa)

- exploré par gazométrie artérielle pour avoir gaz du sang = donne pH, bicar, $PaCO_2$, oxygènation du sang, $PaO_2$
- on pique A radiale (plus superf que ulnaire)
# Cas Cliniques
- voir diapo pour déscription
- acidose métabolique avec acidémie
- hypercapnie donc acidose respiratoire 
$\implies$ acidose mixte
# Récapitulatif
- voir diapo
- Dans l’acidose métabolique, la baisse du $PaCO_2$ est secondaire pour compenser la baisse du bicarbonate (hyperventilation)
- les autres facteurs suivent le principal par les phénomène de compensation


#  Trou Anionique
Trou anionique = 16 +/- 2 = anion qui manquent → permet de connaitre les mécanismes (pas la cause): excès d’H+ ou déficit bicar
Calcul voir diapo
Albumine = anion = non dosé à l’ionnograme sanguin (on demande donc en plus une protéinémie)
$\implies$ TA reflete qt anion non mesuré, et donc pour albumine et phosphate normal, TA reflete qt acides non mesuré
$$TA = [\text{anion non mesuré}] - [\text{cation non mesuré}]$$
Voir diapo pour calcul detaillé 
Acidose métabolique, TA élevée = excès d’acide → mecanisme $\neq$ perte bicarbonate
