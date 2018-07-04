Pour configurer quels organismes correspondent au profils — ENEDIS/OGM/RTE —, il faut renseigner dans les fichiers `developement.ini` et `production.ini`:

```ini
[app:main]
profile.enedis = 4
profile.ogm = 99
profile.rte = 3
```

Les valeurs correspondent aux ids des organismes dans la table `utilisateurs.bib_organismes`.

Après avoir changé les valeurs dans le [`production.ini`](https://github.com/PnVanoise/Avifaune-Cables_aeriens/blob/master/production.ini), il est nécéssaire de redémarrer apache.