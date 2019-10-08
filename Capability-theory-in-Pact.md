## Definitions

### "Standard" capability
Definition of standard capability *sc* of domain *d*, which is the name of the `defcap` whose parameters are *P* and defines the predicate/"guard" function *g*, which can compose/"import" other capabilities *C<sub>I</sub>*. 

<div align="center">
<b>sc :: d = (P, g, C<sub>I</sub>)</b>
</div>

### "Managed" capability 
For _managed_ capability *mc*, it has all the features of *c*, plus it can decompose *P* into _free_ or "identifying" variables that further inform its type, and _bound_ or "quantifying" variables that are computed in the manager function *m*:

<div align="center">
<b>mc :: (d, P<sub>F</sub>) = (P<sub>B</sub>, g, m, C<sub>I</sub>)</b>
</div>


### Unified capability definition

In practice, managed capabilities are uniform with standard capabilities with only the presence of *m* to differentiate them, with the operational suggestion that *m* should _match_ on 
*P<sub>F</sub>* and _compute_ on *P<sub>B</sub>*. Thus a unified definition would be:

<div align="center">
<b>c :: d = (P, g, Maybe m, C<sub>I</sub>)</b>
</div><p>

where, if *m* is populated, the capability is considered "managed".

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

#### _Managed_ scope

Managed capabilities are said to be "installed" as they can only be constructed and evaluated once. They are mutated by *m* when code requests a capability of matching domain *d*, described later.

#### _Stack_ scope

Stack capabilities are said to be "acquired" by user code, and are scoped/managed by the call-stack at acquisition time. 

#### _Composed_ scope

A composed capability inherits the scope of the composing/parent capability and its slot inhabits parent _C<sub>I</sub>_.

### Manager function _m_

For a given domain _d_, the manager function takes the parameters of a managed capability *P<sub>M</sub>* and those of a requested stack capability *P<sub>S</sub>*, which on success returns updated params for the managed capability *P'<sub>M</sub>*. The function is a pure function that is not intended to consider the environment, although this is not forbidden operationally. 

<div align="center">
<b>m :: P<sub>M</sub> -> P<sub>S</sub> -> Either Error P'<sub>M</sub></b>
</div><p>

NB the ideal presentation is _P<sub>M</sub><sup>B</sup> -> P<sub>S</sub><sup>B</sup> -> Either Error P'<sub>M</sub><sup>B</sup>_, where match has occurred on the free parameters.


### Signer/witness capability map

Signers/witnesses are associated with capability references as a map _W_ from the witness _w_ to the associated capability references _C*<sub>w</sub>_. 

<div align="center">
<b>W = w -> C*<sub>w</sub>
</div>


### Runtime state *R*

The runtime *R* stores two sets of capability slots, Managed (_S<sub>M</sub>_) and Acquired (_S<sub>A</sub>_), as well as the map of signer witnesses W. Note that the acquired operates as a stack, with "push" and "pop" operations.

<div align="center">
<b>R = (S<sub>M</sub>, S<sub>A</sub>, W)</b>
</div>

### Acquired Capability Stack _S<sub>A</sub>_

_S<sub>A</sub>_ operates as a stack in keeping with the callstack-scope of `with-capability`. 

Operationally, it also accumulates _pending_ capabilities as a stack, to properly handle nested composition, and secure in Pact's terminating design that a failure means the stack being slightly inaccurate during capability acquisition is of no consequence. 

Post-validation, the stack is pruned as needed: 

- composed are popped and installed into parent _S<sub>I</sub>_; 
- managed are popped and inserted into _S<sub>M</sub>_;
- acquired are left on the stack. After body is executed, the stack is blindly popped. 

# Operational semantics

## Installation of managed capabilities: `install-capability`

Managed capabilities are said to be _installed_ by one of two mechanisms: `install-capability` or automatically when specified in *W*. Only managed capabilities can be installed, so non-managed capabilities in _W_ are ignored.

### Construct reference *c\*<sub>M</sub> d*.

Reference *c\*<sub>M</sub> d* is either specified in the `install-capability` call or already constructed in *W*.

### Test for already installed -> no action

If a slot with *c\*<sub>M</sub> d* is already in _S<sub>M</sub>_, no further action is taken. 

NB: consider if this should be an error. Semantics of managed capabilities strongly suggest that once a capability is installed, it should not be re-installable. Cf against signature-capability elimination to see if this is necessary with a tighter semantic here.

NB: Mutated capabilities in _S<sub>M</sub>_ will no longer match this test, meaning that once "used", a managed capability can be re-installed, which violates the intention of a managed capability which is to stay in scope the entire transaction. TODO FIXME

### Not installed -> run *g*.

