# Mercedes-Benz Citaro C2G BHNS/BHNS NGT - Palme d'Or

Sur ce document, vous trouverez toutes les informations nécessaires pour le bon fonctionnement du mod.

## Table des matières

- [Mercedes-Benz Citaro C2G BHNS/BHNS NGT - Palme d'Or](#mercedes-benz-citaro-c2g-bhnsbhns-ngt---palme-dor)
  - [Table des matières](#table-des-matières)
- [1. Introduction](#1-introduction)
  - [Les nouveautés sur le véhicule](#les-nouveautés-sur-le-véhicule)
- [2. Installation](#2-installation)
- [3. Setvars](#3-setvars)
    - [Face avant](#face-avant)
    - [Pubs](#pubs)
    - [Vignette assurance](#vignette-assurance)
    - [Témoins de serrage](#témoins-de-serrage)
    - [Enjoliveurs](#enjoliveurs)
    - [Caches roues](#caches-roues)
    - [Logos](#logos)
    - [Plaque d'immatriculation](#plaque-dimmatriculation)
- [4. Crédits](#4-crédits)
- [5. Changelog](#5-changelog)

# 1. Introduction
Dans ce mod, vous pouvez conduire la version BHNS et la version BHNS NGT du Mercedes-Benz Citaro C2G €6 du DLC Saint-Servan avec plusieurs nouveaux éléments à bord du véhicule, dont une augmentation de la capacité à bord et la montée par "toutes les portes". Par ailleurs, ce mod inclut les repaints Eveole et CTS.

À cause de notre limitation à modifier les scripts du véhicule, les passagers vont principalement monter par la 1re et 2e porte, il sera rare de les voir monter par les portes de derrière. De plus, le DEV de la porte 4 ne marche pas. Par ailleurs, lorsque les passagers montent et que le DEV est activé pour la descente des passagers, la porte se refermera même si les passagers montent.

Les templates sont dans le dossier "Addons/AgoProjects - Mercedes-Benz Citaro C2G Palme dOr". De plus les repaints pour le Mercedes-Benz Citaro C2G BHNS sont à mettre dans le dossier `PDO_C2\Texture\Werbung_G_4\C2G_BHNS`.

Les versions IA des C2G BHNS ne sont pas prévus à cause de différents bugs rencontrés.

## Les nouveautés sur le véhicule
Ajout du boîtier du répéteur de l'arrêt demandé "RAD.V3.P.RB" de Vignal :
![](https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2031.png?raw=true=1280x)

Ajout de boutons "Arrêt demandé" pour les places prioritaire et PMR de la marque Mafelec, dont des pictogrammes : 
![](https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2034.png?raw=true=1280x)

Ajout de boutons "Self service" sur les portes :
![](https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2030.png?raw=true=1280x)

Ajout de plusieurs autres éléments :
| | |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2033.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2032.png?raw=true">     |

# 2. Installation
Décompresser l'archive dans votre dossier "OMSI 2".

Puis lors de la sélection du véhicule, dans le fabricant sélectionner "AgoProjects - Saint-Servan" puis le véhicule "C2G BHNS" ou "C2G BHNS NGT".

# 3. Setvars
Voici un tableau récapitulatif des setvars présents sur le véhicule.

> Les photos servent uniquement d'illustration, d'où le fait que certains éléments sont différents.

### Face avant
Lorsque ce setvar est activé, il est conseillé de mettre la valeur 1 pour le setvar `svr_logo_etoile_avant`
```
[setvar]
svr_face_avant
0
```
| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/JOwAbVOEsX.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/F1rO5lmjaX.png?raw=true">     |

### Pubs

Seulement pour les setvars `vis_cadres_pubs_avant_gauche`, `vis_cadres_pubs_avant_droite` et `vis_cadres_pubs_arriere_gauche`

```
[setvar]
vis_cadres_pubs_avant_gauche
0

[setvar]
vis_cadres_pubs_avant_droite
0

[setvar]
vis_cadres_pubs_arriere_gauche
0
```
| 0 - Par défaut | 1 - Cadre | 2 - Cadre + pub |
| :--------: | :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2021.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2022.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2023.png?raw=true">     |

Seulement pour le setvar `vis_cadres_pubs_arriere`

```
[setvar]
vis_cadres_pubs_arriere
0
```
| 0 - Par défaut | 1 - Cadre (petit) | 2 - Cadre | 3 - Cadre + pub |
| :--------: | :--------: | :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2024.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2025.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2026.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2027.png?raw=true">     |

### Vignette assurance

```
[setvar]
vis_vignette_assurance
0
```
| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2017.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2018.png?raw=true">     |


### Témoins de serrage

```
[setvar]
svr_temoins_serrage_avant
0

[setvar]
svr_temoins_serrage_milieu
0

[setvar]
svr_temoins_serrage_arriere
0
```

| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
|   <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/Y5no8K0KJf.png?raw=true">  | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/i4URSY6gvL.png?raw=true">     |

### Enjoliveurs
Pour ce setvar, il est conseillé d'enlever les témoins de serrage.
```
[setvar]
svr_enjoliveurs_avant
0

[setvar]
svr_enjoliveurs_milieu
0

[setvar]
svr_enjoliveurs_arriere
0
```

| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/i4URSY6gvL.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/MeqU8vzRTF.png?raw=true">     |

### Caches roues
```
[setvar]
svr_caches_roues
0
```

| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/HZcbmjNkfS.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/N60Ji5AvE2.png?raw=true">     |

### Logos

Logo bluetec
```
[setvar]
svr_logo_bluetec
0
```
| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2015.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2016.png?raw=true">     |

Emblême Mercedes-Benz
```
[setvar]
svr_logo_embleme
0
```
| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2013.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2014.png?raw=true">     |

Étoile Mercedes-Benz à l'avant
Il est conseillé de coupler ce setvar avec la face avant sans logo pour le C2G BHNS NGT.
```
[setvar]
svr_logo_etoile_avant
0
```
| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/JNpibzdHfo.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/uCc1fRqo8N.png?raw=true">     |

Étoile Mercedes-Benz à l'arrière
```
[setvar]
svr_logo_etoile_arriere
0
```
| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2028.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/image%2029.png?raw=true">     |

### Plaque d'immatriculation
```
[setvar]
vis_plaque_immatriculation
0
```

| 0 - Par défaut | 1 - Activé |
| :--------: | :--------: |
| <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/ULRcmOncFI.png?raw=true">     | <img width="70%" height="50%" src="https://github.com/AgoProjects/agoprojects-omsi2/blob/main/images/C2GPDO/nyPpd9GBcn.png?raw=true">     |

# 4. Crédits
- Modèles 3D : DLC Saint-Servan, Showtc
- Scripts (Passagers, portes) : Klarky, TheFmrr
- Textures : DLC Saint-Servan, Showtc, LTC91
- Repaints : Klarky, Showtc, iiixdiii_ryan, Creametis
- Bêtas testeurs : Groupe Ago'Projects

Merci à QB, Jihem et Nerosy pour les autorisations et différentes aides.

# 5. Changelog

23/08/2025 - 1.02 :
```diff
+ Sortie initiale

À noter : En raison de nos processus de développement, les numéros de version du Mercedes-Benz Citaro C2G Diesel €6 et Mercedes-Benz Citaro C2G BHNS/BHNS NGT sont identiques. Attendez-vous à des mises à jour quasi simultanées à l'avenir.
```

> Ago'Projects - Mercedes-Benz Citaro C2G BHNS/BHNS NGT - Palme d'Or