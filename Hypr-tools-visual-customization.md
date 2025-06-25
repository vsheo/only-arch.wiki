# Hyperland visual customization

In deze wiki maak ik een samenvatting van deze [youtube tutorial](https://www.youtube.com/watch?v=omhJMH9lPPc&list=PLsz00TDipIfeDrFeSA56W1wPrYYg_Kd-b&index=3)


## GNU stow
GNU Stow helpt je om configuratiebestanden (zoals dotfiles) netjes te beheren door symbolische links (symlinks) te maken. Zo kun je al je configbestanden in één map bewaren en makkelijk toepassen op je systeem zonder ze handmatig te kopiëren.

- Met GNU Stow kun je al je dotfiles netjes bewaren in een GitHub-repository.
- Je kloont de repository op je (nieuwe) systeem met git clone.
- Elke map in die repo stelt een applicatie of configgroep voor (zoals nvim/, zsh/, waybar/).
- In elke map staan de bijbehorende configuratiebestanden in de juiste structuur (bijv. nvim/.config/nvim/init.lua).
- Je gebruikt stow mapnaam (zoals stow nvim) om automatisch symlinks te maken in je home directory.
- Je configbestanden staan nu direct op de juiste plek zonder handmatig te kopiëren.
- Als je iets wil wijzigen, pas je de bestanden aan in de repo en commit je die; herbruikbaar op elk systeem.


download gnu stow:
```
yay -S stow
```
















