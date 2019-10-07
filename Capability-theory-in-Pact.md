### Standard capability definition
Definition of standard capability *sc* of domain *d*, which is the name of the `defcap` whose parameters are *P* and defines the predicate/"guard" function *g*, which can compose/"import" other capabilities *C<sub>I</sub>*. 

<div align="center">
<b>sc :: d = (P, g, C<sub>I</sub>)</b>
</div>

### Managed capability definition
For _managed_ capability *mc*, it has all the features of *c*, plus it can decompose *P* into _free_ or "identifying" variables that further inform its type, and _bound_ or "quantifying" variables that are computed in the manager function *m*:

<div align="center">
<b>mc :: (d, P<sub>F</sub>) = (P<sub>B</sub>, g, m, C<sub>I</sub>)</b>
</div>


### Unified definition

In practice, managed capabilities are uniform with standard capabilities with only the presence of *m* to differentiate them, with the operational suggestion that *m* should _match_ on 
*P<sub>F</sub>* and _compute_ on *P<sub>B</sub>*. Thus a unified definition would be:

<div align="center">
<b>c :: d = (P, g, Maybe m, C<sub>I</sub>)</b>
</div>

### `defcap` as constructor and predicate

The `defcap` special form plays two roles: it resembles a standard `defun` with a name, arguments and a body, which serves to implement the guard function *g*, but it also specifies a "capability reference" that uniquely identifies some inhabitant of *d* parameterized by *P*.

#### Capability reference constructor

The `defcap` construction operates as a constructor of a capability reference *c\* d*:

<div align="center">
<b>P -> Maybe m -> c* d</b>
</div>

#### Definition of *g*

`defcap` also defines the lambda function *g* operating on environment E. In addition to validating whatever is directly required to acquire the capability, it can "compose" or import other capabilities *C<sub>I</sub>*. Lastly it is _pure_ in that it cannot update database state.

<div align="center">
<b>g :: P -> E -> Either Error C<sub>I</sub></b>
</div><p>

As such, *g* has the same shape as Pact's operation `enforce-guard :: guard -> E -> Either Error ()`. We remark that *g* is therefore "both an enforcement and definintion of a guard".

### Capability slots

Capabilities are collected in _slots_, which are _scoped_ to indicate their operational semantics. The slot *s* stores the reference *c\* d*, scope *o*, and any composed capability slots *S<sub>I</sub>*.

<div align="center">
<b>s = (o &isin; {Managed|Stack|Composed}, c* d, S<sub>I</sub>)</b>
</div>

#### Managed scope

Managed capabilities are said to be "installed" as they can only be constructed and evaluated once. They are mutated by *m* when code requests a capability of matching domain *d*, described later.

#### Stack scope

Stack capabilities are said to be "acquired" by user code, and are scoped by the call-stack at acquisition time. 

#### Composed scope

A composed capability inherits the scope of the parent capability and "lives in" the parent's slot. 

### Runtime capability slot representation

The capability runtime *r* stores two sets of capability slots: Managed and Stack. 

<div align="center">
<b>r = (s<sub>M</sub>,s<sub>S</sub>)</b>
</div>