# Elements
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>118 Elements - Atomic Structure</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    background: #050914;
    color: white;
    font-family: Arial, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    overflow: hidden;
}

h1 {
    margin: 20px 0 12px;
    font-size: 28px;
    color: #72e8ff;
}

.search {
    display: flex;
    gap: 8px;
    z-index: 20;
}

input {
    width: 280px;
    padding: 12px 15px;
    border: 1px solid #28758c;
    border-radius: 8px;
    background: #0c1525;
    color: white;
    font-size: 16px;
    outline: none;
}

button {
    padding: 12px 18px;
    border: 0;
    border-radius: 8px;
    background: #08a9d1;
    color: white;
    font-size: 16px;
    cursor: pointer;
}

#atom {
    position: relative;
    width: min(90vw, 700px);
    height: min(75vh, 700px);
    margin-top: 5px;
}

/* Nucleus */

.nucleus {
    position: absolute;
    width: 100px;
    height: 100px;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    border-radius: 50%;
    background: radial-gradient(circle, #fff09a 0%, #ff9d38 35%, #ff3d3d 100%);
    box-shadow:
        0 0 20px #ff7438,
        0 0 50px #ff3d3d,
        0 0 90px rgba(255,80,50,.5);
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 28px;
    font-weight: bold;
    z-index: 10;
}

/* Electron shell */

.shell {
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    border: 1px solid rgba(90, 220, 255, .42);
    border-radius: 50%;
    pointer-events: none;
}

/* Rotating electron orbit */

.orbit {
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
    border-radius: 50%;
    animation: rotate linear infinite;
}

@keyframes rotate {
    from {
        transform: translate(-50%, -50%) rotate(0deg);
    }

    to {
        transform: translate(-50%, -50%) rotate(360deg);
    }
}

/* Electron */

.electron {
    position: absolute;
    width: 13px;
    height: 13px;
    left: 50%;
    top: -6.5px;
    transform: translateX(-50%);
    border-radius: 50%;
    background: #73edff;
    box-shadow:
        0 0 7px #00eaff,
        0 0 18px #00cfff,
        0 0 30px rgba(0,220,255,.7);
}

/* Make electrons slightly larger on outer shells */

.orbit.outer .electron {
    width: 11px;
    height: 11px;
    top: -5.5px;
}

@media(max-width:600px) {
    h1 {
        font-size: 22px;
    }

    input {
        width: 210px;
    }

    #atom {
        width: 100vw;
        height: 70vh;
    }

    .nucleus {
        width: 75px;
        height: 75px;
        font-size: 22px;
    }
}
</style>
</head>

<body>

<h1>⚛ Atomic Structure</h1>

<div class="search">
    <input
        id="elementInput"
        list="elements"
        placeholder="Enter element or symbol"
        onkeydown="if(event.key==='Enter') showElement()"
    >

    <button onclick="showElement()">Show</button>
</div>

<datalist id="elements"></datalist>

<div id="atom">
    <div class="nucleus" id="nucleus">H</div>
</div>

<script>

/*
=========================================================
ALL 118 ELEMENTS
=========================================================

Format:

symbol : [electrons in shell 1, shell 2, shell 3...]

The shell distribution is used to create the
Bohr-style revolving electron model.
*/

