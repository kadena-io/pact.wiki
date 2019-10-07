### Standard capability definition
Definition of standard capability *sc* of domain *d*, which is the name of the `defcap` whose parameters are *P* and defines the predicate/"guard" function *f<sub>G</sub>*, which can compose/"import" other capabilities C<sub>I</sub>. 

<div align="center">
<b>sc :: d = (P, f<sub>G</sub>, C<sub>I</sub>)</b>
</div>

### Managed capability definition
For _managed_ capability *mc*, it has all the features of *c*, plus it can decompose *P* into _free_ or "identifying" variables that further inform its type, and _bound_ or "quantifying" variables that are computed in the manager function *f<sub>Q</sub>*:

<div align="center">
<b>mc :: (d, P<sub>F</sub>) = (P<sub>B</sub>, f<sub>Q</sub>, f<sub>G</sub>, C<sub>I</sub>)</b>
</div>

### Unified definition

In practice, managed capabilities are uniform with standard capabilities with only the presence of *f<sub>Q</sub>* to differentiate them, with the operational suggestion that *f<sub>Q</sub>* should _match_ on 
P<sub>F</sub> and _compute_ on P<sub>B</sub>. Thus a unified definition would be:

<div align="center">
<b>c :: d = (P, Maybe (f<sub>Q</sub>), f<sub>G</sub>, C<sub>I</sub>)</b>
</div>

### `defcap` as constructor and predicate
#### Capability reference constructor

The `defcap` construction operates as type constructor of a capability reference *c\* d*:

<div align="center">
<b>P -> Maybe f<sub>Q</sub> -> c* d</b>
</div>

#### Definition of f<sub>G</sub>

`defcap` also operates as a lambda definition of guard/predicate *f<sub>G</sub>* operating on environment E:

<div align="center">
<b>f<sub>G</sub> :: P -> E -> Either Error ()</b>
</div>

### Manager function f<sub>Q</sub>

