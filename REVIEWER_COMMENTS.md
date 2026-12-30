# Reviewers' comments:

## Reviewer #1:

### Summary

The paper studies ontological design under a strong notion of neutral substrate: the substrate must remain pre-causal and pre-normative and preserve stable reference across incompatible, uncoordinated extensions. Under these constraints and an explicit optimization goal ("minimize explicit structure"), the paper claims a tight bound: supporting "accountability under persistent disagreement" forces at least six distinct identity-and-persistence regimes (R1-R6 → K1-K6), and six are also sufficient (Lemma 4.1 / Proposition 5.1 / Theorem 6.1).
Unfortunately, I do have some major problems with this work, especially that it does not motivate itself sufficiently, and that it occasionally reads as a self-fulfilling prophecy.

### Concern 1. Motivation and real-world relevance remain unclear

The core setting ("persistent disagreement" + "uncoordinated extension" + "neutral substrate") is asserted rather than grounded in concrete deployments. The introduction claims modern systems "increasingly operate" this way, but the paper does not give persuasive applications (e.g., specific accountability workflows, multi-jurisdiction regulatory reporting, cross-institution audit trails, etc.) nor evidence that existing ontology frameworks actually aim for neutrality in this strict sense.

Suggestion: add 2-3 concrete case studies (even short sketches) and explicitly name candidate frameworks/design patterns that purport to be "neutral substrates," then show where they fail the stated constraints.

### Concern 2. The Stable Reference Requirement is extremely strong and likely unrealistic

Section 2.3 effectively requires that entities never need to change "ontological status" (identity conditions / persistence regime) as extensions evolve.
But many real scenarios do face Ship-of-Theseus-style identity pressure: the same "thing" is tracked through transformations, splits/merges, and re-identification, e.g., baking ingredients, dow, and bread rolls. The paper needs to acknowledge that (a) strong reference stability may be unattainable in practice, and (b) engineering solutions often treat identity as versioned, contextual, or negotiated (which the paper would likely classify as "hidden regimes" or reliance on interpretive layers).
Either defend why this strength is necessary for the target applications, or discuss relaxations and how the bound changes if stability is weakened.

### Concern 3. Why minimize explicit structure at all?

The optimization criterion (Section 2.4) frames minimality as "minimize explicit identity-and-persistence regimes" and rejects "reductions" that smuggle distinctions via roles/flags/context.
Two issues:
*       The reason to minimize is not well justified. Many engineering contexts prefer explicit richness (more kinds, more typed relations) to reduce ambiguity and auditing cost, even under disagreement.
*       The exclusion of "hidden regimes" makes the objective feel like a scope stipulation rather than a neutral modeling desideratum.

### Concern 4. R1-R6 read like asserted scope definitions, not well-supported necessities

The paper says R1-R6 are "necessary capacities" for accountability substrates (and "not derived from any particular domain"), but they are presented as if they were close to universal.

This is exactly where the argument feels self-fulfilling: R1-R6 are then mirrored almost one-to-one by K1-K6 (Section 5.1), making the "result" partly look like a restatement of the chosen requirements.
Concrete concern example: R4 (Time-indexed occurrence) is asserted as required.
But it's not obvious this is necessary for every accountability substrate. Many accountability claims can be tracked via records, states, or obligations without committing the substrate to a specific occurrence ontology—especially if "occurrence" individuation itself is contested.
Suggestion: For each of R2-R6, give either (i) a brief argument schema ("without Rk, accountability comparisons fail because …"), or (ii) domain-driven evidence/examples showing that capacity is required in the target applications.

### Concern 5. Verbosity and repetition (and citation style)

There is substantial repetition and rephrasing, e.g., Sections 2.3 vs .3.1.
Also the citation format "Author [Year]" throughout hurts readability in dense passages (same issue as the other paper).

### Concern 6. Section 4.2 needs at least one worked "collapse error" example

Section 4.2 outlines three failure modes of collapsing regimes—identity instability, category error, hidden-regime reintroduction—but does not provide a crisp, worked example.

---

## Reviewer #2

### Summary

The article is a second in a pair of works discussing constraints on ontological substrates so that they can have certain neutrality properties claimed to be important for accountability tracking.

I have also reviewed the other paper in this pair.

It appeared at first that this paper would address in more detail something I flagged as an interesting direction opened up by the other one
-- how to axiomatize certain relationships and entities so as
to leave room for subsequent, potentially divergent, specializations.
However this is not what is done here.

Much like the other paper, there is a lot of text spent on, at least apparently, trivial inferences.

Thus, the requirements of section 3 map almost one to one to the necessary persistence regimes of section 4,
leaving little to do for a proof.

I will discuss the one exception below, but first, I will remark that the list of requirements of section 3,
and the list of persistence regimes, are both very sensible.

This is good, but I doubt it is sufficient for a paper in Applied Ontology
because it so happens that the distinctions requested by the paper
are also observed by all the foundational ontologies I am aware of.

Thus, there is little in the requirements proposed here that seems
to be something the ontology engineering community at large has somehow overlooked so far.

The exception to the one to one mapping from requirements to persistence regimes
is "3. Acted upon referents".

It does not explicitly correspond to any of the requirements,
and it is the one place where it would be better to spell out the necessity proof.

I have an intuition as to why this category is there
-- because it is intuitive for a "non-agentive endurant" category
to be in an ontology (and again, foundational ontologies tend to also make such a distinction).

But this is not a persistence regime whose necessity is obvious enough
to be swept under a proof sketch rug.

Let us accept that time indexed occurrents involve
obligation bearing entities who are causally responsible or
attributed some agentive role etc. to drive the occurrent;
in short, let us accept that obligation bearing entities can be the agents of occurrents.

In plainer English, people can be responsible for their actions.

But it also seems reasonable to accept that actions can affect other people directly.

Therefore, the class of entities
that can be the patients (ie the acted on things) of time indexed occurrents
overlaps with the class of obligation bearing entities.

Having established that,
let us postulate further that all physical entites/entities
that can be patients of time indexed occurrents are also obligation bearing.
What is logically inconsistent in this postulation?

It is rather animist, sure, but then why is this viewpoint not admissible?

Even more, this animist viewpoint does not contradict in-scope
individual statements of obligation that some other, non-animist interpretation would make.

By in-scope individual statement of obligation,
I mean a statement made from some viewpoint about particular individuals,
asserting that an individual which that viewpoint recognizes as obligation bearing has (or has not) some obligation.
This is because the animist viewpoint
asserts that a rock could bear obligations;
it is also happy with the rock's list of obligations being empty.

All of this makes it so that the decision
as to whether there can be physical entities
that are not obligation bearing can be postponed to the viewpoints themselves.

I am not arguing that it should,
I am just saying that it seems logically possible to do so.

As before, what I see in the paper is either trivial or wrong, and merits a reject.

On the chance that there is a severe misunderstanding on my part,
I rate this as a "major revisions needed".

To focus the response, here again are two questions.

### Question 1

Can the author spell out the proof for why acted upon entities are necessary as a distinct mode of persistence from obligation bearing entities?


### Question 2

Can the author describe what their persistence modes
bring new to the table compared to such classics of
foundational ontologies such as the categories of
Endurant/Continuant/Object (with typical subclasses such as PhysicalObject and Agent),
Perdurant/Occurrent/Event, Quality, Norm, Situation?
