# ChimpBench

An unscripted 3D chimpanzee society grounded in wild primate field data, built to test whether a tiny memoryless decision model looped with state and perception can learn wild behavior.

Yes, I am a fan of Chimp Empire. That isn't why I built ChimpBench.

In [Your Agent Needs a Thalamus](/notes/your-agent-needs-a-thalamus) and [Tiny Lessons](/notes/tiny-lessons), I argued that always-on agents shouldn't stream every moment into a giant frontier model. They need selective gating, deterministic state, and small decision models that can steer behavior cheaply at the moment a choice actually matters. I wanted a hard, continuous, multi-agent world to stress-test that architecture, somewhere a giant model calling an API thousands of times a day is obviously unfeasible and you have no choice but to make a small loop work.

Wild chimpanzees turned out to be the right testbed. You can't fake a chimpanzee society with a toy gridworld. Decades of field studies from Kibale, Gombe, and Taï give you real numbers to fail against: daily travel distances, activity budgets, fruit-season fallback feeding, grooming reciprocity, border patrols, interbirth intervals, and even controlled field experiments like stranger pant-hoot playbacks and model snakes placed on a trail.

So I built an unscripted 3D forest modeled on Kibale National Park in Uganda, home to Ngogo and Kanyawara, with 49 chimpanzees split across three unevenly matched communities (West, East, and North) over an 8 km map. Nothing in the society is scripted. Rank ladders, alliances, fights and reconciliation, border patrols, colobus hunts, female dispersal, and fission-fusion parties all have to emerge from a 15-second perception, state, and choice loop. You can think of it as the pirate harness version of a Liquid Neural Network, with a tiny decision model sitting at the very end.

