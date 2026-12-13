# Relational Vector Dynamics: a notation for regulation and relationship

Aidan John Walsh · 12 December 2026 · [github.com/KonchokChoepel](https://github.com/KonchokChoepel)

Relational Vector Dynamics (RVD) writes a person as a vector acting on a base, in letters that can be counted. The count gives a single index of regulation, a threshold for support, and a prediction of the dynamic between any two people.

## The Elements: what each mark means

A person is written Vector{Base}. Every mark carries one piece of meaning, so a single code holds a person's makeup, maturity and condition at once.

| Element | Written | Meaning |
| --- | --- | --- |
| Base | {XX} or {XY} | The physical component: the body, written as its sex chromosomes. Each letter counts 1 |
| Vector | S / X or N / Y | The psychological component. S (South) is receptive and internal; N (North) is projective and external. Each seeks the other for balance. Counts its emotional-stability weight, from 0 to 1 |
| Case | Capitals or lowercase | Capitals: mature and regulated, counted as weighted. Lowercase: maturing or dysregulated, counted at half and unweighted |
| Order | xy / yx | In an unresolved pair, the letter written first is the default outcome |
| Modifier | !c, !C, C, c | Multiplies the whole code. !c, temporary friction: ×0.75. C, managed pathology: ×0.5. !C, unmanaged pathology: ×0.25. c, undetectable managed pathology: ×1 |

In short: the letters say what a person is, the case says how settled they are, and the modifier says what is acting on them.

## Coding a Person: five steps

A code is assigned in five steps. Steps 1 to 3 write the letters, step 4 adds the modifier, and step 5 sets the weights.

| Step | Writes | How |
| --- | --- | --- |
| 1. Base | {XX} or {XY} | By anatomy. A karyotype that differs is recorded beside the base, for example {XY \| 47,XXY}, and is not counted |
| 2. Vector | S or N | By attraction. Drawn to males: S. Drawn to females: N. Drawn to both, unsettled: an s/n pair. Behaviour outranks self-description |
| 3. Case | Capitals or lowercase | By a resolution check: content, without confusion or doubt, and needing no help to accept oneself. Capitals if so; lowercase if not. Before maturation, always lowercase |
| 4. Modifier | !c, !C, C, c | By history and present context |
| 5. Weights | n(V)% | By BFI-2 percentiles: emotional stability, assertiveness, agreeableness, conscientiousness, openness |

Example: a man, drawn to women, settled, under no strain, emotional stability at the 70th percentile, codes as N{XY}. Base 1X + 1Y, vector Y weighted 0.7: index 1X:1.7Y, total 2.7.

**Leading is not polarity.** A commanding woman drawn to men codes S{XX}, however forceful she is. Her assertiveness sets her lead, and can place her ahead of a milder N{XY} in any group; her style is local configuration. She codes N{XX} only if she is drawn to women.

### Assumptions Made Explicit

1. Emotional stability is the one trait that changes a number: it weights the vector letter of a capital code. The other four change no values. Assertiveness decides who leads; agreeableness, conscientiousness and openness qualify yield, the rate of maturation and range.
2. The vector's direction comes from attraction alone. Emotional stability sets its weight; assertiveness sets its force in a meeting.
3. The resolution check sets the case. Lowercase letters are not weighted, so every unresolved code totals 1.5.
4. Variations in the base are recorded, never counted.
5. Every border is half of a settled whole: half of a person's own settled total, half of a pair's, half of a group's. A lowercase member's settled total is taken as 3.
6. The body carries two of the three letters by design: biological nature is the strongest environmental influence on a person.

## The Index: counting the letters

The index adds the vector letter to the base letters and reports X against Y. Base letters count 1; a capital vector letter counts its emotional-stability weight, s; a lowercase code counts at half, unweighted. At full stability (s = 1) a settled code totals 3; at s = 0.7 it totals 2.7.

| Code | Letters counted | Index at s = 1 | Index at s = 0.7 |
| --- | --- | --- | --- |
| S{XX} | X + XX | 3X:0Y | 2.7X:0Y |
| N{XX} | Y + XX | 2X:1Y | 2X:0.7Y |
| N{XY} | Y + XY | 1X:2Y | 1X:1.7Y |
| S{XY} | X + XY | 2X:1Y | 1.7X:1Y |
| s/n{XX}, unresolved | Mean of the two outcomes, at half, unweighted | 1.25X:0.25Y | 1.25X:0.25Y |
| n/s{XY}, unresolved | Mean of the two outcomes, at half, unweighted | 0.75X:0.75Y | 0.75X:0.75Y |

**Counting rules**

1. Base letters count 1 each. A capital vector letter counts s, the emotional-stability percentile divided by 100.
2. A lowercase code counts at half and is not weighted. An unresolved code is the mean of its two outcomes, at half.
3. A modifier multiplies the whole code: c ×1, !c ×0.75, C ×0.5, !C ×0.25. The factors are set in equal quarter-steps by severity, by design.
4. The border is half of the code's settled total: 1.5 at full stability, 1.35 at s = 0.7. On it is the border; below it is across, and support is indicated.
5. On the border: unresolved youth, mature bisexuality, and managed pathology (C). Above it but strained: friction (!c) on a settled code. Across: unmanaged pathology (!C), friction on any border code, and an unresolved code in a mature adult.

In short: stability sets how full a settled code is, the modifiers grade how far it falls, and the border sits at half of whatever full is.

## The Numbers in Action: four worked cases

Each case runs the counting rules one step at a time.

**Case 1: reading a settled code, N{XY}, emotional stability at the 80th percentile.**

| Step | Working | Result |
| --- | --- | --- |
| Vector | N is projective, written Y, weighted s = 0.8 | 0.8 Y |
| Base | XY | 1 X, 1 Y |
| Count | X: 1. Y: 1 + 0.8 | 1X:1.8Y |
| Total | 1 + 1.8 | 2.8: settled |
| Border | Half of 2.8 | 1.4 |

**Case 2: an unresolved youth on base XX.**

| Step | Working | Result |
| --- | --- | --- |
| Possible outcomes | S{XX} = 3X:0Y; N{XX} = 2X:1Y, unweighted | Two codes |
| Mean | X: (3 + 2) ÷ 2. Y: (0 + 1) ÷ 2 | 2.5X:0.5Y |
| Half | Lowercase counts at half | 1.25X:0.25Y |
| Total | 1.25 + 0.25 | 1.5: on the border |

**Case 3: one code under each modifier, S{XY}, emotional stability at the 90th percentile.** Settled total 2.9; border 1.45.

| Condition | Factor | Index | Total | Reading |
| --- | --- | --- | --- | --- |
| None, or c | ×1 | 1.9X:1Y | 2.9 | Settled |
| Friction, !c | ×0.75 | 1.425X:0.75Y | 2.175 | Strained, above the border |
| Managed, C | ×0.5 | 0.95X:0.5Y | 1.45 | On the border |
| Unmanaged, !C | ×0.25 | 0.475X:0.25Y | 0.725 | Across: support indicated |

**Case 4: a pair, S{XX} at stability 60 with N{XY} at stability 80.** Settled sum 5.4; pair border 2.7.

| Moment | Partner A | Partner B | Sum | Total |
| --- | --- | --- | --- | --- |
| Both settled | 2.6X:0Y | 1X:1.8Y | 3.6X:1.8Y | 5.4: whole |
| Friction on B | 2.6X:0Y | 0.75X:1.35Y | 3.35X:1.35Y | 4.7: strained |
| Friction on both | 1.95X:0Y | 0.75X:1.35Y | 2.7X:1.35Y | 4.05: strained |
| Unmanaged pathology on B | 2.6X:0Y | 0.25X:0.45Y | 2.85X:0.45Y | 3.3: strained |
| Managed pathology on both | 1.3X:0Y | 0.5X:0.9Y | 1.8X:0.9Y | 2.7: on the pair border |

A pair bends under friction, even on both partners, and still holds; only pathology on both brings it to its border.

### One Life in Numbers

![One life: friction strains, pathology crosses, management brings it back](one-life.png)

One illustrative person on base XY, emotional stability at the 80th percentile once settled. On the border at 1.5 through childhood and adolescence. Settled at 2.8 on resolving as N{XY}, strained to 2.1 by friction, across the border at 0.7 under unmanaged pathology, back on the border at 1.4 once it is managed, and whole again at 2.8 when the management is undetectable.

## Relational Ordering: who leads, who yields

The notation orders codes against each other. The ordering decides who gives way in any meeting of two people.

```
x ~ X
y ~ Y

x ≤ y
x >/</= x
y >/</= y

x, y ≤ X, Y
x, y, X ≤ Y
x, y, X, Y < !c / !C / C / c
```

Receptive yields to projective. Maturing yields to mature. Mature projective leads. Pathology outweighs every code.

### Pair Sums: the signature of a matched pair

Two codes summed give the pair's index. Signatures count letters, not weights, so this table is at full stability, where a resolved pair totals 6. Every mutually attracted resolved pair sums to the same signature, 4X:2Y.

| Pair | Sum | Attraction |
| --- | --- | --- |
| S{XX} + N{XY} | 4X:2Y | Mutual |
| S{XY} + S{XY} | 4X:2Y | Mutual |
| N{XX} + N{XX} | 4X:2Y | Mutual |
| S{XY} + N{XX} | 4X:2Y | None |
| S{XX} + N{XX} | 5X:1Y | One-way |
| S{XX} + S{XY} | 5X:1Y | One-way |
| N{XY} + S{XY} | 3X:3Y | One-way |
| N{XY} + N{XX} | 3X:3Y | One-way |

The signature is necessary but not sufficient: S{XY} + N{XX} shares it with no attraction at all, so attraction is read before the sum. A pair's border is half of its settled sum: 3 at full stability.

In short: the ordering says who leads, and the sum says whether the pair is whole.

### Groups: one in charge

A group is tallied by summing its members' codes. Every group tally assumes one in charge: its signature is the sum together with the single code that leads it, chosen by the relational ordering. Mature projective comes first; among equals, the higher assertiveness leads; where assertiveness is matched, the code with more Y leads. So at matched traits, a group of all four resolved codes defers in one order: S{XX} to S{XY} to N{XX} to N{XY}.

| Member | Code | Index | Assertiveness |
| --- | --- | --- | --- |
| A | N{XY} | 1X:2Y | 70 |
| B | S{XX} | 3X:0Y | 40 |
| C | S{XY} | 2X:1Y | 55 |
| D | N{XX} | 2X:1Y | 65 |
| Group | Sum | 8X:4Y | Total 12 of a whole 12 |

Two members are projective, A and D; A scores higher, so A is in charge. Signature: 8X:4Y, led by N{XY}. Codes are shown at full stability. The group's border is half its settled sum: 6 for four members at full stability.

## Personality Layer: setting the variable quantities

Every letter is a variable quantity, n(V)%. The five standard personality traits, measured with the 60-item BFI-2, set those quantities. One trait changes a number; the other four decide how the numbers play out.

| Trait | RVD element | Reading |
| --- | --- | --- |
| Emotional stability | Vector weight | Weights a capital vector letter from 0 to 1, and informs the case |
| Assertiveness (aspect of extraversion) | Lead | How strongly the vector projects in a meeting; decides who leads |
| Agreeableness | Yield | Who gives way in the relational ordering |
| Conscientiousness | Maturation | The rate of the shift from lowercase to capitals |
| Openness | Local configuration | The range of settings within one vector |

### Predicting a Pair: six steps

Two codes predict the dynamic between two people. Read them in this order; each step overrides the ones after it.

1. **Condition.** Any !c or !C in either person sets the dynamic.
2. **Target.** Each person's attraction must target the other's base, or there is no erotic dynamic, only friendship or alliance.
3. **Polarity.** S with N is complementary: each seeks the other for balance. S with S, or N with N, is same-vector: roles are negotiated, not given.
4. **Lead.** The higher projective weight leads.
5. **Stability.** Both capitals: stable. One lowercase: the mature partner carries the regulation. Both lowercase: volatile.
6. **Range.** The closer the two local configurations, the less adjustment the pair needs.

**Worked example.** Two S{XY} partners. One is settled: emotional stability 70th percentile, assertiveness 35, agreeableness 75; index 1.7X:1Y, total 2.7. The other is unresolved: stability 40, assertiveness 70, agreeableness 40; s{XY}, unweighted, 1X:0.5Y, total 1.5. Their sum is 2.7X:1.5Y, a total of 4.2, against a pair border of 2.85. The less regulated, more assertive partner drives; the regulated, agreeable partner holds. Friction on the regulated partner takes the pair to 3.525: strained, still above its border.

In short: the traits weight the letters, and six steps turn two codes into a forecast.

## Lineage: what RVD adds

RVD stands in a line of formal notations in psychology. Each predecessor gives it something; none of them counts.

| Predecessor | What it offers | What RVD adds |
| --- | --- | --- |
| Kurt Lewin's field theory, B = f(P, E) (1936) | Behaviour as a function of person and environment | A written form for the person: body and psyche in one countable code |
| The interpersonal circumplex (Leary, 1957; Kiesler, 1983) | Two axes, agency and communion, and complementarity: dominance invites submission | Complementarity as arithmetic. S seeks N, and the pair sum shows whether a pair is whole |
| Gottman and Murray, *The Mathematics of Marriage* (2002) | Equations for a couple's dynamic, fitted to observed interaction | A forecast from two codes alone, before any interaction is observed |
| Uwe Saint-Mont, [*Human Sexuality from A to Z: Notation, Modelling, and Explanation*](https://www.preprints.org/manuscript/202403.1379) (2024 preprint) | Letters for sex, gender identity and orientation, with X and Y written into the code and lowercase for a weaker trait; 8 basic categories | Arithmetic: the letters counted into an index, with a border, graded modifiers, pair and group sums, and forecasts |

Three features are new. Maturity and regulation sit on the same scale as makeup, through case. Condition is written into the code, through the modifiers. And the threshold for support is a number the notation produces, not a cut-off chosen afterwards.

In short: Lewin gave psychology a function, the circumplex gave it complementarity, and RVD gives both an alphabet that adds up.

## Predictions

The notation makes claims that data can confirm or refute, each with a named measure. All four are registered, with their tests and the results that would count against them, in [PREREGISTRATION.md](PREREGISTRATION.md) in this repository.

1. **Pair totals.** Pairs at or below their border, half their settled sum, report more relational distress than settled pairs. Test: code both partners and compare against a standard relationship-satisfaction scale.
2. **Lead.** In same-vector pairs, the partner with the higher assertiveness score leads more of the pair's decisions. Test: BFI-2 assertiveness against observed or reported decision-making.
3. **The empty Y.** S{XX} is the only code with no Y. A person whose base would resolve to it but who carries a strong projective streak has nowhere to put it, so should resolve less readily than others. Test: assertiveness at first assessment against resolution at follow-up, by base.
4. **Default order.** In mixed groups matched on assertiveness, deference runs S{XX}, S{XY}, N{XX}, N{XY}: vector first, then Y count. Test: observed or reported deference in small groups of all four resolved codes, with assertiveness matched or controlled.

## First Application: the Dual-Binary Model

RVD was developed inside the Dual-Binary Model of Gender and Sexuality, which uses it to sort people by body and attraction and to give young people time to mature before anything irreversible is done. There, prediction 3 becomes a specific claim: in gender-nonconforming girls, persistence should rise with assertiveness, and in boys it should not. The model is included in this repository under [applications/Dual-Binary-Model](applications/Dual-Binary-Model/Dual-Binary-Model.md); the notation stands on its own.

## Appendix: full notation

The notation as first written. The stability weight and graded modifiers in the body refine lines 7a to 7f.

```
Bases
XX = female chromosomes
XY = male chromosomes

Vectors
xy ~ X = s ~ S: South connector, receptive; seeks North for balance
yx ~ Y = n ~ N: North connector, projective; seeks South for balance

x and y indicate maturing or dysregulated behaviour.
X and Y indicate mature or regulated behaviour.
X/S, Y/N, x/s and y/n are variable quantities: n(V)%

Unresolved Youth
xy / yx{X + X} = s{XX} / n{XX}
yx / xy{X + Y} = n{XY} / s{XY}

Resolved Adult
X{X + X} = S{XX}
Y{X + X} = N{XX}
Y{X + Y} = N{XY}
X{X + Y} = S{XY}

Unresolved Adult
xy / yx{XX}
yx / xy{XY}

Therapeutic Intervention Indicated

Unsmooth Resolution
x / y{XX}!c
y / x{XY}!c

Atypical Resolution
Any Vector{Base}!co-variable, where:
!c = temporary condition or context of relational friction
!C = unmanaged pathology
C  = managed pathology
c  = undetectable managed pathology

Relational Dynamics
x ~ X
y ~ Y

x ≤ y
x >/</= x
y >/</= y

x, y ≤ X, Y
x, y, X ≤ Y
x, y, X, Y < !c / !C / C / c

RVD Index
1.  S / X{XX} = 3X:0Y
2.  N / Y{XX} = 2X:1Y
3.  N / Y{XY} = 1X:2Y
4.  S / X{XY} = 2X:1Y

5a. s/xy / n/yx{XX} = 1.25X:0.25Y
5b. n/yx / s/xy{XY} = 0.75X:0.75Y

Therapeutic Threshold
6a. s/xy / n/yx{XX}!c = 1.25X:0.25Y
6b. n/yx / s/xy{XY}!c = 0.75X:0.75Y

7a. s / X{XX}!c/!C/C = 1.5X:0Y; c = 3X:0Y
7b. n / Y{XX}!c/!C/C = 1X:0.5Y; c = 2X:1Y
7c. n / Y{XY}!c/!C/C = 0.5X:1Y; c = 1X:2Y
7d. s / X{XY}!c/!C/C = 1X:0.5Y; c = 2X:1Y
7e. s/xy / n/yx{XX}!c/!C/C = 1.25X:0.25Y; c = 2.5X:0.5Y
7f. n/yx / s/xy{XY}!c/!C/C = 0.75X:0.75Y; c = 1.5X:1.5Y
```

**Lines 7a to 7f, graded.** The original lines above are kept as written. Below, the same codes under the graded modifiers, at full stability (s = 1). On a lowercase code, c restores full weight, as in the original.

```
Factors: !c x0.75 | C x0.5 | !C x0.25 | c x1

           none       !c          C          !C          c
7a S{XX}   3X:0Y      2.25X:0Y    1.5X:0Y    0.75X:0Y    3X:0Y
7b N{XX}   2X:1Y      1.5X:.75Y   1X:.5Y     .5X:.25Y    2X:1Y
7c N{XY}   1X:2Y      .75X:1.5Y   .5X:1Y     .25X:.5Y    1X:2Y
7d S{XY}   2X:1Y      1.5X:.75Y   1X:.5Y     .5X:.25Y    2X:1Y
7e s/n{XX} 1.25X:.25Y .94X:.19Y   .63X:.13Y  .31X:.06Y   2.5X:.5Y
7f n/s{XY} .75X:.75Y  .56X:.56Y   .38X:.38Y  .19X:.19Y   1.5X:1.5Y
```

**Authorship.** Model, notation and core rules by Aidan John Walsh. Drafting, literature search and several extensions (personality weighting, graded modifiers, pair sums, preregistration) were developed in collaboration with Claude, an AI model by Anthropic.