Newly-installed references execute *g* to validate install. Composed capabilities are added to S<sub>I</sub> as normal, but are not "manageable" themselves.

### Successful install.
A new slot containing *c\*<sub>M</sub> d* is added to _S<sub>M</sub>_.

### Lifecycle of Managed capability
Managed capability stays in _S<sub>M</sub>_ for the entire transaction, although it mutates per the manager function.

## Acquisition of stack-scoped capabilities: `with-capability`

The `with-capability` special form attempts to acquire a stack-scoped or _acquired_ capability, which upon success executes
a contained body form.

### Construct reference.

The first argument of `with-capability` applies the `defcap` as a constructor to create reference *c<sub>A</sub>\* d*. 

### Test for already acquired -> no action

If a slot with *c\*<sub>A</sub> d* is already in _S<sub>A</sub>_, control returns to the body form with no action.

### Not acquired -> test managed

_S<sub>M</sub>_ is scanned for any managed slots for references of the same domain *d*. For each, the associated manager function *m* is executed. The first to succeed wins. Order of execution is the natural order of the capability references.

NB: Ideally, it should be tested for an exact match on *(d, P<sub>F</sub>)* as only one match should be possible, and that one *m* function executed.

### Execution of manager function *m*

For the installed capability *c<sub>M</sub>\* d*, and the requested stack capability to acquire *c<sub>A</sub>\* d*, the manager function is invoked, which upon success produces *c'<sub>M</sub>\* d*. 

### Success: update of slot *c<sub>M</sub>\* d*

The slot for *c<sub>M</sub>\* d* is replaced with the *c'<sub>M</sub>\* d* result from the manager function. Composed capabilities (_S<sub>I</sub>_) in *c<sub>M</sub>\* d* are "copied" into _S<sub>I</sub>_ in the requested capability slot. 

### Failure: acquire fails

In a situation where a capability slot of matching domain *d* was found but none succeeded, the acquire operation fails.

### No match: run *g*

If no managed slot was found of domain *d*, *g* is executed to validate acquisition.

NB: if *d* is for a managed capability, not finding a managed match should result in acquisition failure. TODO

### Successful acquire.
If *m* or *g* succeeds, a new slot containing *c\*<sub>A</sub> d* is added to S<sub>A</sub>, and the body is executed.

### Lifecycle of Acquired capability
Once the body of `with-capability` terminates, the slot for *c\*<sub>A</sub> d* is popped off of _S<sub>A</sub>_ and terminates, along with any composed capabilities in _S<sub>I</sub>_.

## Import of composed capabilities: `compose-capability`

Import, via `compose-capability` can only occur in *g*, so there is always a "parent" capability slot ready to receive the capability in _C<sub>I</sub>_.

### Construct reference.

The first argument of `compose-capability` applies the `defcap` as a constructor to create reference *c<sub>I</sub>\* d*. 

### Run identically as for an acquired capability

The procedure from here on out is identical to a stack/acquired capability, with the exception that on success no body form is executed, and failure causes the parent to fail as well.

### Successful compose
Install *c<sub>I</sub>\* d* parent _C<sub>I</sub>_.

### Lifecycle of composed capabilities.

Composed capabilities go out of scope/terminate with their parent capability.

## Testing capabilities: `require-capability`

`require-capability` looks for specified reference _c<sub>R</sub>* d_ in _S<sub>A</sub>_, including any composed capabilities. As such it does not modify _R_ so is safe to use anywhere.

## Signature/Witness capabilities

### Filtering keys from `enforce-keyset`
When `enforce-keyset` is invoked, matching signer witnesses are included if and only if a capability in _C*<sub>W</sub>_ is "in scope", which is anywhere in _S<sub>M</sub>_ or _S<sub>A</sub>_ including all composed capabilities, as well as any "pending" capabilities "coming into scope". 

### "Just-once" semantics.
A witness _w_ that finds any capability _c*_ in scope causes the removal of _c*_ from _C*<sub>w</sub>_, with the effect that the next call to `enforce-keyset` will not find _c*_ in scope again, and will therefore fail to match, such that if no match is found against some other capability in _C*<sub>w</sub>_, the acquire will fail.

This reflects that installed capabilities are "only installed once" which is true as matching acquired capabilities no longer need to test any guards. 

NB for acquire-only (un-managed) capabilities, this has an inconsistent effect if guards vary in type in *g*. When executed on a keyset guard, *g* will have "just once" semantics, but on a non-keyset guard, the capability can be acquired repeatedly. The nature of acquired guards is their un-managed-ness, and this imposes management but only when keysets are used. TODO fix, either make only managed matches have "just once", or stop tracking matches altogether and let other mechanics of capability install and acquire achieve the desired effects.

## Module admin capability TODO
