# Higher Range Outer Totalistic (HROT)

HROT rules are outer totalistic rules that make use of neighbourhoods with range larger than 1. <br>
CAViewer supports arbitrary neighbourhoods via the [CoordCA format](https://github.com/saka29/CoordCA#rule-format) (Specify with N@). <br>
CAViewer also supports arbitary weighted neighbourhoods & state weights via the [LifeViewer format](https://conwaylife.com/forums/viewtopic.php?f=3&t=1622&start=1677) (Specify with NW).<br>
In addition, weighted rules up to range 2 can be specified in the neighbourhood selector in the HROT rule dialog. <br>

####  Supported / Planned Named HROT Neighbourhoods
- [x] Asterisk (A)
- [x] Checkerboard (B)
- [x] Aligned Checkerboard (b)
- [x] Circular (C)
- [ ] Triangular Neighbourhood on Triangular Grid (D)
- [x] Gaussian Weighted Neighbourhood (G)
- [x] Hexagonal (H)
- [ ] Triangular Moore (L)
- [x] Moore (M)
- [x] Von Neumann (N)
- [ ] Triangular Neighbourhood on Hexagonal Grid (T)
- [x] Saltire (X)
- [x] Euclidean (2)
- [x] Tripod (3)
- [ ] Hexagram (6)
- [x] Star (*)
- [x] Cross (+)
- [x] Hash (#)
- [x] CoordCA Format (Custom Neighbourhoods @)
- [ ] LifeViewer Format (Weighted Neighbourhoods W)
- [ ] LifeViewer Format (State Weights W)

Use N@ with no extra hex digits if you specify the neighbourhood / state weights in the neighbourhood / state weights selector.

#### How do (weighted) neighbourhoods work?
Take this neighbourhood as an example:
```
0,0,1,0,0
0,1,1,1,0
1,1,x,1,1
0,1,1,1,0
0,0,1,0,0
```

If the cells around it are in this configuration:
```
0,0,1,0,1
1,0,1,0,0
0,1,x,1,0
0,1,1,1,0
0,0,0,0,1
```

Then, the cell has 7 neighbours as 7 cells coincide with the '1's on the neighbourhood.

Now what if I had this weighted neighbourhood and the same configuration:
```
0,0,-1,0,0
0,1,1,1,0
-1,1,x,1,-1
0,1,1,1,0
0,0,-1,0,0
```

Then the cell would have a neighbourhood sum of `6 * 1 + 1 * -1 = 5`.

For multi-state rules such as generations, state weights can also be used. <br>
The cell will be added to the neighbourhood sum with a value of `neighbourhood weight * state weight`. <br>

Alive cells in 2-state rules have a state weight of 1 and dead cells have a state weight of 0. <br>

#### Rule Format
Weights should be expressed in this format in RLE files as comments (ensure the use of #R)
```
#R 1 2 3 2 1
#R 2 4 6 4 2
#R 3 6 9 6 3
#R 2 4 6 4 2
#R 1 2 3 2 1
```

State weights are placed below neighbourhood weights and are written as follows. <br>
The first number represents the state weight of the 0th state and so on.
```
#R 0 1 0 0 2 -1 0 0
```

So a RLE file for a weighted rule should look like this:
```
#R 0 0 1 0 0 
#R 0 1 2 1 0 
#R 1 2 0 2 1 
#R 0 1 2 1 0 
#R 0 0 1 0 0
x = 2, y = 2, rule = R2,C2,S2-3,B4,7-8,N@
o$bo!
```

This only applies to pattern files. <br>
For neighbourhood weights in the rule dialog, use the neighbourhood weight selector or express weighted rules with `NW` and the [LifeViewer format](https://conwaylife.com/forums/viewtopic.php?f=3&t=1622&start=1677).

## 2 state
* Cells have 2 states, dead and alive. <br>
* Cells are born (turn from dead to alive) if they have X neighbours and X is in birth. <br>
* Cells stay alive if they have X neighbours and X is in survival. <br>
* If not, the cell dies (turn from alive to dead). <br>

B0 rules are supported via emulation by alternating rules. See [this](http://golly.sourceforge.net/Help/Algorithms/QuickLife.html) for information on the alternating rules are generated.

Apgtable generation is supported for normal rules, B0 rules and weighted rules. <br>
Note that the generated apgtables for weighted rules can be several gigabytes in size if you are using a large neighbourhood like R2 Moore.

The code that simulates HROT rules can be found [here](https://github.com/jedlimlx/Cellular-Automaton-Viewer/blob/master/src/main/java/sample/model/rules/HROT.java).

#### Rulestring format
R\<range\>,C2,S\<survival\>,B\<birth\>,N\<neighbourhood\> <br>
R\<range\>,C2,S\<survival\>,B\<birth\>,N@\<CoordCA\> <br>
R\<range\>,C2,S\<survival\>,B\<birth\>,NW\<LifeViewer\> <br>

#### Sample Rules

| Name | Character | Rulestring | Description | 
| ------------- | ------------- | ------------- | ------------- |
| [DuopletLife](https://github.com/jedlimlx/Cellular-Automaton-Viewer/blob/master/rules/HROT/R2,C2,S2-3,B4,7-8,NW0010001210120210121000100/DESCRIPTION.md) | Chaotic | R2,C2,S2-3,B4,7-8,NW0010001210120210121000100 | A weird rule with an overabundance of P2 duoplets. Has some oscillators as well as a 2c/8d, 4c/16d, c/13o spaceships and a 5c/10d duoplet puffer. Can someone corderise the puffer? |
| [?](https://github.com/jedlimlx/Cellular-Automaton-Viewer/blob/master/rules/HROT/R2,C2,S4,6-7,22-24,B6-7,13-14,18-19,22,NM/DESCRIPTION.md) | Chaotic | R2,C2,S4,6-7,22-24,B6-7,13-14,18-19,22,NM  | An active rule that has a common P38 oscillator and a glide-symmetric 4c/16o. It also has a sparky 4c/27d which has yet to be turned into a rake / puffer. The P38 oscillator can also hassle still lives and form non-trivial oscillators such as the P152. |
| [?](https://github.com/jedlimlx/Cellular-Automaton-Viewer/blob/master/rules/HROT/R3,C2,S6-9,B7-10,NB/DESCRIPTION.md) | Chaotic | R3,C2,S6-9,B7-10,NB  | An active checkerboard rule with 2 common photons and common P4 oscillators. Has P1 & P2 photons as well as a 2c/10o spaceship. |

## Generations
Generations rules are a multistate generalization of 2 state rules in which live cells can exist in different states, and cells that would die in a 2-state cellular automaton instead advance to the next state.

The name "Generations" is due to the conceptualisation of this process as cells "getting older" before eventually dying

* A dead cell
   * Will become alive if it has X neighbours and X is in birth.
   * If not, it stays dead.
* A living cell
   * Will stay alive if it has X neighbours and X is in survival.
   * If not, it advances to state 2 in the next generation of the pattern.
* A cell in state m ≥ 2 will advance to state ((m + 1) mod n) in the next generation of the pattern.

State weights can also be used with generations rules. By default, all states have a state weight of 0 except the alive state. <br>
This extension of generations rules is known as [Weighted Generations](http://www.mirekw.com/ca/rullex_wgen.html).

The code that simulates HROT Generations rules can be found [here](https://github.com/jedlimlx/Cellular-Automaton-Viewer/blob/master/src/main/java/sample/model/rules/HROTGenerations.java).

#### Rulestring format
R\<range\>,C\<states\>,S\<survival\>,B\<birth\>,N\<neighbourhood\> <br>
R\<range\>,C\<states\>,S\<survival\>,B\<birth\>,N@\<CoordCA\> <br>
R\<range\>,C\<states\>,S\<survival\>,B\<birth\>,NW\<Neighbourhood Weights\> <br>
R\<range\>,C\<states\>,S\<survival\>,B\<birth\>,NW\<Neighbourhood Weights\>,\<State Weights\> <br>

# Isotropic Non-Totalistic (INT)
Support for INT rules is planned.

#### Supported / Planned INT Neighbourhoods
- [ ] Range 1 Moore Isotropic Non-Totalistic
- [ ] Range 1 Hexagonal Isotropic Non-Totalistic
- [ ] Range 2 Von Neumann Isotropic Non-Totalistic
- [ ] Range 2 Checkerboard Isotropic Non-Totalistic
- [ ] Range 2 Far Corners Isotropic Non-Totalistic
- [ ] Range 2 Far Edges Isotropic Non-Totalistic
- [ ] Range 2 Knight Life Isotropic Non-Totalistic
- [ ] Range 2 Cross Isotropic Non-Totalistic
- [ ] Range 3 Cross Isotropic Non-Totalistic
