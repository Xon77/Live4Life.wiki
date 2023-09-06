Cette section traite des principes qui ont motivé l'envie de représenter visuellement les données générées par Live 4 Life via OSC vers différents outils :

1. soit hors ligne dans SuperCollider,

2. soit en temps réel dans :

  - [Processing](https://github.com/Xon77/Live4Life/wiki/Processing-(Fr)),
  - TouchDesigner.

Dans la partie pratique, accessible via les liens ci-dessus, j'expose les paramètres de synthèse transmis via le protocole OSC de chaque évènement audio du langage SuperCollider, afin de **représenter chaque objet sonore avec un objet graphique virtuel, un symbole, une vidéo ou une image, dont la position, la vitesse de lecture, le décalage, la transparence, le mouvement ou d’autres effets vidéos seraient contrôlés par les paramètres de la synthèse sonore**. Différents types de visuels géométriques, issus des données des évènements sonores sont ainsi présentés à partir de points (sphères), lignes, cubes et rectangles.

***

# Origine audiovisuelle

Dans le cadre de ma recherche sonore, qui se focalise sur la spatialisation des musiques électroniques en temps réel, j'ai développé sur la plate-forme open-source SuperCollider, un programme de composition et performance spatiales, pouvant s'adapter à tout type de système de diffusion multiphonique. Cet outil, qui permet de créer des polyrythmies spatiales combinées à des textures enveloppantes, met l’accent sur la construction et la déformation de boucles de paramètres, rythmiques ou spatiales et cherche à questionner le développement spatio- temporel entre les objets sonores ou leurs réflexions.

Aussi, dans mon projet de recherche-création, je m'intéresse à la représentation et création visuelle à partir du sonore et aux formes de mapping audiovisuel, afin de développer une extension visuelle à mon programme, aussi bien : 
1. **dans un but d'aide à la composition et à l'improvisation** (une sorte de **partition augmentée avec une transcription graphique**, éventuellement pour un public **dans un cadre pédagogique**), 
2. que **dans un but performatif**, avec **une représentation visuelle ayant son « propre message »**, en accord, se déformant, ou même en opposition avec le sonore, mais toujours dans un dialogue où mouvements colorés et sons se répondent.

***

# Principes perceptifs multi-sensoriels multiples 

Bien que la musique acousmatique permette de se concentrer sur une seule modalité sensorielle afin de mieux percevoir une information sonore et libérer notre imaginaire, l’intégration multisensorielle aide et a un fort impact non seulement sur la discrimination des objets et le temps de réaction aux évènements, mais aussi sur la réponse émotionnelle, particulièrement dans l’espace péri-personnel [1]. **Les mécanismes perceptifs et cognitifs sont faits pour traiter des signaux qui sont de nature sensorielle multiple.** **En présence d’une information multisensorielle, l’accroissement de la réponse perceptive dépend du degré de coïncidence spatiale et temporelle entre les modalités sensorielles. Etant donné que l’on n’arrive plus à intégrer deux informations sensorielles et à identifier la source de l’évènement lorsque le délai spatial ou temporel est trop important, il est possible de jouer sur des spatialisations audiovisuelles conjointes ou disjointes.**

***

# Axes théoriques

Ma démarche de lier (ou non) la musique à la lumière et au signe visuel se focalisera principalement sur deux axes théoriques (artistiques et scientifiques). Dans un premier temps, j'étudierai les Polytopes de Iannis Xenakis, notamment celui de Montréal et tout particulièrement celui de Cluny, qui sont des espaces architecturaux où le spectateur est bombardé de sons et de lumières.

Par la suite, j'analyserai certaines études de Walker [2] et Giannakis [3], explorant les associations entre des dimensions sonores et visuelles, et notamment le timbre [4]. **De la même façon que ces dernières suggèrent qu’un paramètre sonore peut correspondre de manière efficace à plusieurs paramètres visuels** [5] **et surtout que le choix et le sens de l’échelle des correspondances auraient plus d’importance que la correspondance elle même** [6], **on peut penser qu’il en est de même pour le rapport et l’association entre le son et son espace (audio-visuel), où de multiples relations peuvent coexister.**

***

## Axe artistique

### Les Polytopes de Xenakis

« Dans certains cas on a essayé et on essaye de lier la musique à d’autres formes d’expression ou à la lumière et au signe visuel, de façon à donner au concert le sens d’un évènement unique. L’un des cas les plus intéressants en ce sens sont les Polytopes de Iannis Xenakis, espaces architecturaux où le spectateur est complètement plongé dans un bombardement de sons et de lumières, suivant des cartes de mouvement (ou des migrations, pour utiliser le terme de Xenakis) expressément étudiés. » [7]

Du grec Poly (beaucoup, nombreux, plusieurs) et Topos (place, endroit, territoire), il y a l'idée de nombreux endroits et de beaucoup de place derrière le mot Polytope, qui est un néologisme de Xenakis [8, p. 10]. Les Polytopes sont des spectacles multimédias, combinant musique, projections lumineuses et architecture avec l'idée d'un « spectacle total », sans aucune distinction entre architecture et musique. Au sein de ces installations se déployait un art de l'espace et du temps, où l'espace est ordonné pour faire valoir le temps et ses couches, et un espace immersif avec des trajectoires spatiales.

Xenakis a réalisé 6 Polytopes, qui ont la particularité d'avoir une composition indépendante entre la musique et de la lumière :
- Polytope de Montréal (1966-67),
- Polytope d’Osaka (1970),
- Polytope de Persépolis (1971),
- Les 2 Polytopes de Cluny (1972 et 1974),
- Polytope de Mycènes (1978),
- Le Diatope (ou Polytope de Beaubourg, 1978).

Il souhaitait en créer deux autres dans le début des années 80, notamment au Mexique à Athènes. Mais, il n'a malheureusement pas eu l'occasion de les réaliser. Je me concentrerai principalement sur les modes de composition et diffusion pour le premier de ses Polytopes à Montréal et tout particulièrement celui de Cluny.

#### Le Polytope de Montréal

Le Polytope de Montréal, qui a eu lieu au sein du pavillon français de l'exposition universelle de 1967, était constitué de cinq nappes de câbles, où étaient disposées 800 flashes et 400 sources lumineuses colorées (rouges, jaunes, oranges, violettes, vertes, bleues). À chaque heure, cette installation cliquetait et clignotait frénétiquement durant six minutes.

La spatialisation lumineuse jouait sur la théorie des ensembles et sur des opérations logiques pour créer des rythmes et répondre de différentes manières au son d'une composition pour quatre orchestres identiques, diffusée sur de multiples haut-parleurs. Comme le dit Xenakis :
« Si par exemple, un flash s'allume suivant un rythme donné, il pourra changer de rythme quand une invasion d'un autre rythme arrivera, ou garder son rythme ou ne garder que ce qui est commun aux deux rythmes. C'est une opération logique de conjonction, disjonction, ou de complémentarité. » [8, p. 115]

Chaque medium, à la fois lumineux et sonore, avait sa propre langue :
« La musique est indépendante du spectacle lumineux. J'ai voulu établir un contraste. Le lumineux dans mon spectacle est une multitude de points avec des arrêts, des départs, etc. La musique est une continuité, les glissandi ! Le son change mais ne s'arrête pas. C'est une musique instrumentale. Les instruments classiques de l'orchestre ! Une musique sans transformation électronique. » [8,  p. 115]

#### Le Polytope de Cluny

***

## Axe scientifique

***

# Références

[1] I. Viaud-Delmon, « Les aspects cognitifs de la perception 3D », Communication présentée au Forum International du Son Multicanal, Paris, France, 2014.

[2] R. Walker, « The effects of culture, environment, age, and musical training on choices of visual metaphors for sound », Perception and Psychophysics, 42(5), 491-502, 1987.

[3] K. Giannakis, « A comparative evaluation of auditory-visual mappings for sound visualisation », Organised Sound, 11(3), 297-307, 2006.

[4] M. Adeli, J. Rouat et S. Molochinikoff, « Audiovisual correspondence between musical timbre and visual shapes », Frontiers in Human Neuroscience, 8(352), 2014.

[5] F. Berthaut, M. Desainte-Catherine et M. Hachet, « Combining audiovisual mappings for 3D musical interactions », International Computer Music Conference, New York, Etats-Unis, 2010.

[6] S. D. Lipscomb, et E. M. Kim, « Perceived match between visual parameters and auditory correlates: an experimental multimedia investigation », International Conference on Music Perception and Cognition, Evanston, IL, Etats-Unis, 2004.

[7] N. Sani, « Réflexions sur le rapport entre composition et forme de diffusion de la musique électroacoustique dans la société contemporaine », Dans Académie de Bourges, Actes III, Composition / Diffusion en Musique Electroacoustique (p.161–167), Editions Mnémosyne, 1997.

[8] O. Revault d'Allonnes, « Xenakis : les polytopes », Paris : Balland, 1975.