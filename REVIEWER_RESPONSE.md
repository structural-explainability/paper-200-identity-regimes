Dear Editor and Reviewers,

Many thanks to the reviewers for their detailed engagement. The paper has been substantially revised to clarify its contribution, strengthen the derivation, and improve presentation.

The revision makes the central contribution explicit: the paper does not propose new ontological categories; it derives and realizes a minimal identity-and-persistence regime structure under neutrality and extension-invariant identity. The result establishes both a lower bound (necessity) and a construction achieving that bound (sufficiency), and is therefore a conditional structural constraint on neutral substrate design.

The subtitle has been updated to better reflect the scope (Substrate Stability Under Persistent Disagreement: Structural Constraints on Individuation in Neutral Ontological Substrates).

The main revisions are:

Section 1 (Introduction: Structure Under Disagreement)
- Strengthened the motivation through diagnostic cases (regulatory reporting, legislative history, provenance), and clarified their role in motivating the requirements.
- Clarified the result as a conditional constraint under neutrality and stability across incompatible frameworks, and more clearly introduced the notion of hidden regimes.

Section 2 (Assumptions and Design Constraints)
- Made all assumptions explicit, including neutrality as a design constraint and extension without coordination.
- Clarified persistent disagreement and stability, emphasizing regime-level identity-and-persistence invariance.
- Strengthened the stable reference requirement and clarified its scope as intentionally strong and conditional.

Section 3 (Structural Requirements for Neutral Substrates)
- Framed R1-R6 as representational capacities and strengthened their justification with requirement-specific arguments.
- Introduced identity-and-persistence regimes as structural modes of individuation determined by invariant identity, persistence, and admissible relations.
- Clarified that the requirements constrain but do not determine the regime structure derived in Section 4.

Section 4 (Necessity: A Lower Bound on Ontological Structure)
- Reworked the argument into an explicit three-step proof (profile extraction, collapse admissibility, failure modes).
- Made the derivation of regimes explicit as induced persistence-and-admissibility profiles.
- Introduced a formal collapse admissibility criterion and three failure modes (identity instability, category error, hidden regime reintroduction), supported by worked examples and pairwise analysis.
- Clarified the derivation of the ENR regime and strengthened the lower-bound lemma.

Section 5 (Sufficiency: A Six-Regime Construction)
- Provided an explicit construction realizing the six regimes, demonstrating sufficiency and tightness.
- Specified a minimal relation set satisfying R1-R6 without hidden discriminators or additional regimes.

Section 6 (Interpretation of the Result)
- Clarified the result as a conditional structural bound and refined the notion of minimality.
- Explained how fixing identity and admissibility at the substrate level enables divergent extension through conservative specialization.
- Positioned the result relative to existing ontologies as a difference in design objective.

Section 7 (Related Work)
- Repositioned related frameworks to clarify alignment and differences in objectives.

The following provides specific responses to each comment and indicates where associated updates appear in the revision.

-----

Reviewer #1 summarized the paper and noted major problems with this work, especially that it:
 (a) does not motivate itself sufficiently, and
 (b) that it occasionally reads as a self-fulfilling prophecy.

RESPONSE: Agreed. Thank you for these remarks and for recommending specific improvements. The revision addresses each concern as summarized above and described below.

### Concern 1. Motivation and real-world relevance remain unclear

The core setting ("persistent disagreement" + "uncoordinated extension" + "neutral substrate") is asserted rather than grounded in concrete deployments. The introduction claims modern systems "increasingly operate" this way, but the paper does not give persuasive applications (e.g., specific accountability workflows, multi-jurisdiction regulatory reporting, cross-institution audit trails, etc.) nor evidence that existing ontology frameworks actually aim for neutrality in this strict sense. Suggestions:
1.1) add 2-3 concrete case studies (even short sketches) and

1.1) RESPONSE: Agreed. Three new diagnostic cases (multi-jurisdiction regulatory reporting, legislative history tracking, and cross-institutional provenance) have been added to the start of Section 1 (Introduction: Structure Under Disagreement). These cases are explicitly reused in Section 3 (Structural Requirements for Neutral Substrates) when motivating requirements R1–R6, and are revisited in Section 6 (Interpretation of the Result) to illustrate the behavior of the resulting regime structure.

