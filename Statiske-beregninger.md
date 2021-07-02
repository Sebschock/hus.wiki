Kilder: 
SBI anvisning 254
Træhåndbog 75, 2020

## Laster

### Vind
Enfamiliehuset bliver opført i Tærrænkategori III Forstad eller industriområde. Ruhedslængde `z_o=0.3m`. Karakteristisk vindstyrke `24m/s`

Husets svare til: SBI anvisning 254, 2.2.1: 1- og 2-etagers huse med saddeltag (15-30 graders taghældningen). Værdier fra tabllerne i SBI anvisningen bruges derfor til at udregne vindlaster på huset.


Opadrettede laster langs facaderne:
`5.5 kN/m * 11 m = 60.5 kN`

Ved hushjørne: `12.3kN`
_Tabel 3_


### Lodrette laster

...

### Vandret last på lotfskiven
Der interpoleres ud fra tabel 6

Facade: `(4.5+(5.6-4.5)/(9-6)*(8m-6m))kN/m * 11m = 57 kN`

Gavl: `(25kN+(35kN-25kN)/(9m-6m)*(8m-6m)= 32 kN`


## Etageadskillelse

Etageadskillelsen udføres af 150x175 c24 Douglas bjælker monteret med en afstand på 600mm cc. Bjælkelaget dimensioneres så den maksimale nedbøjning er `w=l/600` [Eurocode 5 7.3.3(2)] ved nyttelast 1.5nK/m2.

Elasticitetsmodulet for Douglas c24 er 11 GPa [1985 Nepveu (INRA) - Blachon (FCBA, formerly CTBA) study]. Den maksimale spændvidde på bjælkelaget udregnes til 4700 mm. Der regnes ikke med dynamiske effekter af bjælesamlingerne og de betragtes udregningsmæssigt som var de simpelt understøttede.

Kun i etageadskillelsen imellem stue og soveværelse benyttes den fulde spændvidde.


## Tag

Der monteres et tungt saddeltag med 30 graders hældning. Lysvidden på taget er 3800mm. Der regnes med et tungt tag: 0.55kN/m2, egenlast af isolering og loftsbeklædning: 0.25 kN/m2, Snelast: 1.2 kN/m2 dvs. total last på 2kN/m2.

### Spær

Spærrene i taget dimensioneres så Eurocode 5's krav om en maksimal nedbøjning på `l/400` overholdes. Der benyttes c24 45x295 mm spærtræ monteret med en afstand på 1000mm cc. Det giver jf [Træ 77, Tabel 4A og Tabel 2] en maksimal lysvidde på `3970*1.07=4248mm > 3800mm` kravet for `l/400` er dermed overholdt.

### Kipbjælke

Som en del af bindingsværket benyttes to 200mmx200mm Douglas C24 bjælker som kipbjkæler. Bjælkenerne samles med de lodrette søjler med tapsamlinger og over en af stolperne samles de to kipbjælker med en traditionel hagebladssamling, som sikre de to bjælker fra at trække sig fra hinanden. Det længste frie spænd som kipbjælkerne understøtter er 3700mm

Konservativt udregnes nedbøjningen af kipbjælkerne som var de simpelt understøttede (det vil sige at styrken som opnås ved tap- og hagebladssamlingerne medregnes ikke).

Den maksimale tilladelige spændvidde udregnes til 3200mm > 2700mm (Belastning: `8m/2 * 2kN/m2 * 3.2m = 25.6kN`, Moment of inertia: `(200*200^3)/12=133m^4` maks nedbøjning: `(5/384)*25.6kN*5m^3 / (11GPa*133m^4) * 1000mm/m = 7.4 mm < 3200/400)`.


### Lodret forankring af tag
...

 


### Afstivning af tagflade

Der benyttes plader monteret i forbandt med søm minimum 2.2x45mm eller skruer minimum 3.5*30mm. Søm- og skrueafstanden, c, må højst være 300 mm [SBI 254, 6.2]