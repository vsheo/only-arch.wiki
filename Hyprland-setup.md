# Hyprland opzetten in arch

in deze wiki maak ik een samenvatting van [deze video](https://www.youtube.com/watch?v=2CP_9-jCV6A&list=PLsz00TDipIfeDrFeSA56W1wPrYYg_Kd-b) die uitlegd over hoe je Hyprland kan opzetten


## Hyprland instaleren
kitty is een terminal emulator, die nodig is om gebruik te kunnen maken van hyprland.
command om het te instaleren:
```
sudo pacman -S kitty
```

daarna kunnen we Hyprland instaleren:
```
sudo pacman -S hyprland
```


## Probleem V1.0
elke keer dat ik hyprland in virtualbox probeer op te starten,
krijg ik een awarte sherm.
even later ben ik weer terug op het inlog scherm.

**_ik heb uit gevonden dat je Hyprland niet in virtualbox draaien. je kan of een ander vm hosting software gebruiken. of het op een laptop doen. ik zal het op een oude laptop uit proberen_**

**_de stappen van [deze wiki](https://github.com/vsheo/only-arch/wiki/arch-download-&-setup) heb ik weer gevolgd_**


## Hyprland conf

als dit geinstaleerd is dan kan uit loggen,
voordat je inlogd doe dit:
- klik op de user
- rechts onder is er een settings icon, klik daarop
- selecteer daar hyprland
- en log daarna in

## Probleem V2.0
Hyperland start nu op.
maar ik zie alleen een achtergrond.
volgens de video zou je nu ook de kitty terminal kunnen openen.
maar dat lukt nog niet.

_**er was niks mis, ik wist gewoon niet dat de super key `command` is op mac**_

in deze file kan je de settings voor alles vinden in hyprland, je kean het met nano of vim openen:
```
~/.config/hypr/hyprland.conf
```