1.2) explicitly name candidate frameworks/design patterns that purport to be "neutral substrates"

1.2) RESPONSE: Agreed. The revised Section 7.3 (Related Work / Upper Ontologies) now explicitly situates the problem relative to commonly used ontology frameworks, including BFO and DOLCE, and clarifies the design setting in which neutral substrate deployments arise.

1.3) then show where they fail the stated constraints.

1.3) RESPONSE: Agreed. The revised Section 7.3 (Related Work / Upper Ontologies) now clarifies that the contribution is not a critique of existing frameworks, but identifies points of structural under-constraint that arise when such frameworks are used as neutral substrates under the stated assumptions. In particular, distinctions required for extension-invariant identity and admissibility may be left to implementation or interpretive convention. The analysis makes explicit where additional commitments would be required to satisfy the neutrality and stability constraints.

### Concern 2. The Stable Reference Requirement is extremely strong and likely unrealistic
2.1) Section 2.3 effectively requires that entities never need to change "ontological status" (identity conditions / persistence regime) as extensions evolve. But many real scenarios do face Ship-of-Theseus-style identity pressure: the same "thing" is tracked through transformations, splits/merges, and re-identification, e.g., baking ingredients, dow, and bread rolls.

2.1) RESPONSE: Agreed. Section 2.4 (Stable Reference Requirement) now explicitly acknowledges that the stability assumption is strong and that engineering systems may address identity pressure through contextual or negotiated identity schemes.

2.2a) The paper needs to acknowledge that (a) strong reference stability may be unattainable in practice

2.2a) RESPONSE: Agreed. Section 2.4 (Stable Reference Requirement) now explicitly notes that strong reference stability may not be attainable in practical settings, and that systems often instead rely on versioning, contextual identity, or negotiated classification to manage identity pressure. The analysis in this paper is explicitly conditional: it concerns design settings in which stable reference must be preserved independently of interpretive convergence. In settings where identity is managed through versioning or contextual schemes, the stability assumption does not hold, and the lower-bound result does not apply.

2.2b) (2b) engineering solutions often treat identity as versioned, contextual, or negotiated (which the paper would likely classify as "hidden regimes" or reliance on interpretive layers).

2.2b) RESPONSE: Agreed and clarified. Section 2.4 (Stable Reference Requirement)
now explains that the analysis concerns design settings in which stable reference must be preserved independently of interpretive convergence and cannot be maintained through contextual or negotiated identity at extension layers. Under the neutrality and extension without coordination assumptions, such mechanisms rely on interpretive agreement and therefore do not satisfy the substrate-level stability requirement. The diagnostic cases illustrate situations in which such reliance is not admissible.

2.2c) Either (2c) defend why this strength is necessary for the target applications, or discuss relaxations and how the bound changes if stability is weakened.

2.2c) RESPONSE: Agreed. The revised Section 6 (Interpretation of the Result) clarifies that the lower-bound result is conditional on the stability assumption. If stability is weakened, the bound derived in the paper no longer applies. Conversely, the strength of the assumption is what enables extension-invariant identity across incompatible frameworks, which is required in the target accountability settings.

### Concern 3. Why minimize explicit structure at all?
The optimization criterion (Section 2.4) frames minimality as "minimize explicit identity-and-persistence regimes" and rejects "reductions" that smuggle distinctions via roles/flags/context. Two issues:
3.1) The reason to minimize is not well justified. Many engineering contexts prefer
explicit richness (more kinds, more typed relations) to reduce ambiguity
and auditing cost, even under disagreement.

3.1) RESPONSE: Agreed. The revision clarifies that the minimality criterion is methodological rather than prescriptive. The analysis asks which identity-and-persistence distinctions are unavoidable under the neutrality and stability constraints. In particular, distinctions are considered eliminable only if they can be removed without reappearing as implicit structure (e.g., through roles, flags, or contextual predicates). Where such reintroduction occurs, the apparent simplification does not reduce structure but relocates it to the extension layer, violating extension-invariant admissibility. Section 6  (Interpretation of the Result) clarifies this criterion and its implications.

3.2) The exclusion of "hidden regimes" makes the objective feel like a scope stipulation rather than a neutral modeling desideratum.

