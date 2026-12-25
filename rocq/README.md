# Rocq adequacy tests

These files are deliberately small tests of whether Rocq can express and verify mathematical translations relevant to this repository.

- `Lawvere.v` formalizes the core **Unity and Identity (UI)** structure from Lawvere's 1996 paper. A general UI whose two composites are isomorphisms is normalized to a cylinder: one map with two sections, hence a common retraction. It proves the induced idempotent equations and a finite product example.
- `Morava.v` formalizes the finite quaternion calculation from Jack Morava's 2003 *On the canonical formula of C. Levi-Strauss*. It proves the Q8 group laws, noncommutativity, bijectivity and multiplication reversal of Morava's anti-automorphism, and its required action on `x,a,y,b`.
- `LeviStraussCases.v` adds regression fixtures from myths Levi-Strauss actually analyzed:
  - the Oedipus mytheme table from *The Structural Study of Myth*, including negative tests that prevent all killings from being collapsed into one class;
  - the Boas-1912 version of Asdiwal used by Levi-Strauss, with the explicit downstream/upstream, earth/heaven, mountain-hunting/sea-hunting, killer/healer, westward/eastward and mobility/petrification reversals;
  - the Jivaro/goatsucker-nightjar/woman/potter case from *The Jealous Potter*, where the concrete labels are checked against Morava's quaternion anti-automorphism.

The source boundary matters. Story events are treated as fixtures; Levi-Strauss's grouping of those events is an explicit analytic input; the Q8 encoding is Morava's proposed mathematical interpretation. Rocq checks consequences and compatibility of those inputs. It does **not** prove that the grouping is uniquely forced by the stories or anthropologically correct.

Useful primary/near-primary references for the fixtures are Claude Levi-Strauss, *The Structural Study of Myth* (1955), *The Story of Asdiwal* (English version in Edmund Leach, ed., *The Structural Study of Myth and Totemism*, 1967), and *The Jealous Potter* (1988), plus Jack Morava, *On the canonical formula of C. Levi-Strauss* (2003).

## Can the multiplication table tell us whether the ends meet?

In the product example in [Lawvere.v](Lawvere.v), the two sections send
each base point `b` to different points, `(false, b)` and `(true, b)`.
The operation `e0` sends any point above `b` to the left end above it.
The operation `e1` sends it to the right. If the identity, `e0` and
`e1` are three distinct transformations, must the ends be disjoint?

Keep the projection onto `b` and the left section fixed. Change just
one value of the right section.

| Base point | Left in both examples | Right in the product | Right in `partial_overlap` |
| --- | --- | --- | --- |
| false | (false, false) | (true, false) | (true, false) |
| true | (false, true) | (true, true) | (false, true) |

Both actions have three distinguishable transformations. In both,
applying `eᵢ` after `eⱼ` gives `eᵢ`. Yet in `partial_overlap` the
ends meet above `true`. The conjecture fails because **one** base
point where the sections differ already suffices for faithfulness
(`faithful_iff_one_separated_pair`). Disjoint images require them to
differ at **every** base point. The common retraction rules out a
meeting over different base points.

How much could the table hide? On any base, choose a Boolean predicate
and let the right section agree with the left exactly where it holds
(`exact_overlap`). Every such choice gives a faithful action provided
the predicate fails somewhere. To learn its value at `b`, compare
`e0` and `e1` on the same point above `b` (`observe_overlap`).
On `(false, true)` they disagree in the product and agree in the
second example.

We proposed the disjointness conjecture to test a generalization of
the product example. Its failure leaves the cylinder equations
intact. We attribute the conjecture to neither Lawvere nor Hegel.

## Run the checks

```sh
make -C rocq check
```

This invokes `rocq compile` on all three Rocq developments.
