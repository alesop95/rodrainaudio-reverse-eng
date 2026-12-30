# rodrainaudio-reverse-eng

Studio di un economico amplificatore per cuffie a marchio «Rod Rain audio» con un modulo DAC USB integrato. Il risultato è una trattazione in LaTeX, [`rodrain_es9023_trattazione.tex`](rodrain_es9023_trattazione.tex), che ricostruisce la catena del segnale da datasheet, ispezione visiva della scheda e comportamento osservato sotto Windows 11.

![Scheda del DAC](pictures/scheda-dac.png)

Il documento tiene separato ciò che è osservato da ciò che resta ipotesi, per esempio la sigla del ricevitore USB e l'impedenza d'uscita, non ancora misurata su questo esemplare. Si chiude con le procedure di misura per le domande aperte e un modello SPICE parametrico.

## Compilazione

```
sh scripts/setup-tex.sh
sh scripts/build.sh
```

Il primo comando installa TinyTeX e i pacchetti elencati in `tex-packages.txt`, il secondo produce il PDF. Su Windows ci sono gli equivalenti `.ps1`.