3.2) RESPONSE: Agreed. Section 6.3 (Why Hidden Regimes Are Excluded) presents the exclusion of hidden regimes as a consequence of the neutrality and stability constraints rather than as a modeling stipulation. As stated there, such mechanisms rely on interpretive convergence
and are therefore incompatible with the requirement that substrate-level admissibility be preserved under persistent disagreement.

### Concern 4. R1-R6 read like asserted scope definitions, not well-supported necessities
4.1) The paper says R1-R6 are "necessary capacities" for accountability substrates (and "not derived from any particular domain"), but they are presented as if they were close to universal.

4.1) RESPONSE: Agreed. The revised Section 3 (Structural Requirements for Neutral Substrates) makes explicit that R1-R6 describe representational capacities, and that they are requirements for neutrality under the stated assumptions and are not intended as general claims about ontology design.

4.2) This is exactly where the argument feels self-fulfilling: R1-R6 are then mirrored almost one-to-one by K1-K6 (Section 5.1), making the "result" partly look like a restatement of the chosen requirements.

4.2) RESPONSE: Agreed. Section 4 (Necessity: A Lower Bound on Ontological Structure) now makes the derivation explicit by showing how persistence and admissibility profiles induced by the requirements generate the regimes under the collapse admissibility criterion. In particular, the regimes are not introduced as restatements of R1–R6, but arise as the minimal partition under which admissible relations and persistence conditions remain invariant under extension. Attempts to collapse regimes either violate extension-invariant identity, produce category error, or reintroduce hidden discriminators. The result derives structural constraints on individuation from the stated assumptions rather than restating requirements.

4.3) Concrete concern example: R4 (Time-indexed occurrence) is asserted as required. But it's not obvious this is necessary for every accountability substrate. Many accountability claims can be tracked via records, states, or obligations without committing the substrate to a specific occurrence ontology—especially if "occurrence" individuation itself is contested.

4.3) RESPONSE: Agreed. Section 3 (Structural Requirements for Neutral Substrates) now clarifies that R4 is not introduced as a modeling preference for events, but as a representational requirement forced by the need to anchor temporal realization independently of interpretive commitments. Representations based solely on records, states, or obligations can describe occurrences, but do not provide a substrate-level referent for them. As a result, participation and provenance relations must either attach to descriptive artifacts or be reconstructed from them. Under persistent disagreement, such representations make identity and admissibility dependent on interpretive reconstruction, violating extension-invariant reference as required by R1. Attempts to enforce stable anchoring within such representations either introduce identity conditions through relations or reintroduce a distinct regime implicitly (e.g., via special record types), thereby violating the admissibility criterion or the exclusion of hidden regimes. Section 3 makes this explicit through requirement-specific arguments and examples, showing that without a regime that fixes temporal realization, accountability comparisons cannot be maintained under incompatible extensions.

4.4) Suggestion: For each of R2-R6, give either (i) a brief argument schema ("without Rk, accountability comparisons fail because …"), or (ii) domain-driven evidence/examples showing that capacity is required in the target applications.

4.4) RESPONSE: Agreed. Section 3 (Structural Requirements for Neutral Substrates) now provides, for each of R2-R6, a brief argument schema showing that the corresponding capacity is necessary under the neutrality and extension-stability constraints. In each case, eliminating the capacity does not remove the underlying distinction, but forces it to be represented either implicitly through roles, flags, or contextual predicates, or through interpretive reconstruction from descriptive artifacts. Under persistent disagreement, these alternatives make identity or admissibility dependent on interpretive convergence, violating extension-invariant reference as required by R1. Section 3 makes these failure modes explicit, showing that each requirement corresponds to a representational distinction that cannot be eliminated without either embedding causal or normative commitments in the substrate or reintroducing hidden regimes under the stated constraints.

### Concern 5. Verbosity and repetition (and citation style)
5.1) There is substantial repetition and rephrasing, e.g., Sections 2.3 vs .3.1.

5.1) RESPONSE: Agreed and addressed. The revision reduces repetition across sections, in particular by consolidating overlapping statements about stability and neutrality between Section 2.4 (Stable Reference Requirement) and Section 3.1 (R1: Stable Identity and Persistence  (Global Constraint)), and streamlines the presentation throughout.