const elements = {

H:  [1],
He: [2],

Li: [2,1],
Be: [2,2],
B:  [2,3],
C:  [2,4],
N:  [2,5],
O:  [2,6],
F:  [2,7],
Ne: [2,8],

Na: [2,8,1],
Mg: [2,8,2],
Al: [2,8,3],
Si: [2,8,4],
P:  [2,8,5],
S:  [2,8,6],
Cl: [2,8,7],
Ar: [2,8,8],

K:  [2,8,8,1],
Ca: [2,8,8,2],

Sc: [2,8,9,2],
Ti: [2,8,10,2],
V:  [2,8,11,2],
Cr: [2,8,13,1],
Mn: [2,8,13,2],
Fe: [2,8,14,2],
Co: [2,8,15,2],
Ni: [2,8,16,2],
Cu: [2,8,18,1],
Zn: [2,8,18,2],

Ga: [2,8,18,3],
Ge: [2,8,18,4],
As: [2,8,18,5],
Se: [2,8,18,6],
Br: [2,8,18,7],
Kr: [2,8,18,8],

Rb: [2,8,18,8,1],
Sr: [2,8,18,8,2],

Y:  [2,8,18,9,2],
Zr: [2,8,18,10,2],
Nb: [2,8,18,12,1],
Mo: [2,8,18,13,1],
Tc: [2,8,18,13,2],
Ru: [2,8,18,15,1],
Rh: [2,8,18,16,1],
Pd: [2,8,18,18],
Ag: [2,8,18,18,1],
Cd: [2,8,18,18,2],

In: [2,8,18,18,3],
Sn: [2,8,18,18,4],
Sb: [2,8,18,18,5],
Te: [2,8,18,18,6],
I:  [2,8,18,18,7],
Xe: [2,8,18,18,8],

Cs: [2,8,18,18,8,1],
Ba: [2,8,18,18,8,2],

La: [2,8,18,18,9,2],
Ce: [2,8,18,19,9,2],
Pr: [2,8,18,21,8,2],
Nd: [2,8,18,22,8,2],
Pm: [2,8,18,23,8,2],
Sm: [2,8,18,24,8,2],
Eu: [2,8,18,25,8,2],
Gd: [2,8,18,25,9,2],
Tb: [2,8,18,27,8,2],
Dy: [2,8,18,28,8,2],
Ho: [2,8,18,29,8,2],
Er: [2,8,18,30,8,2],
Tm: [2,8,18,31,8,2],
Yb: [2,8,18,32,8,2],
Lu: [2,8,18,32,9,2],

Hf: [2,8,18,32,10,2],
Ta: [2,8,18,32,11,2],
W:  [2,8,18,32,12,2],
Re: [2,8,18,32,13,2],
Os: [2,8,18,32,14,2],
Ir: [2,8,18,32,15,2],
Pt: [2,8,18,32,17,1],
Au: [2,8,18,32,18,1],
Hg: [2,8,18,32,18,2],

Tl: [2,8,18,32,18,3],
Pb: [2,8,18,32,18,4],
Bi: [2,8,18,32,18,5],
Po: [2,8,18,32,18,6],
At: [2,8,18,32,18,7],
Rn: [2,8,18,32,18,8],

Fr: [2,8,18,32,18,8,1],
Ra: [2,8,18,32,18,8,2],

Ac: [2,8,18,32,18,9,2],
Th: [2,8,18,32,18,10,2],
Pa: [2,8,18,32,20,9,2],
U:  [2,8,18,32,21,9,2],
Np: [2,8,18,32,22,9,2],
Pu: [2,8,18,32,24,8,2],
Am: [2,8,18,32,25,8,2],
Cm: [2,8,18,32,25,9,2],
Bk: [2,8,18,32,27,8,2],
Cf: [2,8,18,32,28,8,2],
Es: [2,8,18,32,29,8,2],
Fm: [2,8,18,32,30,8,2],
Md: [2,8,18,32,31,8,2],
No: [2,8,18,32,32,8,2],
Lr: [2,8,18,32,32,8,3],

Rf: [2,8,18,32,32,10,2],
Db: [2,8,18,32,32,11,2],
Sg: [2,8,18,32,32,12,2],
Bh: [2,8,18,32,32,13,2],
Hs: [2,8,18,32,32,14,2],
Mt: [2,8,18,32,32,15,2],
Ds: [2,8,18,32,32,17,1],
Rg: [2,8,18,32,32,18,1],
Cn: [2,8,18,32,32,18,2],
Nh: [2,8,18,32,32,18,3],
Fl: [2,8,18,32,32,18,4],
Mc: [2,8,18,32,32,18,5],
Lv: [2,8,18,32,32,18,6],
Ts: [2,8,18,32,32,18,7],
Og: [2,8,18,32,32,18,8]
};


/*
=========================================================
ELEMENT NAMES
=========================================================
*/

