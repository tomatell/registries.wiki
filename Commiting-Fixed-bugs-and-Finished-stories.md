Pre správne fungovanie integrácie pivotaltrackera a githubu je potrebné zadávať správne commit správy.

Každá story v pivotaltrackery má svoje ID (niekoľko miestne číslo hneď pod názvom story v detailnom pohľade na story). Pre previazanie tohto story a commitu musí commit message obsahovať id story.

Ak mám commit, ktorý realizuje nejakú story, ale ešte ju neukončuje (teda story týmto commitom nie je uzavretá) do commit správy je potrebné pridať:
`[#ID_story]` napr.:

```
[#73604414] New close button added

- added new button
- changed main styles
- updated layout of main window
```

Pole s id môže byť kdekoľvek v tele správy, odporúčame však uviesť id story v provom riadku správy tak, aby sa zobrazila v `git log` alebo v `gitk --all`.

Ak commit ukončuje story, teda týmto commitom môže byť story chápaná za uzavretú je potrebné doplniť identifikátor o typ operácie.  

Pre story typu BUG a CHORE použiť slovo FIXED:  
```
[FIXED #73604414] New close button added

- added new button
- changed main styles
- updated layout of main window
```

pre story typu story slovo FINISHED:
```
[FINISHED #73604414] New close button added

- added new button
- changed main styles
- updated layout of main window
```