5.2) Also the citation format "Author [Year]" throughout hurts readability in dense passages (same issue as the other paper).

5.2) RESPONSE: Agreed. Citation format has been revised to standard (author year) style throughout.

### Concern 6. Section 4.2 needs at least one worked "collapse error" example
6.1) Section 4.2 outlines three failure modes of collapsing regimes—identity instability, category error, hidden-regime reintroduction—but does not provide a crisp, worked example.

6.1) RESPONSE: Agreed. Section 4.4 (Pairwise Collapse Analysis) now includes explicit collapse analyses with worked examples, including OBL/ENR, OBL/NOR, NOR/CTX, NOR/REC, and OCC/ENR, together with a summary table and an exhaustive characterization of failure modes. In addition, Appendix A. Complete Pairwise Collapse Enumeration provides all 15 unordered pairs classified by primary failure mode under the admissibility criterion of Section 4.3 (Collapse Admissibility Criterion).

-----
Reviewer #2 summarized the paper and noted:

1.0) It appeared at first that this paper would address in more detail something I flagged as an interesting direction opened up by the other one -- how to axiomatize certain relationships and entities so as to leave room for subsequent, potentially divergent, specializations. However this is not what is done here.

1.0) RESPONSE: Agreed. In the revision, Section 6 (Interpretation of the Result), specifically Section 6.6 Implications, now makes explicit how the substrate is axiomatized so as to support divergent specialization. In particular, identity conditions and admissible relations are fixed at the level of identity-and-persistence regimes, while causal and normative commitments are externalized to extensions. This separation ensures that extensions may introduce incompatible causal or normative structure through conservative extension without altering the identity or admissibility conditions of substrate-level entities. The six-regime construction therefore functions as an axiomatization pattern: it fixes the minimal identity-and-persistence structure required for stable reference, while leaving causal and normative structure open to divergent specialization.

2.0) Much like the other paper, there is a lot of text spent on, at least apparently, trivial inferences.
Thus, the requirements of section 3 map almost one to one to the necessary persistence regimes of section 4, leaving little to do for a proof. I will discuss the one exception below, but first, I will remark that the list of requirements of section 3, and the list of persistence regimes, are both very sensible.
This is good, but I doubt it is sufficient for a paper in Applied Ontology because it so happens that the distinctions requested by the paper are also observed by all the foundational ontologies I am aware of.
Thus, there is little in the requirements proposed here that seems to be something the ontology engineering community at large has somehow overlooked so far. The exception to the one to one mapping from requirements to persistence regimes
is "3. Acted upon referents". It does not explicitly correspond to any of the requirements,
and it is the one place where it would be better to spell out the necessity proof. I have an intuition as to why this category is there -- because it is intuitive for a "non-agentive endurant" category to be in an ontology (and again, foundational ontologies tend to also make such a distinction). But this is not a persistence regime whose necessity is obvious enough to be swept under a proof sketch rug. Let us accept that time indexed occurrents involve
obligation bearing entities who are causally responsible or attributed some agentive role etc. to drive the occurrent;
in short, let us accept that obligation bearing entities can be the agents of occurrents. In plainer English, people can be responsible for their actions. But it also seems reasonable to accept that actions can affect other people directly. Therefore, the class of entities that can be the patients (ie the acted on things) of time indexed occurrents
overlaps with the class of obligation bearing entities. Having established that, let us postulate further that all physical entites/entities that can be patients of time indexed occurrents are also obligation bearing.
What is logically inconsistent in this postulation?
It is rather animist, sure, but then why is this viewpoint not admissible?
Even more, this animist viewpoint does not contradict in-scope individual statements of obligation that some other, non-animist interpretation would make.
By in-scope individual statement of obligation, I mean a statement made from some viewpoint about particular individuals, asserting that an individual which that viewpoint recognizes as obligation bearing has (or has not) some obligation. This is because the animist viewpoint asserts that a rock could bear obligations;
it is also happy with the rock's list of obligations being empty. All of this makes it so that the decision as to whether there can be physical entities that are not obligation bearing can be postponed to the viewpoints themselves.
I am not arguing that it should, I am just saying that it seems logically possible to do so.

