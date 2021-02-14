# Proces 
Hier vind je het proces van CSS To the Rescue door de weken heen.

![Foto1](https://user-images.githubusercontent.com/60625329/107022304-7e3b1c80-67a5-11eb-941d-c5926592a7d6.jpg)

De rubiks is een kubus van 3x3, waarbij iedere kant van de kubus een eigen kleur heeft.
De blokjes moeten een vierkant zijn met precies dezelfde kleuren als de kubus.

## Kubus tekenen doormiddel van Custom Properties


```css

```
<details>
<summary>Before</summary>
Elk blokje had nu een transform nodig waardoor de regels lang on onoverzichtelijk waren

```css
 
```
</details>



### After
Elk blokje heeft nu toegang tot 1 transform formule, waarbij ieder specifiek blokje enkel de nodige custom propertie waardes krijgt
```css
main>div>div {
    transform: rotateX(var(--rotateX, 0)) rotateY(var(--rotateY, 0)) rotateZ(var(--rotateZ, 0)) translateX(calc(var(--x)*var(--size))) translateY(calc(var(--y)*var(--size))) translateZ(calc(var(--z)*var(--size)))
}
.one-1 {
    --x: -1;
    --y: -1;
    --z: 1;
}
/*(...)*/
.three-9 {
    --x: 1;
    --y: 1;
    --z: -1;
}
```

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

### After
