# Hyperland visual customization

In deze wiki maak ik een samenvatting van deze [youtube tutorial](https://www.youtube.com/watch?v=omhJMH9lPPc&list=PLsz00TDipIfeDrFeSA56W1wPrYYg_Kd-b&index=3)


## GNU stow
GNU Stow helpt je om configuratiebestanden (zoals dotfiles) netjes te beheren door symbolische links (symlinks) te maken. Zo kun je al je configbestanden in één map bewaren en makkelijk toepassen op je systeem zonder ze handmatig te kopiëren.

- Met GNU Stow kun je al je dotfiles netjes bewaren in een GitHub-repository.
- Je kloont de repository op je (nieuwe) systeem met git clone.
- Elke map in die repo stelt een applicatie of configgroep voor (zoals nvim/, zsh/, waybar/).
- In elke map staan de bijbehorende configuratiebestanden in de juiste structuur (bijv. nvim/.config/nvim/init.lua).
- Je gebruikt stow + {mapnaam} (zoals stow nvim) om automatisch symlinks te maken in je home directory.
- Je configbestanden staan nu direct op de juiste plek zonder handmatig te kopiëren.
- Als je iets wil wijzigen, pas je de bestanden aan in de repo en commit je die; herbruikbaar op elk systeem.


download gnu stow:
```
yay -S stow
```

in deze samenvatting zal ik de repo van de tutorial clonen: https://github.com/typecraft-dev/dotfiles
```
git clone https://github.com/typecraft-dev/dotfiles.git
```

nu hebben we alle dotfiles onder `~`/dotfiles`


## hyprpaper
[`Hyprpaper`](https://wiki.hypr.land/Hypr-Ecosystem/hyprpaper/) is een lichte wallpaper manager voor Hyprland, ontworpen voor snelle en eenvoudige achtergrondinstellingen onder Wayland.

download hyprpaper:
```
yay -S hyprpaper
```

als we in de terminal `hyprpaper` uitvoeren dan komt er een error omdat we nog geen conf file hebben hiervoor

voor heen gingen we nu zelf een config file maken voor een tool
nu kunnen we stow gebruiken daarvoor.

in onze `~`/dotfiles` directory hebben we een conf file voor hyprpaper
stow gebruiken om deze conf file te gebruiken.
```
cd ~/dotfiles/
```
```
stow hyprpaper
```

als we nu naar hier gaan:
```
nano ~/.config/hypr/hyprpaper.conf
```

dan zien we dat die file bestaat en dat [dit](https://github.com/typecraft-dev/dotfiles/blob/master/hyprpaper/.config/hypr/hyprpaper.conf) erin geschreven staat






