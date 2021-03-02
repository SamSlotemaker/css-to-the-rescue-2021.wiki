Hier vind je het proces van CSS To the Rescue door de weken heen.

### Schetsen
De schetsen die ik gemaakt heb om de kubus uit te denken kun je [hier](https://github.com/SamSlotemaker/css-to-the-rescue-2021/wiki/Schetsen) vinden

# Proces
De rubiks is een kubus van 3x3, waarbij iedere kant van de kubus een eigen kleur heeft.
De blokjes moeten een vierkant zijn met precies dezelfde kleuren als de kubus.

## Kubus tekenen doormiddel van Custom Properties

<details>
<summary>Before</summary>
Elk blokje had nu een transform nodig waardoor de regels lang on onoverzichtelijk waren

```css
 
/* bovenste rij */
main>div>div:nth-of-type(1) {
    transform: rotateY(0deg) translateZ(calc(var(--size)*-1))
}

main>div>div:nth-of-type(2) {
    transform: rotateY(0deg) translateZ(calc(var(--size)*-1)) translateX(var(--size))
}

main>div>div:nth-of-type(3) {
    transform: rotateY(0deg) translateZ(calc(var(--size)*-1)) translateX(calc(var(--size)*2))
}

main>div>div:nth-of-type(4) {
    /* niks, eerste blok 2e rij staat goed */
    /* transform: rotateY(0deg) translate(0); */
    transform: translate(0, 0);
}

main>div>div:nth-of-type(5) {
    transform: rotateY(0deg) translateX(var(--size))
}

main>div>div:nth-of-type(6) {
    transform: rotateY(0deg) translateX(calc(var(--size)*2))
}

main>div>div:nth-of-type(7) {
    transform: rotateY(0deg) translateZ(calc(var(--size)))
}

main>div>div:nth-of-type(8) {
    transform: rotateY(0deg) translateZ(calc(var(--size))) translateX(var(--size))
}

main>div>div:nth-of-type(9) {
    transform: rotateY(0deg) translateZ(calc(var(--size))) translateX(calc(var(--size)*2))
}

/* middelste rij */
main>div>div:nth-of-type(10) {
    transform: translateY(var(--size)) translateZ(calc(var(--size)*-1))
}

main>div>div:nth-of-type(11) {
    transform: translateX(var(--size)) translateY(var(--size)) translateZ(calc(var(--size)*-1))
}

main>div>div:nth-of-type(12) {
    transform: translateX(calc(var(--size)*2)) translateY(var(--size)) translateZ(calc(var(--size)*-1))
}

main>div>div:nth-of-type(13) {
    transform: translateY(var(--size))
}

main>div>div:nth-of-type(14) {
    transform: translateX(var(--size)) translateY(var(--size))
}

main>div>div:nth-of-type(15) {
    transform: translateX(calc(var(--size)*2)) translateY(var(--size))
}

main>div>div:nth-of-type(16) {
    transform: translateZ(calc(var(--size))) translateY(var(--size))
}

main>div>div:nth-of-type(17) {
    transform: translateZ(calc(var(--size))) translateX(var(--size)) translateY(var(--size))
}

main>div>div:nth-of-type(18) {
    transform: translateZ(calc(var(--size))) translateX(calc(var(--size)*2)) translateY(var(--size))
}

/* onderste rij */
main>div>div:nth-of-type(19) {
    transform: translateY(calc(var(--size)*2)) translateZ(calc(var(--size)*-1))
}

main>div>div:nth-of-type(20) {
    transform: translateY(calc(var(--size)*2)) translateX(var(--size)) translateZ(calc(var(--size)*-1))
}

main>div>div:nth-of-type(21) {
    transform: translateY(calc(var(--size)*2)) translateX(calc(var(--size)*2)) translateZ(calc(var(--size)*-1))
}

main>div>div:nth-of-type(22) {
    transform: translateY(calc(var(--size)*2))
}

main>div>div:nth-of-type(23) {
    transform: translateY(calc(var(--size)*2)) translateX(var(--size))
}

main>div>div:nth-of-type(24) {
    transform: translateY(calc(var(--size)*2)) translateX(calc(var(--size)*2))
}

main>div>div:nth-of-type(25) {
    transform: translateY(calc(var(--size)*2)) translateZ(calc(var(--size)))
}

main>div>div:nth-of-type(26) {
    transform: translateY(calc(var(--size)*2)) translateZ(calc(var(--size))) translateX(var(--size))
}

main>div>div:nth-of-type(27) {
    transform: translateY(calc(var(--size)*2)) translateZ(calc(var(--size))) translateX(calc(var(--size)*2))
}
```
</details>



<details>
<summary>After</summary>
Elk blokje heeft nu toegang tot 1 transform formule, waarbij ieder specifiek blokje enkel de nodige custom propertie waardes krijgt

```css

main>div>div {
    transform: rotateX(var(--rotateX, 0)) rotateY(var(--rotateY, 0)) rotateZ(var(--rotateZ, 0)) translateX(calc(var(--x)*var(--size))) translateY(calc(var(--y)*var(--size))) translateZ(calc(var(--z)*var(--size)))
}

/* bovenste rij */
.one-1 {
    --x: -1;
    --y: -1;
    --z: 1;
}

.one-2 {
    --x: 0;
    --y: -1;
    --z: 1;
}

.one-3 {
    --x: 1;
    --y: -1;
    --z: 1;
}

.one-4 {
    --x: -1;
    --y: 0;
    --z: 1;
}

.one-5 {
    --x: 0;
    --y: 0;
    --z: 1;
}

.one-6 {
    --x: 1;
    --y: 0;
    --z: 1;
}

.one-7 {
    --x: -1;
    --y: 1;
    --z: 1;
}

.one-8 {
    --x: 0;
    --y: 1;
    --z: 1;
}

.one-9 {
    --x: 1;
    --y: 1;
    --z: 1;
}

/* middelste rij */
.two-1 {
    --x: -1;
    --y: -1;
    --z: 0;
}

.two-2 {
    --x: 0;
    --y: -1;
    --z: 0;
}

.two-3 {
    --x: 1;
    --y: -1;
    --z: 0;
}

.two-4 {
    --x: -1;
    --y: 0;
    --z: 0;
}

.two-5 {
    --x: 0;
    --y: 0;
    --z: 0;

}

.two-6 {
    --x: 1;
    --y: 0;
    --z: 0;
}

.two-7 {
    --x: -1;
    --y: 1;
    --z: 0;
}

.two-8 {
    --x: 0;
    --y: 1;
    --z: 0;
}

.two-9 {
    --x: 1;
    --y: 1;
    --z: 0;
}

/* onderste rij */
.three-1 {
    --x: -1;
    --y: -1;
    --z: -1;
}

.three-2 {
    --x: 0;
    --y: -1;
    --z: -1;
}

.three-3 {
    --x: 1;
    --y: -1;
    --z: -1;
}

.three-4 {
    --x: -1;
    --y: 0;
    --z: -1;
}

.three-5 {
    --x: 0;
    --y: 0;
    --z: -1;
}

.three-6 {
    --x: 1;
    --y: 0;
    --z: -1;
}

.three-7 {
    --x: -1;
    --y: 1;
    --z: -1;
}

.three-8 {
    --x: 0;
    --y: 1;
    --z: -1;
}

.three-9 {
    --x: 1;
    --y: 1;
    --z: -1;
}
```
</details>

## Rotate d.m.v. custom properties
<details>
<summary>Before</summary>

```css
 main>div>div:nth-of-type(1) {
        transform: rotateY(90deg) translateZ(calc(var(--size)*-1))
    }

    main>div>div:nth-of-type(2) {
        transform: rotateY(90deg) translateZ(calc(var(--size)*-1)) translateX(var(--size))
    }

    main>div>div:nth-of-type(3) {
        transform: rotateY(90deg) translateZ(calc(var(--size)*-1)) translateX(calc(var(--size)*2))
    }

    main>div>div:nth-of-type(4) {
        /* niks, eerste blok 2e rij staat goed */
        transform: rotateY(90deg) translate(0, 0);
    }

    main>div>div:nth-of-type(5) {
        transform: rotateY(90deg) translateX(var(--size));
    }

    main>div>div:nth-of-type(6) {
        transform: rotateY(90deg) translateX(calc(var(--size)*2))
    }

    main>div>div:nth-of-type(7) {
        transform: rotateY(90deg) translateZ(calc(var(--size)))
    }

    main>div>div:nth-of-type(8) {
        transform: rotateY(90deg) translateZ(calc(var(--size))) translateX(var(--size))
    }

    main>div>div:nth-of-type(9) {
        transform: rotateY(90deg) translateZ(calc(var(--size))) translateX(calc(var(--size)*2))
    }
```
</details>

<details>
<summary>After</summary>
Enkel de custom properties hoeven te worden aangepast, wat bij het roteren een enorme hoeveelheid code scheelt. 

```css
   /* bovenste rij */
    .one-1,
    .one-2,
    .one-3,
    .one-4,
    .one-5,
    .one-6,
    .one-7,
    .one-8,
    .one-9 {
        --rotateZ: 90deg;
    }
}
```
</details>

### toevoegen van border radius
De border radius Kan niet op de gewone span elementen, omdat deze dan kleiner worden en de kubus hierdoor niet meer solide is. Daarom heeft ieder span element nu een before pseudoelement, dat even groot is als de span. De span heeft alle informatie, en de before krijgt enkel de border radius en de juiste kleur. 
```css
main>div>div>span::before {
    content: "";
    border-radius: calc(var(--size)/8);
    width: 100%;
    height: 100%;
    background-color: red;
    position: absolute;
}

main>div>div>span:nth-of-type(1):before {
    background-color: var(--white);
}

```

### Toevoegen img's aan walls
Afbeelding op de 6e span van eerste 9 divs (blauwe voorkant)
ophalen 6e span van eerste 9e divs wanneer checkbox valid is: 
```css
input[type="checkbox"]:nth-of-type(3):valid~div>div:nth-of-type(-n+9)>span:nth-of-type(6) {
    background-image: url('./images/eiffel.png');
    background-size: calc(var(--size)*3);
}
```
Afbeelding positie veranderen per blokje:
```css
input[type="checkbox"]:nth-of-type(3):valid~div>.one-2>span:nth-of-type(6) {
    background-position: calc(var(--size)*-1) 0px;
}
```

### Rotating logo (animation pause)
Animatie staat standaard op heading, maar gepauseerd
```css
h1 {
    transform-style: preserve-3d;
    display: inline-block;
    position: absolute;
    top: 4em;
    left: 2em;
    cursor: pointer;
    animation: testRotate2 3s linear infinite;
    animation-play-state: paused;
}
```
Op hover veranderd de playstate naar running, en zal dus weer pauzeren wanneer de muis er af gehaald wordt
```cs 
h1:hover {
    animation-play-state: running;
}
```

### rotating cubic gradient
Het roteren van een gradient, op een 'speciale' manier. Je kunt de background property niet animeren, en op deze manier, via een houdini api, kun je wel de waardes binnenin de gradient animeren. Omdat css niet perse snapt welke waarde een variabele heeft, moet je deze eerst 'aanmaken' doormiddel van @property. Css snapt dan dat er een hoek geanimeerd wordt. Hierdoor verandert nu steeds de beginhoek van de gradient waardoor je een draaiend effect krijgt.
```css
input[type="checkbox"]:nth-of-type(4):valid~section>div>div:nth-of-type(n+16)>span:nth-of-type(3) {
    --aantalPunten: 30;
    --kleur1: green;
    --kleur2: rgb(1, 51, 1);
    --hoek: calc(360deg/var(--aantalPunten));
    background-image: repeating-conic-gradient(from var(--rotateDeg) at 50% 50%,
            var(--kleur1) calc(var(--hoek)*1) calc(var(--hoek)*2),
            var(--kleur2) calc(var(--hoek)*2) calc(var(--hoek)*3));
    background-size: calc(var(--size)*3) calc(var(--size)*3);
    animation: rotatingGradient 8s linear normal infinite;
}

/* turn with houdini @property */
@property --rotateDeg {
    syntax: '<angle>';
    inherits: false;
    initial-value: 0turn;
}

@keyframes rotatingGradient {
    0% {
        --rotateDeg: 0turn;
    }

    100% {
        --rotateDeg: -1turn;
    }
}
```

### Gezicht toevoegen
Gezicht toevoegen op de voorkant van de kubus, dus ook weer een 3d translate zodat het gezicht naar voren komt, x1.5 en een beetje
```css
transform: translateZ(calc((var(--size)*1.53)));
```

### Accessibility op input checkboxes 
Toevoegen van borders zodat het ook toegankelijk is met toetsenbord
```css
 input[type="checkbox"]:focus+label {
    border: var(--lightOrange) 3px solid;
}

input[type="checkbox"]:checked:focus+label {
    border: white 3px solid;
}
```

### schaduw onder de kubus 
om een floating effect te creeeren heb ik een schaduw gemaakt onder de kubus, dit heb ik met een nieuw element gedaan omdat de 3d omgeving van de kubus een gewone schaduw niet zou trekken
```css 
main>span {
    display: block;
    width: calc(var(--size)*3);
    position: absolute;
    top: 75%;
    left: 50%;
    transform: translate(-50%, -50%);
    height: 10px;
    box-shadow: 0 100px 60px 8px rgb(0 0 0);
    animation: boxShadow 6s linear infinite;
    transition: .3s ease-in-out;
} 
```

### BOOOOOM animatie
Om een boom animatie te creeeren heb ik verschillende 'explosie' wolkjes gemaakt, die de ontploffing moeten voorstellen
ze beginnen verstopt, doormiddel van een clippath:
```css
 clip-path: polygon(50% 50%, 50% 50%, 50% 50%, 50% 50%, 50% 50%, 50% 50%, 50% 50%, 50% 50%, 50% 50%, 50% 50%);
```
En tijdens de animatie verschijnen ze:
```css
  clip-path: polygon(63% 4%, 66% 37%, 99% 39%, 80% 63%, 83% 87%, 49% 79%, 10% 86%, 32% 57%, 2% 35%, 35% 27%);
```

In de formule die de cubies positioneert heb ik een extra factor toegevoegd, die vermenigvuldigd met de explosie factor (standaard 1).
```css
    transform: rotateY(var(--rotateY, 0)) rotateX(var(--rotateX, 0)) rotateZ(var(--rotateZ, 0)) translateX(calc(var(--x)*var(--size)*var(--explode))) translateY(calc(var(--y)*var(--size)*var(--explode))) translateZ(calc(var(--z)*var(--size)*var(--explode)))
```

Wanneer de explosie plaatsvindt verandert de factor van 1 naar 10 om de cubies uit elkaar te laten spatten
```css
main>section>div>div {
        --explode: 10;
    }
```

De cubies die in het midden staan, worden vermenigvuldigd met 10*1, dus verplaatsen niet. Hierdoor geef ik deze een extra rotate zodat ze niet stilstaan.
```css
.one-5,
.two-5,
.three-5 {
   --rotateZ: 90deg;
   --rotateY: 90deg;
   --rotateX: 90deg;
    }
```


