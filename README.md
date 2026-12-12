# Vindprognose Bergen

Et dataprosjekt i Python som beregner hvor mye strøm en vindturbin ved Bergen kunne produsert, og lager en produksjonsprognose for de neste dagene ut fra værvarselet.

## Spørsmålet

**Hvor mye strøm kan en vindturbin ved Bergen produsere, og kan vi forutsi produksjonen fra værdata?**

Vindkraft varierer med været, så kraftselskaper trenger prognoser for å planlegge produksjon og handel. Prosjektet undersøker hvor langt man kommer med åpne værdata og en ekte effektkurve.

## Resultater

- **Produksjon i 2025:** En Enercon E-126/4200 (4,2 MW) ville produsert rundt 9 200 MWh i Bergen, en kapasitetsfaktor på **25,0 %**. Det er noe lavere enn for norsk vindkraft som helhet, som har ligget rundt 30 %.
- **Sesong:** Det blåser klart mest om vinteren. Desember hadde nesten dobbelt så høy snittvind som juli.
- **Plassering:** Midtfjellet vindpark fikk nesten samme resultat som Bergen sentrum (24,2 %). Værmodellen er altså for grov til å skille mellom vindutsatte og skjermede steder.
- **Modell:** En lineær regresjon beregner vinden i navhøyde (120 m) fra bakkevind (10 m) med en snittfeil på **0,70 m/s**, mot 2,93 m/s for en enkel gjetning.
- **Prognose:** Værvarselet gjøres om til forventet produksjon time for time de neste tre dagene.

![Vind per måned](grafer/vind_per_maaned.png)

![Effektkurve](grafer/effektkurve.png)

![Forventet produksjon](grafer/forventet_produksjon_neste_3_dager.png)

## Metode

1. Henter vind time for time i 10 og 120 m for hele 2025 fra Open-Meteo sitt historiske arkiv.
2. Utforsker vinden per måned og sammenhengen mellom 10 og 120 m.
3. Regner om vind til produksjon med effektkurven til en Enercon E-126/4200.
4. Sammenligner Bergen sentrum med Midtfjellet vindpark.
5. Trener en lineær regresjon som beregner vind i navhøyde fra bakkevind.
6. Henter værvarselet og beregner forventet produksjon de neste tre dagene.

## Kjør prosjektet

```
pip install -r requirements.txt
```

Åpne så `vindprognose.ipynb` i Jupyter eller VS Code og kjør alle cellene. Prognosen endrer seg hver gang, fordi den bruker det nyeste værvarselet.

## Begrensninger

- Vinddataene kommer fra en værmodell, ikke fra målinger.
- Resultatet gjelder én turbinmodell, uten tap, vedlikehold eller skjerming mellom turbiner.
- Analysen bygger på bare ett år.
- Prognosen er ikke sjekket mot faktisk produksjon.

## Verktøy og datakilder

- Python: pandas, numpy, matplotlib, scikit-learn, requests
- Værdata: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0)
- Effektkurve: [windpowerlib](https://github.com/wind-python/windpowerlib)