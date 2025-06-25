# Everyday tools in hyprland
ik zal hier een samenvatting maken van [deze youtube video](https://www.youtube.com/watch?v=KA1jv40q9lQ&list=PLsz00TDipIfeDrFeSA56W1wPrYYg_Kd-b&index=2)

## fileManager
ik gebruik GNOME byt default heeft dat `nautilus` als file manager.

dat kunnen we veranderen in `~/.config/hypr/hyprland.conf`

onder MY PROGRAMS

Nu kunnen we met `SUPER + E` file manager openen
(vergeet niet te saven)

onder KEYBINDINGS kan je dit veranderen


## Hyprshot
[`Hyprshot`](https://github.com/Gustash/Hyprshot) is een snelle en customizable screenshottool voor Wayland, speciaal ontworpen voor gebruik met Hyprland.

download hyprshot:
```
yay -S hyprshot
```

als `yay` nog niet geinstaleerd is, volg dan deze stappen:
```
sudo pacman -S git base-devel
```
```
git clone https://aur.archlinux.org/yay.git
```
```
cd yay
```
```
makepkg -si
```
probeer nu weer hyprshot te instaleren met `yay`


## Hoe gebruik ik Hyprshot?
Met deze command zie je alle terminal commands van hyprshot:
```
hyprshot -h
```

voorbeeld
```
hyprshot -m window
```
met recher klik kan je nu selecteren van welke window je een screenshot maakt

in de filemanager(`SUPER + E`) zie je nu bij `pictures` je screenshot

we hebben nu een screenshot gemaakt, maar nadat we op de window geklikt hadden hebben we geen feedback gehad. We wisten niet als de screenshot goed was afgelopen en we hebben ook niet gezien waar het opgeslagen werd.

dit probleem kunnen we oplossen met een notification deamon


## SwayNotificationCenter
[`SwayNotificationCenter`](https://github.com/ErikReider/SwayNotificationCenter) is een customizable notificatiecentrum voor Wayland-omgevingen zoals Sway en Hyprland.

download SwayNotificationCenter:
```
yay -S swaync
```