2.0) RESPONSE: Thank you for highlighting this point. The necessity of the acted-upon referent regime (ENR) is indeed the least immediate part of the lower-bound argument, and the revision strengthens this point in two ways.
First, Section 4.2.6 (Enduring Non-Normative Referents) now makes explicit that ENR is not postulated, but induced by the joint satisfaction of R2-R5. These requirements presuppose stable reference to enduring entities that may participate in occurrences or be subject to regulation or inspection, while not thereby bearing obligations or grounding authority. This yields a persistence-and-admissibility profile in which participation and measurement relations are admissible, but normative attribution is not.
Second, Section 4.4.1 (Category error: Obligation-bearing and Enduring non-normative referent) expands the collapse analysis for OBL/ENR. The issue is not whether it is logically possible to treat all enduring entities as obligation-bearing (e.g., under an animist interpretation), but whether such a collapse is admissible under the neutrality and extension-stability constraints. If ENR is identified with OBL, normative attribution relations become structurally admissible for all enduring referents, embedding normative commitments at the substrate level. If, instead, such relations are restricted to a subset of instances, implementations must introduce discriminators (e.g., flags or predicates), thereby reintroducing the distinction at the extension layer.
Appendix A provides a complete enumeration of all pairwise collapses and classifies OBL/ENR as a category error under the admissibility criterion, showing that this is not an isolated case but part of a systematic failure pattern. The necessity of ENR therefore follows from the admissible-relation criterion and the exclusion of hidden regime reintroduction, not from assumptions about which entities can bear obligations.

3.0) As before, what I see in the paper is either trivial or wrong, and merits a reject. On the chance that there is a severe misunderstanding on my part, I rate this as a "major revisions needed".

3.0) RESPONSE: Thank you for the critical assessment and the chance to clarify the work. The revision addresses the concern that the result may appear trivial by making explicit that the paper does not propose new ontological categories, but derives a structural lower bound on identity-and-persistence regimes under the neutrality and extension-stability constraints. While the resulting distinctions resemble those found in foundational ontologies, the contribution is not the inventory of such distinctions, but the demonstration that such distinctions are unavoidable if one requires extension-invariant identity and the exclusion of hidden discriminators under persistent disagreement. To make this explicit, the revision strengthens both the derivation and the collapse analysis, particularly for the least immediate case (acted-upon referents), as detailed below.

To focus the response, here again are two questions.
3.1) Question 1 Can the author spell out the proof for why acted upon entities
are necessary as a distinct mode of persistence from obligation bearing entities?

3.1) RESPONSE: Yes; Section 4 now provides an explicit derivation of the acted-upon referent regime (ENR) from the joint satisfaction of R2-R5, and an expanded collapse analysis (Section 4.4.1) showing that identifying ENR with obligation-bearing entities violates the admissibility criterion.
Specifically, such a collapse either makes normative attribution relations structurally admissible for all enduring referents, embedding normative commitment at the substrate level, or requires discriminators to restrict those relations, thereby reintroducing a hidden regime. The necessity of ENR therefore follows from the admissible-relation criterion rather than assumptions about which entities can bear obligations.

3.2) Question 2 Can the author describe what their persistence modes bring new to the table compared to such classics of
foundational ontologies such as the categories of Endurant/Continuant/Object (with typical subclasses such as PhysicalObject and Agent), Perdurant/Occurrent/Event, Quality, Norm, Situation?

3.2) RESPONSE: Yes; the revision clarifies that the contribution is not the introduction of new ontological categories, but the derivation of a minimal partition of identity-and-persistence regimes under the stated constraints. Foundational ontologies often include distinctions corresponding to enduring entities, occurrences, normative structures, etc., but these are typically introduced on conceptual or modeling grounds.
In contrast, this paper shows that, under neutrality and extension-invariant identity, such distinctions are structurally forced: any attempt to collapse them either violates extension-invariant identity, produces category error, or reintroduces hidden discriminators. The result therefore provides a constraint on ontology design: it identifies which distinctions are structurally unavoidable for substrates intended to support accountability under persistent disagreement.

-----

We believe the revision addresses the reviewers' concerns and makes the contribution of the paper more precise.

Again, many thanks to both reviewers.
The paper is significantly improved because of their input.



Updated title: Substrate Stability Under Persistent Disagreement: Structural Constraints on Individuation in Neutral Ontological Substrates