[Open the live ChimpBench simulator](<https://chimpbench.pages.dev>) · [Read the About & field-data guide](<https://chimpbench.pages.dev/about>) · [Inspect the repo](<https://github.com/juanbermudez/chimpbench>).

![ChimpBench at dawn on day one, following West alpha Tavuni in his night nest as he pant-hoots while Oyaku begins travelling and Yerubi pant-grunts](</images/posts/chimpbench/overview-dawn.webp> "Dawn, day one (07:02, 28 September). Tavuni, the West alpha, pant-hoots from his night nest while Oyaku starts moving and Yerubi pant-grunts below. Field log and range map sit on the left; West, East, and North communities, active parties, and rank-ordered members sit on the right.")

## The whole design in three lines

The project's guide puts it in three short sentences: code writes the menu, the chimp's own state sets the scores, and a weighted draw (or a model) picks one. The rest of the harness exists to keep each of those parts honest.

Only the simulation mutates world state. The 3D forest, spatial audio, UI, and browser saves only read it. Time advances in 15-second ticks of forest time. On every tick, each living chimp updates its body and inner state, and most ticks end right there. A chimp is only asked to decide when its current bout finishes or something interrupts it: a charge, a distant pant-hoot, a storm breaking, a snake on the trail. At that decision point it perceives, code builds the legal menu, a chooser picks, and code validates that pick before the act starts.

<StudioFigure id="chimpbench-loop" />

## Perception: only what this chimp could know

The packet a chimp decides from is built strictly from its own senses and memory, never from global world state.

- **Sight.** 35 m by day and 10 m at night on the field map. Rain cuts sight by up to 30%, and climbing more than 4 m up a tree adds 15%.
- **Food.** Fruiting trees in sight are ranked by fruit divided by `(1 + distance / 60)`, and the top five go in.
- **Others.** Up to eight nearby individuals, by name, relation, bond, tension, and what they are doing.
- **Calls.** A pant-hoot carries 1,000 m, a scream 300 m.
- **Memory.** A three-tier self-summarizing diary: recent moments in detail, monthly summaries over the past year, and yearly summaries kept for life, plus remembered food trees and water sources (once a stream ford is found, it is remembered for good).

What the chooser is never told: anything out of sight, earshot, or memory, internal world IDs, or which option the hand-written rules prefer. There is no artificial sensor noise. Perception is plain geometry, and stochasticity lives in the choice.

In ChimpBench, perception is written by hand. The part I wanted to learn is the policy that reads this packet and picks.

## Inner state: gauges that fill and leak

In the default browser world, inner state starts as simple gauges from 0 to 1 moved by fixed rates on every tick. Hunger rises 0.06 an hour awake and 0.022 asleep. Social need rises 0.035 an hour awake. Stress relaxes 0.25 an hour toward a floor of 0.05.

![ChimpBench following Dembiri, an adolescent male, with his internal state in the right-hand panel](</images/posts/chimpbench/close-party.webp> "Close view following Dembiri (13, rank 8 of 8 West males) resting beside Nkeru. His Overview panel exposes the live internal state: hunger 37, thirst 22, social need 48, personality dials, skills, and recent episodes.")

The mechanistic working base used for research runs replaces those timers with real conserved physiology: an energy and digesta gut ledger (exact kcal conservation from ingestion through foregut bulk and hindgut fibre fermentation to body reserves), a water deficit ledger in millilitres, two-process circadian sleep pressure, thermal load, and three slow hormone-like states. Each slow state is a leaky integrator stepped every 5 forest minutes:

```text
S <- S + (target - S) * (1 - e^(-dt / tau))
```

Here `tau` is 3.4 hours for stress (cortisol-like), 6 hours for competitive arousal in adult males (testosterone-like), and 1 hour for affiliation (oxytocin-like). The target comes from the body and from perception: stress settles higher when energy reserves drop or strangers come into view. Events add bounded kicks, `S <- S + k * (1 - S)`, so a state can never exceed 1.

## Where the Liquid Neural Network comes in

A liquid time-constant network, from Hasani, Lechner, Amini, Rus, and Grosu, is built from leaky units whose time constant changes with input and state:

```text
dx/dt = -[1/tau + f(x, I)] * x + f(x, I) * A
```

When the input drives `f` up, the unit responds faster. That is the one relation I borrowed. In ChimpBench, stress above its target decays with a time constant of `3.4 h / (1 + affiliation)`. A chimp who was just groomed by a close ally gets over a lost charge faster than one sitting alone. One state sets the relaxation speed of another, and perception sets where both are heading.

<StudioFigure id="chimpbench-liquid" />

The analogy breaks in three places, and I want those breaks out in the open:

- **Nothing in the state circuit is learned yet.** In a real liquid network, the gates are trained. Here every gate, weight, and time constant is a number I wrote down, and most of them are design choices.
- **Only one time constant moves continuously.** Stress is the only state whose decay speed depends on another state's level. The rest keep fixed time constants or switch between awake and asleep regimes.
- **There is no ODE solver and no backpropagation through time.** Each step is an exact exponential update over 5 minutes.

So the body and endocrine circuit are hand-wired, and the only learned part sits at the end. The project's own definition is blunt about it: "Recurrent" names the state-perception loop, not learned recurrent weights inside the model.

## Behavior, field experiments, and the chooser seam

There are 30 possible acts. At a decision point, code gathers what is legal for this chimp right now (age, sex, time of day, and situation all gate them). Under the built-in rules, hand-written formulas score each option from the chimp's state: hunger raises feeding, social need and bonds raise grooming, rank and tension shape greetings or charges. If nothing salient has changed since the last decision, an intention gate holds the current act. Otherwise a softmax at temperature 0.164 turns scores into probabilities, and the seeded generator draws one. Same seed, same inputs, same world.

A decision model swaps into exactly one place: the pick. It reads the chimp's local packet and returns a probability distribution over the legal options. Code checks that the pick is still legal and not stale before executing it.

To test whether a chooser actually reacts to perception rather than memorizing routines, the app includes built-in field experiments modeled directly on primatology studies: playing a hidden stranger's pant-hoot from the edge of the range (Wilson, Hauser, and Wrangham 2001), placing a fake viper on a trail (Crockford et al. 2012), triggering a storm or sudden drought, ripening a giant fig crop, or removing the alpha male. Experiments run on deep copies so you can inspect the exact `Before` and `After` decision distribution inside the `Mind` tab.

![Stranger pant-hoot playback experiment in ChimpBench, showing Tavuni switching from Forage at 35% before the call to Flee at 100% after hearing a stranger 300 m north](</images/posts/chimpbench/experiment-shift.webp> "Stranger pant-hoot playback (Day 1, 08:45). Before the stimulus, the decision model gave foraging at a fig 35%. After Tavuni hears a stranger male calling from 300 m north, the model shifts to Flee at 100% (337 input tokens, 5 options), matching the rules and the field pattern where small parties back off while large male parties advance.")

## What happened when I trained a tiny decider (and why cloning hit a wall)

I started with `GLiNER2.5-Decide` (~340M parameters, small enough to run locally in a browser or on a laptop). Wiring a classifier to a dynamic option menu was the easy part. The hard part was training data: no field study logs a wild chimpanzee's next action from an eight-option menu, so every early training run had to get labels from somewhere. Every source taught a different lesson:

- **An LLM with a rubric.** Early rounds labeled 1,200 contexts with an LLM following three personas (baseline, aggressive, collaborative) and trained a LoRA adapter for each. Each learned its persona (0.745, 0.74, and 0.785 agreement vs. 0.46, 0.415, and 0.53 untuned), but whole-population 3-day runs over-fed: 0.59 to 0.71 of the day against the wild band of 0.33 to 0.50.
- **The hand-written rules.** An adapter trained on 3,122 rules decisions matched the rules 0.61 of the time on held-out draws, up from 0.29 untuned and 0.19 chance.
- **Neutral wording exposed leakage.** Stripping the rules' phrasing down to plain act-and-target names dropped that 0.61 straight to 0.39. More than half of the apparent gain over chance came from wording clues leaking the rules' answer.
- **Real wild choice records.** Fine-tuning on 740 wild grooming choices from Ngogo, and later 557 from Taï, did no better than the untuned model. A one-line heuristic (groom whoever groomed you first most often) tied the best adapter.
- **Whole-population closed loop.** Putting every adult on the rules-taught adapter for nine simulated days kept everyone alive and nesting, then collapsed them into couch potatoes: adult males ranged 0.89 km/day against 2.28 km on the rules and a wild band of 1.5 to 3.5 km/day.
- **Hosted GPU run on Endor.** On 19 October, a hosted Endor fine-tune pushed rules agreement from 0.44 to 0.80 in 23 minutes for 62 cents. It still couldn't drive the app: the verbose packets pushed 765 of 794 `go_to_food` tree-target rows past `GLiNER2.5-Decide`'s 512-token cap, and local YAML vs. hosted JSON drifted on identical weights.

<StudioFigure id="chimpbench-training" />

Stepping back from those six runs made the real failure mode obvious. It wasn't that small decision models can't steer a chimp. It was that **every single run tried to solve a closed-loop embodied control problem with supervised behavior cloning**:

1. **Cloning hand-written rules caps you at the rules.** Even at 99% agreement, you've only built a lossy compression of your own heuristics, and small step-by-step cloning errors compound in closed-loop rollouts into sedentary drift.
2. **Rules still leaked into the menu.** Even with neutral wording, Stage 1 menu construction still sorted candidate acts by rules score to pick the top eight options.
3. **Sequential 1-world stepping killed iteration speed.** The TypeScript simulator alone runs at 0.13 seconds per simulated day, yet stepping one world at a time against a local MPS worker took ~17 GPU-minutes per day (roughly a 7,800x slowdown).

![The whole 8 km Kibale forest from above, showing West, North, and East community ranges, party markers, and the stream](</images/posts/chimpbench/map-scale.webp> "The 8 km field map from above: West, North, and East community ranges, live party markers, and the stream crossing the forest (scale bar: 500 m). When closed-loop behavior cloning drifts, animals stay clustered near a single patch instead of ranging across these territories.")

## Give the world something real to vary against

Food availability changes what a sensible decision looks like. The default forest steps through twenty years of real monthly Ngogo ripe-fruit aggregates so no two years repeat and lean seasons genuinely squeeze energy reserves.

<ChimpBenchChart chart="fruit" />

These are field-data aggregates, not simulated outputs. The original observations come from Potts and colleagues; ChimpBench derives the monthly summaries, leaves missing months missing, and keeps fruit and rainfall on separate scales.

## Keep the failures in the picture

Matching a number you tuned a rule to hit proves very little. ChimpBench's virtual field observer follows simulated chimps the way primatologists follow wild ones and scores runs against `data/targets.json` (150 cited wild targets in the current repo: 38 fitted and 112 held-out, with 104 clean held-out rows uncompromised by protocol updates). Encoded, tuned, and compromised targets never count as passes.

<ChimpBenchChart chart="validation" />

This chart is a dated rules-only snapshot from 29 September 2026 (no learned model involved): 8 held-out targets passed and 18 failed on tuning seeds, while fresh seeds showed 7 passes and 15 failures. The movement audits on the [About page](https://chimpbench.pages.dev/about#ranging) expose an even sharper truth: even the hand-written rules produce day paths that are far too twisty (median straightness 0.23 vs. 0.47 at Gombe and 0.50 at Taï, with sharp 180-degree reversals) and home ranges 2.7x to 12.4x smaller than wild communities despite matching core/periphery shape. The rules aren't a gold ceiling.

Matching targets is weaker still when most of the simulator's constants are your own engineering choices. Every parameter lives in a registry tagged by evidence type, and most of them are design assumptions rather than measured primate biology:

<StudioFigure id="chimpbench-params" />

## What I'm doing next: ChimpBench v2

The October experiments answered the wrong question ("can a 340M classifier imitate 147 hand-written rules?"). The next version strips away the scaffolding and tests the real hypothesis behind *Tiny Lessons*:

> **Strip the hand-written behavioral rules out of the policy and menu, keeping only conserved physics, egocentric perception, multi-timescale internal state, and a score-blind legal action space. Can a tiny memoryless decider trained in closed-loop RL on intrinsic homeostatic survival learn wild-like chimpanzee behavior, beat hand-written rules on the 104 sealed held-out wild targets, and adapt faster to novel ecological perturbations when backed by language priors?**

Four concrete engineering and research changes are underway right now:

1. **Score-blind legal menus and compact packets.** Decouple physical legality from rule valuation completely so no model can game option ordering, and lock a single canonical neutral packet under 256 tokens (zero truncation, identical format across local simulation and hosted inference).
2. **Vectorized multi-world rollouts.** Step 16 to 64 worlds in parallel inside one process without running heavy field observers on training ticks, turning 17 GPU-minutes/day into batched rollouts fast enough for real closed-loop RL.
3. **Closed-loop Homeostatic RL on Endor.** Instead of supervised cloning, train on Endor's updated `0.9.0` training API using live-GPU batched rollouts (`run.predict`) and KL-regularized soft-target policy improvement (MPO / Advantage-Weighted Regression), starting from Keramati and Gutkin's physiological drive-reduction framing: reward each chimp strictly on reducing internal energy, water, sleep, thermal, injury, and stress deficits (zero field targets in Arm A; adding only the 38 fitted targets in Arm B, with all 104 clean held-out targets sealed until final evaluation).
4. **A clean scaling and transfer ladder.** Benchmark a ~100K-parameter numeric Micro-MLP against tiny language-grounded Endor decision models (`fastino/gliner2.5-decide` at 0.5B, `mapika/decider-2b` at 1.9B with a 16k-token window, and 4B deciders) and a 27B generalist, not just on the sealed wild targets, but on unseen field perturbations (stranger playback, snake model, drought, alpha removal) and state ablations (removing endocrine leaky integrators, memory, or event gating).

I'm publishing this before the v2 training numbers exist on purpose. The whole point of pirate research is to put the harness, the failures, and the falsifiable question in the open first, then let the closed-loop scorecard decide whether the idea survives.

## Source notes

Juan Bermudez, [ChimpBench](<https://github.com/juanbermudez/chimpbench>) and [About ChimpBench](<https://chimpbench.pages.dev/about>) - the live 3D simulation, limited-percept packet, legal-action checks, field experiments, movement audits, and all October training results quoted here.

Hasani, Lechner, Amini, Rus & Grosu, [Liquid Time-constant Networks](<https://arxiv.org/abs/2006.04439>) - continuous-time leaky units whose time constant depends on input and state, the relation ChimpBench's stress-affiliation coupling borrows.

Keramati & Gutkin, [Homeostatic reinforcement learning for integrating reward collection and physiological stability](<https://doi.org/10.7554/eLife.04811>) - the drive-reduction reward formulation behind ChimpBench v2's pure-homeostasis training arm.

Fastino, [GLiNER2.5-Decide](<https://huggingface.co/fastino/GLiNER2.5-Decide>), and The Token Company, [Endor](<https://endor.thetokencompany.com/docs>) - the small decision models and custom-model training/serving runtime used for ChimpBench.

Wilson, Hauser & Wrangham, [Does participation in intergroup conflict depend on numerical assessment, range location, or rank for wild chimpanzees?](<https://doi.org/10.1006/anbe.2000.1706>) - the stranger pant-hoot playback test replicated in ChimpBench's field experiments.

Crockford, Wittig, Mundry & Zuberbühler, [Wild chimpanzees inform ignorant group members of danger](<https://doi.org/10.1016/j.cub.2011.11.053>) - the snake-model alarm test replicated in ChimpBench's field experiments.

Mielke, Preis, Samuni, Gogarten, Wittig & Crockford, [Flexible decision-making in grooming partner choice in sooty mangabeys and chimpanzees](<https://doi.org/10.1098/rsos.172143>) - the Taï grooming choice dataset used in the wild-trained adapter tests.

Potts, Watts, Langergraber & Mitani, [Ngogo fruit-production study](<https://doi.org/10.1111/btp.12764>) - the 20-year Ngogo phenology dataset ([Dryad data](<https://doi.org/10.5061/dryad.gf1vhhmk8>), CC0). Monthly aggregates are derived by ChimpBench and are not endorsed by the authors.