# Screenshots

Our `terraglyph` engine running *Scooby-Doo! Showdown in Ghost Town* — the engine's
own 640×480 output: a decoded `TGIFILE.ART` background with the gang and room
objects composited as sprites. This is the **complete room set** — every room the
engine enumerates from the disc's art.

> **These are our engine.** Every image below was captured from the engine itself
> actually running the game (headlessly, via its built-in `test_script` harness,
> against an original *Showdown* disc — the end-credit frames below are from a
> complete interactive playthrough of the Windows build), not from the original
> retail game. Each was verified by eye before committing. Provenance:
> [engine-shots/index.md](https://github.com/barefootbetters/terraglyph-engine/blob/main/docs/assets/screenshots/engine-shots/index.md).

## Screen map

How the screens connect. Every box below is one of the rooms in the galleries
that follow. The edges are the engine's **real exits** — extracted from the
engine itself (its `checkAllExits` and menu/chase self-checks), not hand-drawn —
so this doubles as architecture documentation. Node ids are the canonical
`ROOM_P**` numbers; labels are the room names. Source:
[`docs/diagrams/screen-map.mmd`](https://github.com/barefootbetters/terraglyph-engine/blob/main/docs/diagrams/screen-map.mmd).

```mermaid
flowchart TD
    %% ---------- Front end ----------
    LAUNCH([ScummVM launcher]):::fe --> TITLE[Title Screen]:::fe
    TITLE -->|intro plays| SIGNIN[Sign In]:::fe
    SIGNIN -->|play| DIFF[Difficulty]:::fe
    DIFF -->|Spooky / Spookier / Spooktacular| P01
    MENU[Main Menu]:::fe -->|New Mystery| SIGNIN
    MENU -->|Play = resume| P01
    MENU -->|Options| OPT[Options]:::fe
    OPT -->|exit| MENU
    MENU -->|Quit| QUIT([Quit]):::fe
    CREDITS[Credits]:::fe -->|end of game| SIGNIN

    %% ---------- Ghost Town ----------
    subgraph TOWN[Ghost Town]
        direction TB
        P01[Town Center]
        P01 <--> P03[Street 1]
        P03 <--> P02[Sheriff's Office]
        P02 <--> P07[Jail]
        P03 <--> P08[Post Office]
        P08 <--> P18[Tunnel - lit]
        P14[Tunnel - dark] --> P08
        P18 <--> P22[Boot Hill 2]
        P22 <--> P21[Boot Hill 1]
        P21 <--> P23[Boot Hill 3]
        P01 <--> P04[Street 2]
        P04 <--> P09[Railroad Station]
        P04 <--> P10[Front of General Store]
        P01 <--> P11[Street 3]
        P11 <--> P12[Saloon]
        P12 <--> P05[Stage]
        P05 <--> P06[Stage Trapdoor]
        P12 <--> P17[Hotel Hall]
        P17 <--> P20[Hotel Room]
        P12 --> P32[Pie Noon - minigame]
        P11 <--> P13[Bank]
        P13 <--> P16[Bank Vault]
        P16 --> SAFE[Open Safe]
        P19[Back Alley] <--> P16
        P19 --> P15[General Store Interior]
    end

    P01 -. accuse .-> SUSP[Suspect Chooser]:::fe
    SUSP -. back .-> P01

    %% ---------- The chase ----------
    P09 ==>|the chase begins| C1

    subgraph CHASE["The chase — a branching mine-cart ride (B rooms are track switches)"]
        direction LR
        C1[C1]
        B1[B1] -. switch .-> C4[C4 - oil can]
        B3[B3 - Dig Site fork] -. switch .-> C2[C2]
        B3 --> B2[B2]
        B2 <--> B2C[B2 close-up]
        B2 --> C3[C3]
        B6[B6 - fork to C4] -. switch .-> C5[C5]
        B6 --> B4[B4]
        B4 -. switch .-> C6[C6]
        B5[B5 - ranch] -. switch .-> C6
        B5 <--> CORRAL[Horseshoe Corral]
    end

    classDef fe fill:#2b2b40,stroke:#8a8ab0,color:#eaeaf5;
```

## Town & story

<table>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P01_Town_Center.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P01_Town_Center.png" width="280" alt="Town Center"></a><br><sub><i>Town Center — the hub</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P02_Sheriffs_Office.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P02_Sheriffs_Office.png" width="280" alt="Sheriff's Office"></a><br><sub><i>Sheriff's Office</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P03_Street1.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P03_Street1.png" width="280" alt="Street 1"></a><br><sub><i>Street 1</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P04_Street2.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P04_Street2.png" width="280" alt="Street 2"></a><br><sub><i>Street 2</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P05_Stage.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P05_Stage.png" width="280" alt="Stage"></a><br><sub><i>The theatre stage</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P06_Stage_Trapdoor.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P06_Stage_Trapdoor.png" width="280" alt="Stage Trapdoor"></a><br><sub><i>Stage — the trapdoor</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P07_Jail.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P07_Jail.png" width="280" alt="Jail"></a><br><sub><i>The jail</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P08_Post_Office.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P08_Post_Office.png" width="280" alt="Post Office"></a><br><sub><i>The post office</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P09_Railroad_Station.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P09_Railroad_Station.png" width="280" alt="Railroad Station"></a><br><sub><i>The R.R. depot</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P10_Front_Of_General_Store.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P10_Front_Of_General_Store.png" width="280" alt="Front of General Store"></a><br><sub><i>Outside the general store</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P11_Street3.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P11_Street3.png" width="280" alt="Street 3"></a><br><sub><i>Street 3 — saloon &amp; bank</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P12_Saloon.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P12_Saloon.png" width="280" alt="Saloon"></a><br><sub><i>The saloon</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P13_Bank.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P13_Bank.png" width="280" alt="Bank"></a><br><sub><i>The bank</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P15_General_Store_Interior.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P15_General_Store_Interior.png" width="280" alt="General Store Interior"></a><br><sub><i>General-store interior</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P16_Bank_Vault.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P16_Bank_Vault.png" width="280" alt="Bank Vault"></a><br><sub><i>The bank vault</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P17_Hotel_Hall.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P17_Hotel_Hall.png" width="280" alt="Hotel Hall"></a><br><sub><i>The hotel hall</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P18_Tunnel_Lit.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P18_Tunnel_Lit.png" width="280" alt="Tunnel"></a><br><sub><i>The lit tunnel</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P19_Back_Alley.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P19_Back_Alley.png" width="280" alt="Back Alley"></a><br><sub><i>The back alley</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P20_Hotel_Room.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P20_Hotel_Room.png" width="280" alt="Hotel Room"></a><br><sub><i>The hotel room</i></sub></td>
<td></td>
<td></td>
</tr>
</table>

## Boot Hill

<table>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P21_Boot_Hill1.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P21_Boot_Hill1.png" width="280" alt="Boot Hill 1"></a><br><sub><i>Boot Hill 1</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P22_Boot_Hill2.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P22_Boot_Hill2.png" width="280" alt="Boot Hill 2"></a><br><sub><i>Boot Hill 2 — the signpost</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P23_Boot_Hill3.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P23_Boot_Hill3.png" width="280" alt="Boot Hill 3"></a><br><sub><i>Boot Hill 3</i></sub></td>
</tr>
</table>

## Chase sequences

In chase order. Two of the B rooms are **track forks** where the rails split —
`B3` at the Dig Site, and `B6`, whose switch sends one track to `C4` (an oil-can
room that's easy to miss).

<table>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P40_Chase_Start.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P40_Chase_Start.png" width="280" alt="Chase start"></a><br><sub><i>Chase start — the locomotive at the depot</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P24_Chase_B1.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P24_Chase_B1.png" width="280" alt="Chase B1"></a><br><sub><i>B1 — the runaway mine cart</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P25_Chase_B2.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P25_Chase_B2.png" width="280" alt="Chase B2"></a><br><sub><i>B2</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P25A_Chase_B2_Closeup.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P25A_Chase_B2_Closeup.png" width="280" alt="Chase B2 close-up"></a><br><sub><i>B2 — close-up</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P26_Chase_B3.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P26_Chase_B3.png" width="280" alt="Chase B3"></a><br><sub><i>B3 — the Dig Site track fork</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P27_Chase_B4.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P27_Chase_B4.png" width="280" alt="Chase B4"></a><br><sub><i>B4 — the canyon trestle</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P28_Chase_B5.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P28_Chase_B5.png" width="280" alt="Chase B5"></a><br><sub><i>B5 — the ranch turn; win the ranch's horseshoe game for Scooby Snacks</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P29_Chase_B6.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P29_Chase_B6.png" width="280" alt="Chase B6"></a><br><sub><i>B6 — the track switch; one track leads to C4 (easy to miss)</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P33_Chase_C1.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P33_Chase_C1.png" width="280" alt="Chase C1"></a><br><sub><i>C1</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P37_Chase_C2.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P37_Chase_C2.png" width="280" alt="Chase C2"></a><br><sub><i>C2</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P38_Chase_C3.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P38_Chase_C3.png" width="280" alt="Chase C3"></a><br><sub><i>C3</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P39_Chase_C4.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P39_Chase_C4.png" width="280" alt="Chase C4"></a><br><sub><i>C4 — the oil can on the track (reached via the B6 fork)</i></sub></td>
</tr>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P34_Chase_C5.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P34_Chase_C5.png" width="280" alt="Chase C5"></a><br><sub><i>C5 — the spiral butte</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P35_Chase_C6.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P35_Chase_C6.png" width="280" alt="Chase C6"></a><br><sub><i>C6</i></sub></td>
<td></td>
</tr>
</table>

## Minigames &amp; more

<table>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P30_Horseshoe_Corral.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P30_Horseshoe_Corral.png" width="280" alt="Horseshoe Corral"></a><br><sub><i>Horseshoe-toss minigame</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P32_Pie_Noon.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P32_Pie_Noon.png" width="280" alt="Pie Noon"></a><br><sub><i>Pie Noon — the town square</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_Open_Safe.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_Open_Safe.png" width="280" alt="Open Safe"></a><br><sub><i>The open safe</i></sub></td>
</tr>
</table>

## Title &amp; menu

The engine renders the game's front-end too — these are UI screens, not rooms:

<table>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_Title_Screen.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_Title_Screen.png" width="280" alt="Title Screen"></a><br><sub><i>The title card</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/wiki/barefootbetters/terraglyph-engine/sign-in.png"><img src="https://raw.githubusercontent.com/wiki/barefootbetters/terraglyph-engine/sign-in.png" width="280" alt="Sign In"></a><br><sub><i>The Sign In screen — enter your name, then Play</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_Main_Menu.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_Main_Menu.png" width="280" alt="Main Menu"></a><br><sub><i>The main menu</i></sub></td>
</tr>
</table>

### End credits

The engine plays the game's end-credit crawl right through to the studio cards —
the gang composited beside the scrolling roll.

<table>
<tr>
<td align="center"><a href="https://raw.githubusercontent.com/wiki/barefootbetters/terraglyph-engine/credits-learning-company.png"><img src="https://raw.githubusercontent.com/wiki/barefootbetters/terraglyph-engine/credits-learning-company.png" width="280" alt="Credits — The Learning Company"></a><br><sub><i>The Learning Company</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/wiki/barefootbetters/terraglyph-engine/credits-crawl.png"><img src="https://raw.githubusercontent.com/wiki/barefootbetters/terraglyph-engine/credits-crawl.png" width="280" alt="Credits — the crawl"></a><br><sub><i>The crawl</i></sub></td>
<td align="center"><a href="https://raw.githubusercontent.com/wiki/barefootbetters/terraglyph-engine/credits-terraglyph.png"><img src="https://raw.githubusercontent.com/wiki/barefootbetters/terraglyph-engine/credits-terraglyph.png" width="280" alt="Credits — TerraGlyph Interactive Studios"></a><br><sub><i>TerraGlyph Interactive Studios — the engine's namesake</i></sub></td>
</tr>
</table>

For the reverse-engineering reference library — one frame per room captured from a
longplay of the **original** game, used as ground truth for the decoder — see
[showdown-screens](https://github.com/barefootbetters/terraglyph-engine/tree/main/docs/assets/screenshots/showdown-screens)
in the engine repo.

## Play guide

A short walkthrough of two linked rooms, in play order.

### Hotel Hall

1. **Unchain Artie Fackt** — free him from his chains.
2. **Get a clue from him** — once freed, he'll talk.
3. **Ride the mechanical bull** — Scooby rides it to knock loose the pump lever.
4. **Play the pie-fight game** — win it to earn Scooby Snacks.

### Stage room

Entry costs **2 Scooby Snacks** — earn them in the Hotel Hall pie fight first.

1. **Save Jenny Lariat.**
2. **Get a clue.**

### Sheriff's Office

1. **Use the pump handle** to get the key.
2. **Talk with Sheriff Chuck D. Wagon.**
3. **Answer his questions** — RG's is over the General Store; in Town Center, get the population sign and give it to the Sheriff.
4. **Get a clue.**

### Sheriff's jail

1. You need the **oil can** to open the jail cell.

### Jail Cell

Entry costs **2 Scooby Snacks**.

1. **Get the blanket** to cover the snakes.
2. **Scooby jumps on the bed** to find a tunnel that goes to the Post Office.

### Post Office

1. You need the **lantern** from the General Store.

### R.R. Depot

The depot with the three birds.

1. **Play the bells on the donkey** to wake up Gummy Bayer.
2. **Get the assignment** to find his teeth.
3. **Get a clue.**
4. **Open the R.R. chase.**

### R.R. Chase

1. **Find student I. C. Double**, then fix his artifact to earn a clue — the combination paper blows in for you to pick up.
2. **Ranch** — play horseshoes to earn Scooby Snacks.
3. **Get the oil can.**

### Bank

1. **Use the clock** to open the vault.
2. **Open the strong box** to get the false teeth.
3. You need the **combination to the safe** — the paper that blows in for you to pick up during the R.R. chase.

### Back Alley

From the Bank vault you reach the **Back Alley**, which leads to the General Store.

### General Store

Entry costs **2 Scooby Snacks**. **Throw the blanket over the snakes** to get in.

1. **Use the hammer** to remove the clock (used at the Bank vault).
2. **Get the lantern** — needed for the Post Office.
3. A **new tunnel** opens that goes to Boot Hill.

### Boot Hill

Entry costs **2 Scooby Snacks**.

1. **Pick the tombstone** the faceless rider was digging at — you spotted which one through the Saloon room window.
2. **Get the 5th clue** — the gold brick.

Then the **faceless rider** appears and **Fred captures him**, and **Officer Wyatt** arrives to close the case.

## See also

- [[Download and Install|Download-and-Install]] — play it yourself
- [Engine status](https://github.barefootbetters.com/terraglyph-engine/docs/reference/scummvm-wiki-scooby/) — what's playable
