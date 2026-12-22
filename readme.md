# Engranajeen Simuladorea (2. DBH)

Web-aplikazio sinple eta interaktibo bat, **2. DBHko Teknologia eta Digitalizazioa** ikasgaiko ikasleek engranajeen transmisioa, **transmisio-erlazioa ($i$)** eta **biderkatzaile/murriztaile** sistemak modu bisualean ulertzeko egina.

## Zer egin dezakezu simuladorean?

* **Hortz kopurua aldatu:** Engranaje eragilearen ($Z_1$) eta eraginaren ($Z_2$) hortz kopurua doitu (8 eta 36 hortz artean).
* **Abiadura kontrolatu:** Motorraren sarrerako abiadura ($N_1$) aldatu (10 eta 120 RPM artean).
* **Biraketa gelditu eta norabidea aldatu:** `Gelditu` / `Martxan jarri` eta `Norabidea aldatu` botoiekin mugimendua hobeto aztertu.
* **Adibide azkarrak probatu:** Botoi bakar batekin ikusi sistema *biderkatzailea*, *murriztailea* edo *berdina*.

## Sistema motak

* **Abiadura biderkatzailea ($Z_1 > Z_2$, hau da, $i > 1$):** Eraginak eragileak baino **azkarrago** biratzen du (bizikletako martxa gogorrak bezala).
* **Abiadura murriztailea ($Z_1 < Z_2$, hau da, $i < 1$):** Eragina **astiroago** doa, baina **indar (momentu) handiagoarekin** (aldapa igotzeko martxa bezala).
* **Abiadura berdina ($Z_1 = Z_2$, hau da, $i = 1$):** Bi engranajeek abiadura berean biratzen dute, baina **kontrako norabidean**.

## Erabilitako formulak

Formula orokorra:

$$N_1 \cdot Z_1 = N_2 \cdot Z_2$$

Transmisio-erlazioa ($i$):

$$i = \frac{N_2}{N_1} = \frac{Z_1}{Z_2}$$

* $Z_1$: Engranaje eragilearen (motorra) hortz kopurua.
* $Z_2$: Engranaje eraginaren (irteera) hortz kopurua.
* $N_1$: Sarrerako abiadura (bira/min, RPM).
* $N_2$: Irteerako abiadura (bira/min, RPM).
* $i$: Transmisio-erlazioa.

## Nola igo eta argitaratu GitHub Pages-en

Ez du instalaziorik behar, dena `index.html` fitxategi bakarrean baitago.

1. Sortu biltegi (*repository*) berri bat GitHub-en.
2. Igo `index.html` eta `README.md` fitxategiak.
3. Joan biltegiaren **Settings → Pages** atalera.
4. **Source** atalean aukeratu `Deploy from a branch`, `main` adarra eta sakatu **Save**.
5. Segundo batzuen buruan, simuladorea online izango duzu ikasleekin partekatzeko!