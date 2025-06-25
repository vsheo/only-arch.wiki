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

swaync is alleen een notification deamon, het laat alleen notificaties zien op scherm.<br>
we hebben een ander library nodig die notificaties naar deze deamon verstuurd.<br>
ik heb GNOME geinstaleerd, en GNOME maakt standaard gebruik van `lib notify`<br>
`lib notify` laat dus `swaync` weten wanneer er iets gebeurt<br>
`swaync` laat ons dan weten wat er is gebeurt, met een pop up


om te testen als dit werkt:
- open een terminal en run `swaync`
- open een tweede terminal en run:
```
notify-send "dit is een test"
```

dit zal een pop up notifycation maken van de tekst

als we nu een screenshot maken, dan zien we vanzelf een notification


## Run tools on start up & keybind tools
### Run tools on start
in `~/.config/hypr/hyprland.conf` kunnen we nu naar `AUTOSTART` gaan.
hier hadden we deze regel toegevoegd voor `waybar`
```
exec-once = waybar
```
dit kunnen we nu veranderen naar:
```
exec-once = waybar & swaync
```
zodat swaync automatisch opstart

### keybind tools
Bij KEYBINDINGS kunnen we nu een nieuwe bind maken voor screenshots.
deze bind zorgt ervoor dat je de print key kan klikken om ee screenshot te maken van een hele window:
```
bind = , PRINT, exec, hyprshot -m window
```
ik heb geen print key op mn mac dus ik zet van mij op:
```
bind = $mainMod, S, exec, hyprshot -m region
```
region maakt alleen een screenshot van de selected area

deze stappen, download tool naar toevoegen in hyprland.conf, kan je voor elke tool nemen om het toe te voegen aan je hyprland setup.

op [Hypr Ecosystem](https://wiki.hypr.land/Hypr-Ecosystem/) kan je makkelijk de preffered tools vinden voor hyprland


## Hyprlock
[`Hyprlock`](https://wiki.hypr.land/Hypr-Ecosystem/hyprlock/) is een eenvoudige en customizable lockscreen-tool voor Wayland, speciaal ontworpen voor Hyprland.

download hyprlock:
```
yay -S hyprlock
```

nu kunnen we een config file maken voor hyprlock
```
touch ~/.config/hypr/hyprlock.conf
```

in deze file plaats ik de example code [van deze pagina](https://wiki.hypr.land/Hypr-Ecosystem/hyprlock/) voor background en input field:
```
background {
    monitor =
    color = rgba(25, 20, 20, 1.0)
    blur_passes = 2
}

input-field {
    monitor =
    size = 20%, 5%
    outline_thickness = 3
    inner_color = rgba(0, 0, 0, 0.0) # no fill

    outer_color = rgba(33ccffee) rgba(00ff99ee) 45deg
    check_color=rgba(00ff99ee) rgba(ff6633ee) 120deg
    fail_color=rgba(ff6633ee) rgba(ff0066ee) 40deg

    font_color = rgb(143, 143, 143)
    fade_on_empty = false
    rounding = 15

    position = 0, -20
    halign = center
    valign = center
}
```

nu kunnen we in `~/.config/hypr/hyprland.conf` een key bind maken om de hyprlock te activeren, ingeval je van je laptop weg loopt.
bij KEYBINDINGS:
```
bind = $SUPER_SHIFT, l, exec, hyprlock
```
je kan je screen nu locken met: `shift + SUPER + L`



## Hypridle
[`Hypridle`](https://wiki.hypr.land/Hypr-Ecosystem/hypridle/) is een lichte en customizable idle daemon voor Wayland, bedoeld om automatisch acties uit te voeren (zoals vergrendelen of slapen) na inactiviteit in Hyprland.

download hypridle:
```
yay -S hypridle
```
Maak nu een config fle voor hypridle
```
touch ~/.config/hypr/hypridle.conf
```

in deze conf zetten we deze example code:
```
listener {
    timeout = 500
    on-timeout = notify-send "You are idle!"
    on-resume = notify-send "Welcome back!"
}
```
timeout:in seconds.
on-timeout: command to run when timeout has passed.
on-resume: command to run when activity is detected after timeout has fired.

test als het werkt door in de terminal deze command uit te voeren: `hypridle`

Als het werkt kunnen we nu dat veranderen naar dit, zodat onze lockscreen na 500 seconden komt.
```
general {
    lock_cmd = pidof hyprlock || hyprlock
}

listener {
    timeout = 500
    on-timeout = loginctl lock-session
}
```


Bij AUTOSTART kunnen we nu hypridle toevoegen

deze `exec-once = waybar & swaync` veranderen we naar:
```
exec-once = waybar & swaync & hypridle
```




