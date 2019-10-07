Definition of capability *c* of domain *D*, which is the name of the `defcap` whose parameters are *P* and defines the predicate/"guard" function *f<sub>G</sub>*, which can compose/"import" other capabilities C<sub>I</sub>. 

**c :: D = (P, f<sub>G</sub>, C<sub>I</sub>)**

For _managed_ capability mc, it has all these features, plus it can decompose *P* into _free_ or "identifying" variables that further inform its type, and _bound_ or "quantifying" variables that are computed in the manager function *f<sub>Q</sub>*:

**mc :: (D, P<sub>F</sub>) = (P<sub>B</sub>, f<sub>Q</sub>, f<sub>G</sub>, C<sub>I</sub>)**