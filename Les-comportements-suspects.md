### `blur` et `focus`

Cela signifie que la fenêtre du logiciel n'a plus été la fenêtre active.

Cela peut signifie que l'élève a essayé (et éventuellement réussi) d'utiliser un autre logiciel.

L'évènement `blur` indique le moment à partir duquel le logiciel n'a plus été actif et l'évènement `focus` indique le moment à partir duquel le logiciel est redevenu actif.

Il est peu probable que ces évènements se déclenchent par eux même, mais cela peut arriver (par exemple l'anti-virus qui affiche un popup de mise à jour). L'élève peut aussi avoir appuyé par erreur sur la touche `Windows` ce qui va déclencher ces évènements.

Si les deux évènements `blur` et `focus` sont très poches l'élève n'a probablement pas eu le temps de tricher, si en revanche plus d'une dizaine de secondes séparent ces deux évènements l'élève a peut être pu réussi à tricher.

Lorsque ces évènements ont lieu, le logiciel prend plusieurs captures d'écrans (`immédiatement`, `1s` après, `5s` après, `10s` après et `30s` après). N'hésitez pas à les consulter, elles se trouvent dans le dossier `data`.

A noter que le logiciel essaye d'empêcher l'accès à d'autres logiciels mais qu'il ne peut pas bloquer toutes les techniques.

### `triedToQuitExam`

L'élève a appuyé sur le bouton pour quitter l'examen puis a finalement annulé. Il peut s'agir d'un élève curieux qui a voulu voir ce que faisait le bouton ou bien de quelque chose d'autres ... N'hésitez pas à consulter les captures d'écrans du dossier `data`. L'évènement `focus` devrait également se déclencher.

### `triedOpenUrl`

L'élève a essayé d'ouvrir un lien (par exemple en insérant un lien dans son document !). Sa tentative a été bloqué, l'url qu'il a essayé d'ouvrir est indiquée et une capture d'écran a été effectuée et se trouve dans le dossier `data`.
