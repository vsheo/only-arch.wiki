# arch download & setup

in deze wiki maak hou ik de stappen bij om arch linux te instaleren van scratch
ik zal een samen vatting maken van [deze video](https://www.youtube.com/watch?v=8YE1LlTxfMQ)




## ISO download
op [deze website](https://archlinux.org/download/) heb ik de instalation guide gevolgd.
Verify signature was me niet gelukt,... ik heb dat overgeslagen




## Oracle Virtualbox
ik zal deze setup in virtualbox doen.
dit kan je [hier downloaden](https://www.virtualbox.org/wiki/Downloads)




## arch instrall script
wanneer je de VM voor het eerst opstart wil je de eerste optie kiezen met `enter`

zodra de terminal opgestart is kunnen we de command
```
archinstall
``` 
uitvoeren, dit is een hulpmiddel om alles opte zetten in arch
dit zijn de instellingen die ik heb gekozen:
- language is taal
- mirror is waar arch dingen ophaald om te instaleren
  - hier kies ik bij regions: Nederland
- disk configuration, dit is hoe je je SSD partitioned
  - best effort default partition layout
  - [btrfs](https://wiki.archlinux.org/title/Btrfs): gebruikt copy on write, waardoor het makkelijk is om snapshots te maken en terug te gaan ingeval je systeem crashed
- bootloader laat ik op grub
- hostname kan je zelf bedenken
- root password aanmaken
- user account, de account waar je in zal loggen (sudo user)
- audio: pipewire
- kernels, default
- network configuration: Use networkmanager
- timezone

de overige laat ik op default of leeg.
en nu kunnen we install klikken

nadat het klaar is met instaleren zal vragen wat je nu wilt doen
wij willen nu een desktop environment en een display manager downloaden

om dit te doen hier ik:
`chroot into installation for post-instalations configurations`




## desktop environment & display manager
desktop environment zal ik GNOME instaleren, omdat ik bekend met daarmee
er zijn ook andere zoal KDE

GNOME kunnen we met de volgende command instaleren
```
pacman -S gnome
```
en install `all` met enter


nadat we de download klaar is kunnen we de vm uit maken en opnieuw opstarten:
,
eerst uit chroot gaan met:
```
exit
```
daarna vm uit maken met:
```
shutdown -h now
```



## Restart en boot naar arch
start de VM weer op

en selecteer dit keer
`boot into existing OS`
en daarna
`arxh linux`

enable de GNOME display manager
```
sudo systemctl enable gdm.service
```
```
sudo systemctl start gdm.service
```
als sudo niet werkt doe eerst
```
su
```
en log in met je root password, en p[robeer de vorige commands opnieuw

nu ben je op de inlog scherm


## networkmanager
om gebruik te maken van wifi heb je network manager nodig
ik heb stap 2 van [deze tutorial](https://www.siberoloji.com/how-to-enable-and-use-networkmanager-on-arch-linux/#step-2-install-networkmanager) gevold

```
sudo pacman -S networkmanager
```
```
sudo systemctl enable NetworkManager
```
```
sudo systemctl start NetworkManager
```

als wet werk zal je met deze command
```
systemctl status NetworkManager
```
ergens `active (running)` zien staan

na een reboot zal je in settings nu Wi-Fi zien staan

_**ik moest hiervoor eerst drivers downloaden voor mn Wi-Fi kaart, dit is voor elke computer anders.**_
_**soms gaat het vanzelf, dit laat ik weg**_