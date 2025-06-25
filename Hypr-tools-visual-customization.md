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

deze repo heeft al backgrounds, dus in `~`/dotfiles` directory kunnen we dat ophalen met `stow`
```
stow backgrounds
```
nu zijn deze backgrounds in in de `~/.config/backgrounds` folder

als we deze command uitvoeren in de terminal, dan start hyprpaper op:
```
hyprpaper &
```
de `&` xorgt ervoor dat het activce blijft ookal stop je het met `ctrl + c` in de terminal



## Terminal background
in hyprland gebruiken we kitty emulator, deze kunnen we ook customizen

```
stow kitty
```
deze conf file wordt hier geplaatst
```
nano ~/.config/kitty/kitty.conf
```

in deze file heb ik deze regel toegevoegd, om het transparent te maken zodat je je background kan zien:
```
backgroun_opacity 0.9
```

in deze file:
```
nano ~/.config/kitty/current-theme.conf
```
hier kan je allen kleuren van de kitty terminal aanpassen


## Terminal prompt
[`Starship`](https://starship.rs/) is een snelle, minimalistische en volledig configureerbare prompt voor je shell, met ondersteuning voor vele programmeertalen en tools.

download starship:
```
yay -Sy starship
```

gebruik `stow` om starship en zsh file te importeren:
```
cd ~/.dotfiles
```
```
stow starship
```
nu hebben we deze file
```
nano ~/.config/starship.toml
```

nu moeten we ervoor zorgen dat deze code uitgevoerd wordt:
```
nano ~/.bashrc
```

voeg boveaan deze regel toe, dit zorgt ervoor dat starship init wordt:
```
eval "$(starship init bash)"
```

als je nu deze command uitvoert dan zal starship je prompt tonen
```
source ~/.bashrc
```

als je de terminal sluit en opnieuw opent dan zullen de font sizes kleiner zijn

de font zelf ziet er nog raar uit omdat starship gemaakt was om te werken met nerd font.
Die kunnen w zo downloaden:
```
yay -S ttf-cascadia-code-nerd
```

met deze command kan je alle cascadia fonts ophalen
```
fc-list | grep Cas
```
hier kan je 1 kiezen die je wilt gebruiken.

ik zal deze kiezen: `Caskaydia Cove Nerd Font`

in de conf file voor kitty kunnen we die nu toevoegen:
```
nano ~/.config/kitty/kitty.conf
```

hierkunnen we de `font_family` regel aanpassen naar:
```
font_family Caskaydia Cove Nerd Font
```

als we kitty sluiten en opnieuw opstarten dan zien we de nieuwe font






_**dit is een meer [uitgebreide starship setup](https://www.youtube.com/watch?v=ZDV4edcaXSY&t=410s) hiervan komt later nog een wiki samenvatting**_




