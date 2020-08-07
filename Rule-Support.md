## Higher Range Outer Totalistic (HROT)

HROT rules are outer totalistic rules that make use of neighbourhoods with range larger than 1. <br>
CAViewer supports arbitrary neighbourhoods via the [CoordCA format](https://github.com/saka29/CoordCA#rule-format) (Specify with N@). <br>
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
0, 0,-1,0,0
0, 1,1,1,0
-1,1,x,1,-1
0,1,1,1,0
0,0,-1,0,0
```

Then the cell would have a neighbourhood sum of `6 * 1 + 1 * -1 = 5`.

### 2 state
Cells have 2 states, dead and alive. <br>
Cells are born (turn from dead to alive) if they have X neighbours and X is in birth. <br>
Cells stay alive if they have X neighbours and X is in survival. <br>
If not, the cell dies (turn from alive to dead). <br>

B0 rules are supported via emulation by alternating rules. See [this](http://golly.sourceforge.net/Help/Algorithms/QuickLife.html) for information on the alternating rules are generated.

Apgtable generation is supported for normal rules, B0 rules and weighted rules. <br>
Note that the generated apgtables for weighted rules can be several gigabytes in size if you are using a large neighbourhood like R2 Moore.

The code that simulates HROT rules can be found [here](https://github.com/jedlimlx/Cellular-Automaton-Viewer/blob/master/src/main/java/sample/model/rules/HROT.java).

#### Rulestring format:
R\<range\>,C2,S\<survival\>,B\<birth\>,N\<neighbourhood\> <br>
R\<range\>,C2,S\<survival\>,B\<birth\>,N@\<CoordCA\>

### Generations
Generations rules are a multistate generalization of 2 state rules in which live cells can exist in different states, and cells that would die in a 2-state cellular automaton instead advance to the next state.

The name "Generations" is due to the conceptualisation of this process as cells "getting older" before eventually dying.

* A dead cell
   * Will become alive if it has X neighbours and X is in birth.
   * If not, it stays dead.
* A living cell
   * Will stay alive if it has X neighbours and X is in survival.
   * If not, it advances to state 2 in the next generation of the pattern.
* A cell in state m ≥ 2 will advance to state ((m + 1) mod n) in the next generation of the pattern.

#### Rulestring format:
R\<range\>,C\<states\>,S\<survival\>,B\<birth\>,N\<neighbourhood\> <br>
R\<range\>,C\<states\>,S\<survival\>,B\<birth\>,N@\<CoordCA\>

## Isotropic Non-Totalistic (INT)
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
