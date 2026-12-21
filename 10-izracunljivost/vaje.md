# Turingovi stroji

Stroje pišemo in poganjamo na strani [turingmachine.io](https://turingmachine.io).

Če ni rečeno drugače, velja naslednji dogovor:

- Števila so na traku zapisana dvojiško brez vodilnih ničel, število 0 pa kot `0`.
- Na začetku je glava na prvem (najbolj levem) znaku vhoda, preostanek traku je prazen.
- Na koncu naj bo na traku zapisan samo rezultat, glava pa naj bo na njegovem prvem znaku.
- Stroj se ustavi, ko za trenutno stanje in prebrani znak ni prehoda, na primer v stanju `done` brez pravil.

## Sestavljanje strojev

1. Na turingmachine.io poženite stroj `increment.yml` s predavanj na vhodih `1011`, `1010` in `111`. Popravite stroj, da se bo vedno ustavil na prvi števki rezultata.

    Namig: med stanji `carry` in `done` dodajte novo stanje.

2. Sestavite stroj, ki številu prišteje 2, npr. `1011` ↦ `1101` in `1` ↦ `11`. Nalogo rešite na dva načina:

    - neposredno, pri čemer upoštevate, da je 2 dvojiško `10`, zato se zadnja števka ne spremeni;
    - tako, da zaporedno vežete dve kopiji stroja iz 1. naloge.

3. Sestavite stroj, ki od števila odšteje 1, npr. `1011` ↦ `1010`. Predpostavite, da je število večje od 0. Rezultat naj nima vodilnih ničel, torej `100` ↦ `11` in `1` ↦ `0`.

<!-- input: '1000'
blank: ' '
start state: right
table:
  # scan to the rightmost digit
  right:
    [1,0]: R
    ' '  : {L: carry}
  # then carry the 1
  carry:
    0      : {write: 1, L}
    [1,' ']: {write: 0, L: left}
  left:
    [0,1] : L
    ' ' : {R: first}
    
  first:
    1 : {L : last}
    0 : {R : zero}
    
  zero:
    1 : {L : last}
    ' ': {L: done}
    
  last:
    ' ' : {R : done}
    0 : {write: ' ', R: done} 
  done: -->

4. Oglejte si stroj `addition.yml` s predavanj. Kateri del stroja od drugega števila odšteje 1 in kateri prvemu prišteje 1? Kako stroj ugotovi, da je končal?

5. Sestavite stroj, ki preveri, ali je število deljivo s 3. Na koncu naj bo na traku `1`, če je, in `0`, če ni, npr. `110` ↦ `1`, `111` ↦ `0`, `1001` ↦ `1`.

<!-- input: '1011'
blank: ' '
start state: q0
table:
  q0:
    0: {write: ' ', R: q0}
    1: {write: ' ', R: q1}
    ' ': {write: 1, L: last}
  q1:
    0: {write: ' ', R: q0}
    1: {write: ' ', R: q1}
    ' ': {write: 0, L: last}
  q2:
    0: {write: ' ', R: q1}
    1: {write: ' ', R: q2}
    ' ': {write: 0, L: last}
  last:
    ' ': {R: done}
  done: -->

# stvar je deljiva s tri ce je sestevek stevk deljiv s 3 ampak to je tezko ker mormo sestevat;
# 

6. Sestavite stroj, ki preveri, ali je vhod oblike $0^n 1^n$ za neki $n \ge 0$, torej nekaj ničel, ki jim sledi enako število enic. Na koncu naj bo na traku `1` ali `0`, npr. `0011` ↦ `1`, `0101` ↦ `0`, `001` ↦ `0`.

## Različice Turingovih strojev


Na predavanjih je Turingov stroj peterica $(\Gamma, \Box, Q, q_0, \delta)$ s prehodno funkcijo $\delta : \Gamma \times Q \rightharpoonup \Gamma \times Q \times \{ \mathtt{L}, \mathtt{R} \}$.

7. Recimo, da lahko glava v koraku tudi ostane na mestu, torej da je prehodna funkcija oblike $\delta : \Gamma \times Q \rightharpoonup \Gamma \times Q \times \{ \mathtt{L}, \mathtt{N}, \mathtt{R} \}$. Pokažite, da lahko vsak tak stroj simuliramo z običajnim Turingovim strojem.

8. Turingov stroj s $k$ trakovi ima na vsakem traku svojo glavo. V enem koraku prebere znake pod vsemi glavami, na vsak trak zapiše nov znak in vsako glavo premakne levo ali desno.

    - Zapišite definicijo $k$-tračnega Turingovega stroja. Kakšnega tipa je prehodna funkcija?
    - Z besedami opišite dvotračni stroj, ki reši 6. nalogo. Koliko korakov naredi na vhodu dolžine $n$ v primerjavi z enotračnim strojem?
    - Pokažite, da lahko vsak $k$-tračni stroj simuliramo z enotračnim. Koliko počasnejša je simulacija?