const names = {

H:"Hydrogen",
He:"Helium",
Li:"Lithium",
Be:"Beryllium",
B:"Boron",
C:"Carbon",
N:"Nitrogen",
O:"Oxygen",
F:"Fluorine",
Ne:"Neon",
Na:"Sodium",
Mg:"Magnesium",
Al:"Aluminium",
Si:"Silicon",
P:"Phosphorus",
S:"Sulfur",
Cl:"Chlorine",
Ar:"Argon",
K:"Potassium",
Ca:"Calcium",
Sc:"Scandium",
Ti:"Titanium",
V:"Vanadium",
Cr:"Chromium",
Mn:"Manganese",
Fe:"Iron",
Co:"Cobalt",
Ni:"Nickel",
Cu:"Copper",
Zn:"Zinc",
Ga:"Gallium",
Ge:"Germanium",
As:"Arsenic",
Se:"Selenium",
Br:"Bromine",
Kr:"Krypton",
Rb:"Rubidium",
Sr:"Strontium",
Y:"Yttrium",
Zr:"Zirconium",
Nb:"Niobium",
Mo:"Molybdenum",
Tc:"Technetium",
Ru:"Ruthenium",
Rh:"Rhodium",
Pd:"Palladium",
Ag:"Silver",
Cd:"Cadmium",
In:"Indium",
Sn:"Tin",
Sb:"Antimony",
Te:"Tellurium",
I:"Iodine",
Xe:"Xenon",
Cs:"Cesium",
Ba:"Barium",
La:"Lanthanum",
Ce:"Cerium",
Pr:"Praseodymium",
Nd:"Neodymium",
Pm:"Promethium",
Sm:"Samarium",
Eu:"Europium",
Gd:"Gadolinium",
Tb:"Terbium",
Dy:"Dysprosium",
Ho:"Holmium",
Er:"Erbium",
Tm:"Thulium",
Yb:"Ytterbium",
Lu:"Lutetium",
Hf:"Hafnium",
Ta:"Tantalum",
W:"Tungsten",
Re:"Rhenium",
Os:"Osmium",
Ir:"Iridium",
Pt:"Platinum",
Au:"Gold",
Hg:"Mercury",
Tl:"Thallium",
Pb:"Lead",
Bi:"Bismuth",
Po:"Polonium",
At:"Astatine",
Rn:"Radon",
Fr:"Francium",
Ra:"Radium",
Ac:"Actinium",
Th:"Thorium",
Pa:"Protactinium",
U:"Uranium",
Np:"Neptunium",
Pu:"Plutonium",
Am:"Americium",
Cm:"Curium",
Bk:"Berkelium",
Cf:"Californium",
Es:"Einsteinium",
Fm:"Fermium",
Md:"Mendelevium",
No:"Nobelium",
Lr:"Lawrencium",
Rf:"Rutherfordium",
Db:"Dubnium",
Sg:"Seaborgium",
Bh:"Bohrium",
Hs:"Hassium",
Mt:"Meitnerium",
Ds:"Darmstadtium",
Rg:"Roentgenium",
Cn:"Copernicium",
Nh:"Nihonium",
Fl:"Flerovium",
Mc:"Moscovium",
Lv:"Livermorium",
Ts:"Tennessine",
Og:"Oganesson"
};


/*
=========================================================
CREATE SEARCH LIST
=========================================================
*/

const datalist = document.getElementById("elements");

Object.keys(elements).forEach(symbol => {

    const option = document.createElement("option");

    option.value = symbol;
    option.label = names[symbol];

    datalist.appendChild(option);

});


/*
=========================================================
FIND ELEMENT
=========================================================
*/

function findElement(input) {

    input = input.trim().toLowerCase();

    // Search by symbol
    for (const symbol of Object.keys(elements)) {

        if (symbol.toLowerCase() === input) {
            return symbol;
        }

    }

    // Search by name
    for (const symbol of Object.keys(names)) {

        if (names[symbol].toLowerCase() === input) {
            return symbol;
        }

    }

    return null;
}


/*
=========================================================
CREATE ATOM
=========================================================
*/

function createAtom(symbol) {

    const atom = document.getElementById("atom");

    // Remove previous shells and electrons
    atom.querySelectorAll(".shell, .orbit").forEach(element => {
        element.remove();
    });

    const shells = elements[symbol];

    document.getElementById("nucleus").textContent = symbol;


    /*
    Size of each shell.

    More shells = smaller spacing so that all 7 shells
    fit on the screen.
    */

    const maxShells = shells.length;

    const baseSize =
        Math.min(
            540 / maxShells,
            95
        );


    shells.forEach((electronCount, shellIndex) => {

        const shellNumber = shellIndex + 1;

        const size =
            baseSize * shellNumber * 1.35;


        /*
        Shell circle
        */

        const shell = document.createElement("div");

        shell.className = "shell";

        shell.style.width = size + "px";
        shell.style.height = size + "px";

        atom.appendChild(shell);


        /*
        Rotating orbit
        */

        const orbit = document.createElement("div");

        orbit.className = "orbit";

        if (shellNumber >= 5) {
            orbit.classList.add("outer");
        }

        orbit.style.width = size + "px";
        orbit.style.height = size + "px";


        /*
        Inner electrons move faster.
        Outer electrons move slower.
        */

        orbit.style.animationDuration =
            (3.5 + shellNumber * 1.2) + "s";


        /*
        Alternate rotation direction
        */

        if (shellNumber % 2 === 0) {
            orbit.style.animationDirection = "reverse";
        }


        atom.appendChild(orbit);


        /*
        Place electrons evenly around shell.
        */

        for (let i = 0; i < electronCount; i++) {

            const electron = document.createElement("div");

            electron.className = "electron";

            const angle =
                (360 / electronCount) * i;

            electron.style.transform =
                `translateX(-50%) rotate(${angle}deg)`;

            orbit.appendChild(electron);
        }

    });

}


/*
=========================================================
SHOW ELEMENT
=========================================================
*/

function showElement() {

    const input =
        document.getElementById("elementInput").value;

    const symbol = findElement(input);

    if (!symbol) {

        alert("Enter a valid element name or symbol.");

        return;
    }

    createAtom(symbol);
}


/*
=========================================================
DEFAULT ELEMENT
=========================================================
*/

createAtom("C");

document.getElementById("elementInput").value = "Carbon";

</script>

</body>
</html>
