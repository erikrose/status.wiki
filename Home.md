# Done Things

## Highlights through 2019-08-14
* Made 1:1s less statusy, more pair-programmy or design-explorey.

## Highlights through 2019-07-30
* Reviews reviews reviews
  * Update freeze-dry to 0.2.4
  * Update all dependencies
  * Add fathom-serve tool
  * fathom-extract
* Spot-check Vlad's Shopping samples

## Highlights through 2019-06-13
* Finish reviewing Fathom research proposals
* Make Whistler demo table poster
* Write Whistler lightning talk
* Vlad is labeling large page sections
* File Lauren's bug-a-palooza w.r.t. the 67.0.1 update and chase that.
* Present Fathom to Smoot team.

## Highlights through 2019-05-30
* Prep SMOOT Fathom overview
* Write a syntactical unifier (better Fathom feature language research)
* Release FathomFox 3.1
  * Add an Evaluate button to the Trainer, useful for ruleset debugging.
  * Add a Base URL field to the Vectorizer, which saves a lot of find-and-replacing on page filenames.
  * Add a Retry On Error checkbox to the Vectorizer so retrying can be disabled during ruleset debugging.
  * Document Vectorizer.
* Publicize Fathom research grant
* Sign up for an EngOps lightning talk at Whistler
* Fix Fathom docs build.
* Release Fathom 3.0

## Highlights through 2019-05-23
* Come up with a broadly applicable, durable accuracy metric.
* Work with Javaun on Q3 OKRs.
* Write a few thousand words of [new Fathom 3 docs](http://mozilla.github.io/fathom/training.html#).

## Highlights through 2019-05-16
* Write interview plan. Interview.
* Work on big doc update for Fathom 3.0.
* Figure out what WAVE is doing for header detection, toward Fathom + Accessibility.

## Highlights through 2019-05-09
* Vlad labeling popups
* Rewriting docs and making API tweaks for Fathom 3 final release
* Add false-positive and -negative metrics to trainer.
* Edit hiring scorecard
* Write Lockbox PoC final report

## Highlights through 2019-05-02
### Fathom
* Revamp trainer to appreciate and not punish successful negative samples.
* Came up with a Fathom question for the Mozilla research grant.
* Test how differing-magnitude features train out. It oscillates for awhile, then Adam finally tamps it down. Stick to same magnitude if you can, for early-stopping ease. Going up to 10 doesn't hurt accuracy at all and doesn't induce oscillation.
* Fathom now accepts boolean features, for brevity.
* Discover that we actually could use conserveScore(), for merging disparate type-streams together. Will add that back in at some point.
* Trainer: Overlay a graph on confidences so low-scorers stand out.
* FathomFox: Add Base URL field and the ability to disable retrying (for ruleset debugging) to FathomFox

### LockBox PoC
* Add username smells for...
  * create-like wording on headers above username fields.
  * having >1 password field.
  * number of text inputs in the form
  * headings that talk about account creation.
  * "create"-ish buttons.
* Write entire Next recognizer
  * 12 smells

## Highlights through 2019-04-11
### Fathom
* A rough [transcript](https://gist.github.com/erikrose/46daa582416c41b72d49d0557505f3b0) of login-form PoC work. Some high-level points:
  * Add rules for ancestor IDs and classes. Made it worse (85% pagewise accuracy). Hmm. Could be email signal mixing.
  * Hone notion of visibility to disregard offscreen elements, solving several failures.
  * Broke out "email" keyword as a separate smell, and we're suddenly at 95→100% success and, even more impressively, tagwise confidence is at 1.0!
  * Lots of other tweaks. Hit 100% on 40 samples with 100% tagwise confidence as well.
  * Add overfit-detecting early stopping to trainer.
  * Hit 100% on 59 validation samples (after training on 40).
  * Mined FF's built-in password filling for features. Sparse. Solving different problem.
  * Next, I'll add more false-positive bait. Teaching trainer a better notion of pagewise success for negative samples.

### Other
* Weigh in against adding piwheels hashes to certbot-auto.
* Read technical section of Vereign whitepaper, share notes. Seems unbroken. Not sure yet whether it solves a problem that S/MIME doesn't.

## Highlights through 2019-04-04
* TF doesn't parallelize any better than Torch.
* Advise certbot on wrapping the os module for mode safety on Windows
* Release NN-based Fathom training tool.
* Switch to Adam optimizer, which is much more insensitive w.r.t. learning rate and just generally more hands-off.
* Identify some smells for username field detection. Implement the first. Bam, 95% accurate on 20 samples.
* Finished with UToronto students. Reviewed their final presentation.
* Requested account on Pascal box.
* Published pop-up URLs.
* Fix BAD-element labeling in FathomFox.
* Add Train One Step button in FathomFox for debugging.
* Wrote fathom-unzip (for preposterously long zipped filenames) and fathom-pick (for corpus splitting) tools.

## Highlights through 2019-03-28
* Finish making Fathom tests pass in the new-math world.
* Publish [Fathom 3.0a1](http://mozilla.github.io/fathom/versions.html#a1). Basically just missing documentation updates.
* Review certbot dependency-updating tool.
* Port fathom-trainees to Fathom 3. Prove NN math adapts to pop-up overlay problem.
* Polish NN tuning tool for mortal use.
  * Help
  * CLI args for hyperparams
  * Copy-and-paste-ready printing of results
* Show full 0 and 1 feature values converge no slower than 0.08 and 0.9.
* Hatch several plans for compound entity support in a NN world.
* Release FathomFox 3.0.

## Highlights through 2019-03-13
* Implement feed-forward NN for Fathom 3.0, with internal weights and biases.
* Start bringing tests up to date with the last few months' sketched changes.

## Highlights through 2019-03-08
* Finished NN spike of Fathom
  * Stopped training oscillations. (Was a bad accuracy definition.)
  * Got back onto BCE loss, which gives us confidences for free.
  * Added a validation set. Seems to not be overfitting.
  * Graphed confidence distribution. Very bimodal. Hardly any confident errors. Very encouraging.
* Read up on RNNs for possible future feature learning on web pages.

## Highlights through 2019-02-28
* Got nulls out of product-image feature vectors. (Extracting features really makes it clear when things are going wrong!)
* Calculated per-doc accuracies and confirmed that NN-based coeffs can be round-tripped back into Fathom.
* Rigged up TensorBoard. Massaged hyperparams.
* Chasing oscillations in loss and accuracy.
* We have a LB/Fathom PoC proposal drafted.
* Capturing login-form corpus.
* Met McCroskey, Project SMOOT + Fathom
* We landed pipstrap support for Windows (for certbot).

## Highlights through 2019-02-21
* Factor out page visitation framework in FathomFox. Reuse it in both the Corpus Collector and the Vectorizer.
* Fix yet more bad visitation behavior. Dodge duplicate onUpdated events, add retries to work around listeners that should exist but don't for a moment, and add a user-configurable delay to allow for styling to take effect.
* Extract feature vectors for prices. Did perceptron-based tuning: got 96% per-tag training accuracy in 0.5s. And it turns out that's without knowing the product images. And that's on the additive, confidence-happy math. The kind I couldn't get over 73% with the annealer.
* Working on measuring per-doc accuracy, proving NN-tuned coeffs work when put back into Fathom, getting tensorboard hooked up so I can see why my tuning is inconsistent.
* Met:
  * Gonna do Fathom PoC for lockbox. Vlad is collecting samples.
  * Cindy Hsiang, with Global Consent Manager and Super Reader Mode.
  * Jamie Teh, H2

## Highlights through 2019-02-14
* Release FathomFox 2.3.1, fixing Corpus Collector spewing extra bullet points, closing the wrong tabs, downloading duplicates, and generally misbehaving in recent Firefox versions
* LB
* Google deep learning tutorial
* UToronto 30%/95%

## Highlights through 2019-02-07

## Highlights through 2019-01-31
* Discovered, fixed bugs in "smooth" scoring function. Additive-optimization accuracy up to 77.3%.
* Got UToronto popUp subgroup unstuck.
* Got Q1/Q2 Fathom goals together.
* Pitched in on mhoye's Synchronous Messaging shopping doc.

## Highlights through 2019-01-24
* Get random seeding working in JS for deterministic comparison of success functions.
* Made Graphs of annealer progress
* Get UToronto project on dated milestones. closeButton ruleset at 20% accuracy. popUp at 5%. 60-some more samples labeled.
* Vlad on whole-page categorization

## Highlights through 2019-01-17
* Implement a softer-edged success function. Next, we see if it helped.
* Agree on milestones and dates for UToronto students.
* Talked with Englehardt about his spider. Passed it on to Osmose.

## Highlights through 2018-12-17
* Made training for single-layer rulesets 300x faster.
* Ran optimization for pricewise price ruleset to completion. Additive math still doesn't do as well!
* Trying a softer success function now.

## Highlights through 2018-12-10
* Profiled a Fathom ruleset at last. 40% in DOM, 36% in "Gecko". 19% idle.
* Wrote signal-extraction caching to speed optimization. Still a bit buggy.
* Looked into perceptron learning algo. Might be able to adapt it to single-type Fathom rulesets (which are akin to single-layer neural nets).
* Fathom/FathomFox Demo at Mozlando. Lots of contacts.
* UToronto getting going
* Wrote distanceable page-characterization algo for Martin, for noticing when blocking wrecks a page.

## Highlights through 2018-11-26
* Respond to Jofish about research proposals.
* Get 100%/100%/92%-accuracy PR merged into Pricewise.
* Start designing the move of coeffs into Fathom itself, for ease and optimization speed. Confirmed this does cover all the uses of coeffs in Pricewise.
* Hack up addition-based Fathom. 100%/100%/72% so far on Pricewise rulesets.

## Highlights through 2018-11-19
### Fathom
* Boost Pricewise accuracy by 8 percentage points. Title 96→100%; price 88→92%. Price 95% CI is now 84.5-99.5%.
  * Cast a wider net for images
  * Add a few new image penalties
  * Re-express all rules as fuzzy confidences 0..1, to help us better decide when to activate the menu. More trapezoid functions.
* Sign up for Fathom lightning talk and demo at Mozlando.
* Add a Pause button to FathomFox, which makes use of the dev tools during training practical.
* Release FathomFox and Fathom supporting clickable good/bad cells and visibility into wrong guesses.
* Start developing some new potential Fathom math.
  * Move more math into framework so ruleset authors don't have to think about it.
  * Make final confidences intuitively scaled. Exponentiated fuzzy confidences can go out of 0..1 range and blow stuff up.
  * Possibly speed up optimization by an order of magnitude and remove RAM constraints.

### Other
* Release sphinx-js 2.7.1, with Windows UTF-8 and jsdoc cwd fixes
* Review certbot-auto downgrade protection.

## Highlights through 2018-11-12
* Release FathomFox 2.2
  * customizable viewport size during capture
  * a workaround for many dead-object errors during capture
  * small improvements in dev-panel UI
* Spin up Vlad
* Show UToronto students how to write their own ruleset. Add practical overview to Fathom docs.

## Highlights through 2018-11-05
### Shopping
* Collected 25 testing samples from Big 5 sites. Measured testing CIs for the first time.
* Rewrote shopping ruleset to be fuzzy-logic-based, mostly so thresholds would mean something, so we can decide when to offer the BuyerFox menu. Also helps feature dev, of course.
* Made several other improvements: trapezoid functions, guessing less and trusting the trainer more, widening the regex net for price.
* Got shopping ruleset (esp. prices) to 100% on training set. Hurt it on testing, though. Need to turn up difficulty of training corpus: need more and more-diverse samples.
### FathomFox
* Reduce capture failures in FathomFox by bumping up default freeze delay.
* Make viewport size customizable during capture.
* Work on visibility into training failures for faster feature-work iteration.
### Other
* Give Capstone students repo access, and got them running the Trainer on the example ruleset.

## Highlights through 2018-10-15
### Fathom
* Get Commerce ruleset running in trainer. Paving paths as I go.
* Make viewport size configurable so we don't need to do a reaction-time dance to capture at a larger size.
* Factor more out of Fathom Trainees. Almost all boilerplate is now in Fathom itself.
* Merge support for pluggable success functions (and thereby non-kludgy support for multi-out rulesets). Now we can have labelers type in prices rather than label DOM elements.
* Figure out confidence interval computation for Fathom. Add it to FathomFox.
* Capture >500 new samples for pop-ups corpus.
### Other
* Look into Telemetry Alerts address-bind exceptions. Fixed. Too many Java processes running, fighting for a socket.
* Help rhelmer get started on a sphinx plugin for WebIDL.
* See if UToronto students are ready to start.
* Review certbot packaging proposal. Just trying to make sure we don't abandon one set of risks for another equivalent set.

## Highlights through 2018-10-01
* Take apart miniProlog, and turn it from a CLI thing into a thing that takes hard-coded strings as programs. Pare it down to bare bones (removing REPL stuff and IO) so I can comprehend it.
* Got miniProlog compiled down to JS and spitting out answers in the console in the browser. Only 52K penalty for 2 additional languages!
* Review Capstone project proposal draft.
* Release new FathomFox with more reliable Corpus Collector and idempotent re-freezing.
* Write EngOps work week lightning talk.

## Highlights through 2018-09-17
* Corpus Collector freezes solved (glob). Also, FathomFox now has idempotent saving.
* Picked a statistical power test for Fathom accuracy: binomial proportion confidence interval.
* We'll have UT students do pop-up ruleset.
* Invited Gerben to Mozlando.
* Determined Minimum Viable Prolog for Fathom
  * Fathom does indeed need unification, not just multiple variable binding. That’s how Prolog’s implicit for loops (DFS) prune down the search space as they go (propagating vars).
  * We can indeed do max-finding in-framework rather than in-language. https://c-lambda.se/a-functional-findall-in-kanren.html
  * Coeffs will enter via the call to the OCaml function that runs the Prologgy ruleset.

## Highlights through 2018-09-10
* Relase Fathom 2.4, with ES6 branch landed. Now a dual-format package, supporting both ES5 and ES6 via transpilation.
* Release Fathom 2.5, with nearby() (our first, experimental primitive for joining the parts of a compound entity) and euclidean().
* Write up-to-date Fathom roadmap.
* Release FathomFox 1.2, with new dev panel UI. Now you can see end edit what you've labeled! Also, fewer button clicks.
* Proof of concept Inspector-sidebar labeling UI. Patch to Firefox is r+d.
* DXR PR (abbeyj): Improve menus on anonymous structs
* Write trapezoid() and PoC fuzzy-logic implementations in Prolog. Shorter than JS! Comprehensible!
* Make sure there's future room for URL-specific rules in a Prolog-ish language.

## Highlights through 2018-08-17
* Expedient Fathom additions for Commerce (element -> fnode mapping)
* nearby() design work
* glob wrote FathomFox Quick Start guide and is adding a UI to dev pane.
* ScrapingHub collab feeling-out
* Finished and merge Fathom ES6 branch so we can get everybody off submodules.
* Fathom 3 research: miniProlog (Prolog in OCaml), can write trivial but disjunctive programs in Kanren.

## Highlights through 2018-08-09
* Got DXR moz-central updating.
* Got ES6 Fathom branch passing tests. All is ready to ship except linting.
* Researched Prologs, Kanrens, fuzzy Kanrens. Started to sketch a ruleset in fuzzy Prolog. Understood unification. Could be the next big step, a powerful and simplfying generalization.
* Spun up glob.
  * He got another 10% out of Trainer speed as a "tour of the codebase". Reviewed that PR.
* Helped Bianca.
  * Better sources of signal for price
  * How to use trainer on her several out rules
  * When to use when() vs scores

## Highlights through 2018-08-02
* Release sphinx-js 2.6 (@deprecated, @see, and variadics) and 2.7 (TypeScript).
* Fathom meetings with everybody under the sun. jv, bi, os, az, gl. 12 ms.
* Release FathomFox 1.1.1, with bug fixes.

## Highlights through 2018-07-26
* Write up FZ project scope and vision.
* Try out freeze-dry 0.2.0. Not worth it yet. Filed a couple upstreams.
* Fix Save button intermittently not working in dev panel.
* Explore feature mining: chi^2, tuning "for free", weaponized ignorance for corpus reuse.

## Highlights through 2018-07-19
* Finished getting trainee rulesets broken out.
  * Added nice guidance when you don't install a trainer webext.
  * Polished action menu and Trainer UI.
  * Wrote Trainer docs.
  * Wrote fathom-trainees readme.
* Demo Trainer and Labeler for Sherwood Data group.
* Release [FathomFox 1.1](https://addons.mozilla.org/en-US/firefox/addon/fathomfox/).
* Release [fathom-trainees](https://github.com/mozilla/fathom-trainees).

## Highlights through 2018-07-13
* Got trainee data sets moved to their own webext so I can release a fresh FathomFox that people can train their own stuff with.
* Wrote a draft of a technical phone screen for bulk hiring.

## Highlights through 2018-07-05
* Release new Blessings. It's now in moz-central, making Python 3 use easier in the build process.
* Write questions and interview guide for bulk interview committee
* Collect and tag dozens of new corpus samples. Lots of work on the overlay recognizer: visibility, more robust opacity, ID and class sniffing. 92.9% on training corpus, 84.6% on testing corpus of 26!

## Highlights through 2018-06-21
### Fathom
* Lightning talks and presentations at All Hands. Shopping on board. ET interested.
* Talked APIs & design of freeze-dry with Gerben. Got him in contact with the right people to replace the Save command.
* Got JS toolchain issues sorted: rollup compiles it now!
* Got Fathom optimizer running against tabs in FF! UI works and even looks decent. Outputs both optimal coefficients and percent accuracy, online.

### moz-central
* Blessings 1.7 with `six` instead of compilation step. Lets us test against Python 3 in moz-central.

## Highlights through 2018-06-07
### Fathom
* Rewrote annealer to be async-savvy.
* Parallelized training across all samples.
* Reviewed Shopping Test Pilot PRD.

### sphinx-js
* Landed [support for variadic params, @see, and @deprecated](https://github.com/erikrose/sphinx-js/pull/64).
* Chased down root of [misparse issue on gridset](https://github.com/erikrose/sphinx-js/issues/66). Put it on hold as it's low ROI.

Also sekrits.

## Highlights through 2018-05-31
### sphinx-js
* Reviewed [sphinx-js typescript support](https://github.com/erikrose/sphinx-js/pull/62).
* Added light linting to speed PR reviews.
* Reviewed [support for variadics, @see, and @deprecated](https://github.com/erikrose/sphinx-js/pull/64).

### Fathom
* Got async tuning half done.

## Highlights through 2018-05-24
### Fathom
* Got rollup working on Fathom and FathomFox, including the dead-code elimination and the general tolerance that allows us to reference Fathom despite its dependence on node.js stdlibs.
* Make skeleton of framework for training over a window of tabs.
* Get PoC bidirectional comms working between training page and tabs in the same window.

### sphinx-js
* File [JSDoc bug about default values that are ""](https://github.com/jsdoc3/jsdoc/issues/1529). A sphinx-js user [was running into that](https://github.com/erikrose/sphinx-js/issues/63).

### Other
* Review [`mach vendor`](https://bugzilla.mozilla.org/show_bug.cgi?id=1346026) a bunch of times.

## Highlights through 2018-05-17
### Fathom
* Largely just fought with tooling.
* Figured out through trial and error in what cases rollup will do dead-code elimination.
  * DCE doesn't work when module.exports is how the dead things are exported from their module. It needs the export statement. It doesn't matter how things are imported into that module.
  * require()-style imports within an imported module are bundled in verbatim, at least when exporting CJS format. Import-style ones are DCE'd if nothing from them is used. And only needed things are bundled in from such modules.
  * It's probably also important to export any symbols you want to keep lying aorund in your top-level module, or they'll get DCE'd.

### Other
* [Got to the bottom of](https://bugzilla.mozilla.org/show_bug.cgi?id=1456144) missing Telemetry Alert mails.
* Reviewed [`mach vendor`](https://bugzilla.mozilla.org/show_bug.cgi?id=1346026).
* Reviewed [TypeScript support PR](https://github.com/erikrose/sphinx-js/pull/62) for sphinx-js.

## Highlights through 2018-05-10
### Fathom
* Got an example trainable ruleset laid in (for FathomFox trainer). We should just be able to replace the Corpus and Sample classes with in-browser versions, and away we go.
* Got trainer looping through tabs.
* Got rollup subbed in for webpack. So much nicer. Bonus: an option to use BuckleScript one of these days. Real motivation: dead-code elimination that should make it possible to bundle Fathom. Webpack was tripping over uses of the node stdlib.
* Fix script-execution-in-tab race. Posted [a general solution](https://bugzilla.mozilla.org/show_bug.cgi?id=1397667#c5).
* Turn browser action into a menu so we can kick off the tuner.
* Met UToronto students and gave them a project overview.

## Highlights through 2018-05-03
### Telemetry
* [Got to the bottom of](https://bugzilla.mozilla.org/show_bug.cgi?id=1456144) missing Telemetry Alert mails, I think.

### Fathom
* Dodge full-0 and full-1 values in experimental confidence-based scoring so they don't stymie the optimizer.
* Write more rules.
* Start writing in-FathomFox tuner.
* Introduced UToronto Capstone group to Fathom, pop-up detection, and our way of working.
* Got introduced to ProPublica guy doing similar FB-grokking work.

## Highlights through 2018-04-26
### Fathom
* Design how to model rule outputs as (bounded) confidences for composability.
* Write half the rules and scoring callbacks for overlays.
* Work out how geometric means interface with Fathom's executor.
* Figure out how I'm going to get tuning working in FF.

### sphinx-js
* Finish [patch about extracted default args](https://github.com/erikrose/sphinx-js/pull/57#issuecomment-379076758).
* Release 2.5.

### DXR
* Re-review PR to enable searching of external references (merged) and parallel tests (merged).

### medusa
* Chase down missing alert mails. They're [getting lost somewhere between lists.m.o and Google](https://bugzilla.mozilla.org/show_bug.cgi?id=1456144).

### Certbot
* Review Packaging Improvement Plan.

## Highlights through 2018-04-12
### Fathom
* Get 30 samples labeled according to new rubric.
* Collect features for initial training run on overlays.
* Pitch FathomFox to CG leads.
* Start sketching the shape of Fathom 3.

### sphinx-js
* Review and merge fix for ReST injection.

### CertBot
* [Make certbot Python 3.6-compatible](https://github.com/certbot/certbot/issues/5456#issuecomment-359838162)

### Medusa
* Review [evolution-view-link PR](https://github.com/mozilla/medusa/pull/29#event-1561545117).

### Other
* Sign up for UToronto Capstone project.

## Highlights through 2018-04-05
### Fathom
* Met Ehsan: fuzzy logic, explained Fathom
* Comparison Shopping design sprint
* Gave high-level Fathom preso to comparison shoppings team.
* 1400 screenshots of popups
* Up to 3000 solicited popups

### sphinx-js
* Review [destructuring formal param fix](https://github.com/erikrose/sphinx-js/pull/51) again and merge it
* Review and merge default-value PR after some tweaks
* [Get types right on extracted default args](https://github.com/erikrose/sphinx-js/pull/57)
* Wrote up [all the icky corner cases of param default documentation in jsdoc and the tradeoffs among them and what we can do about it](https://github.com/erikrose/sphinx-js/pull/57#issuecomment-378989097)

## Highlights through 2018-03-22
### sphinx-js
* Review [destructuring formal param fix](https://github.com/erikrose/sphinx-js/pull/51)  and merge it
* Release [sphinx-js 2.4](https://pypi.python.org/pypi/sphinx-js/)
* Review [Markdown compat PR](https://github.com/erikrose/sphinx-js/pull/52)
* Make tests pass with Sphinx 1.7.1
* Merge [fix for line-wrapping in sphinx-js on Windows](https://github.com/erikrose/sphinx-js/pull/45#discussion_r174897291).
* Review a patch about sphinx-js working on Windows.
* Review @example support

### Certbot
* Render [thoughts on 3rd-party plugin installation](https://github.com/certbot/certbot/issues/5731#issuecomment-375072775)
* Respond to [an idea about how to install third-party certbot plugins](https://github.com/certbot/certbot/issues/4767#issuecomment-373545981).

### moz-central
* Review [moz-central Python vendoring policy](https://bugzilla.mozilla.org/show_bug.cgi?id=1346026)
* Suggest a path to get blessings coloring working on Windows >=10. Thanks Joan!

### pyelasticsearch
* Merge fixes to CI, Python 3.6 support, and droppage of nose in pyelasticsearch

### Fathom
* Weigh in on CBS PR doc
* Present FathomFox to CG:ET:TP meeting.
* Got plenty of pop-up samples in the form
* Add rubrics and instructions to wiki
* Push samples into repo
* Tag some of corpus

## Highlights through 2018-03-08
### Fathom-fox
* Made code organization not suck:
  * Introduced utils module.
  * Kept GUI code together in one place.
* You can now freeze and download a labelled corpus at the press of a button.

### Let's Encrypt
* Help LE break package lockstep (reviews, advice, pipstrap 1.5.1 update).
* Make sure LE isn't using release-channel aggregates (so we can remove public access to them).

## Highlights through 2018-03-01
### Fathom-fox
* Route page mutation through message ports. This secures us from adversarial method replacement and lets us do nontrivial things on the page without trying to all our code into template literals.
* Maintain (really re-do) inspected-item highlight when switching to Fathom devpanel.
* Can now label inspected element at a button press.

### Certbot
* Review dropping 2.6 and 3.3 support.

## Highlights through 2018-02-22
### Fathom
* Got FathomFox labeling the inspected element at the push of a button.
* Got FathomFox reading the page and updating the devtools UI to reference the first Fathom-labeled element.
* Release Fathom 2.3 to make Jason's webpack experience good. Also ships Corpus Framework and the 4x-faster annealer.

### Metrics
* Get Medusa relaying bounces to us so we can see why we're missing regression alerts.

### Certbot
* Review pipstrap setuptools upgrade, and release pipstrap 1.5. Now supports python_requires, which lets us drop old Python support in certbot without users getting failures.

### DXR
* Review third-party-ref searchability
* Review CRLF line-ending fix

### Other
* Register for Triangle Machine Learning Day

## Highlights through 2018-02-16
* Review various DXR patches:
  * Don't crash when an include file does not exist. (#661)
  * Fix user-defined literals. (#660)
  * Add support for references to overloaded operators. (#659)
* Make an email alias for telemetry alert bounces
* [Reply to Brad's test-decoupling questions](https://github.com/certbot/certbot/issues/5490#issuecomment-365688070)

### Fathom
* Freeze dry ≈400 comics training pages
* Get element highlight code going
* Add proof-of-concept bidirectional communication chain between dev panel and a content script running on the inspected tab.
* Helped a guy from Endless OS with Fathom. He's using it to strip down pages for their offline distro.
## Highlights through 2018-02-01
### Fathom
* Add a UI to FathomFox. This also makes event flow much simpler than the ping-ponging I had to do before.
* Optionally wait a few seconds before saving a page. This helps asynchronous resources load and annoying popups pop up.
* Add the option to scroll to the bottom of the page, which also provokes async resource loading.
* Make a UI for error reporting.
* Give Fathom & corpus collection talk for context graph PMs and data scientists
* Found the code that highlights DOM elements for the devtools inspector.

### DXR
* Review and merge [context menu fix for operator()](https://github.com/mozilla/dxr/pull/657).

### Certbot
* Sat down with Erica and sketched out [a testing strategy for the newly decoupled certbot packages](https://github.com/certbot/certbot/issues/5490#issuecomment-362069764)

## Highlights 2018-01-11 through 2018-01-25
* Released sphinx-js 2.3.1, with Windows support
* Making Fathom webextension. Already loops over a hard-coded array of pages, visits them in a known-size window, serializes them, and downloads them to disk. This is useful for corpus collection (for training and testing against) and general archiving. Next, some UI. Then, picking target elements, adding pages to corpus, running tuner inside browser, etc. https://github.com/erikrose/fathom-webextension. Turns out our Machine Learning group needs it too.

## Highlights 2017-12-14 through 2018-01-11
### Metrics
* [Document medusa deployment and how cron jobs and such work on the box (Q4 goal)](https://wiki.mozilla.org/Telemetry/Alerts#Server_Anatomy)
### moz-central
* Review and merge [blessings patch for mach](https://bugzilla.mozilla.org/show_bug.cgi?id=1300577#c10) that fixes a crash in certain terminal environments. Release new blessings. It's landed in moz-central.
* Help get `mach doc` working on Windows. Release a new sphinx-js (2.3.1) with better Windows support.
### Certbot
* [Chase certbot-auto idna encoding LookupError.](https://github.com/certbot/certbot/issues/5358#issuecomment-355362833) Needs a new pip release.
* [Review dropping of Python 2.6 support in certbot-auto.](https://github.com/certbot/certbot/pull/5329#pullrequestreview-87629860)
* [Review bootstrap improvement in certbot-auto.](https://github.com/certbot/certbot/pull/5392#issuecomment-356479874)
### Fathom
* Work on automating Fathom corpus freeze-drying with a webext.

## Highlights through 2017-11-02
* Review mkelly's rollup PR for fathom. Will merge.
* Sketch Fathom 3.0 syntax and semantics. Rethink whether we need a division between LHS and RHS. Make syntax much more concise. Add arbitrarily expressive tree-matching. Add ability to reference and use >1 node from the LHS. Add the ability to transparently call host-language functions from anywhere. In general, back off on optimization, and throttle forward on power.
* Loot neural nets for ideas: don't want to miss anything while I have my mind open for Fathom 3, and perhaps I can improve the optimizer in 2.x. Understand...
    * Where the nonlinearity comes from
    * How the quadratic error function could smooth out our staircases, improve our training speed, and rocket us into Phase 3, where we machine-generate features
    * Where feature plug in
    * Regularization (broadly), cost functions vs. accuracy %s, choosing hyperparams, and learning rates
* Model a comprehensive diagram of feed-forward in neural nets. (Couldn't find a comprehensive one out there.)
* Get rect-fetching and general tuning harness going. Factor out general bits to Fathom proper.
* Label training corpus.
* Get simple ruleset and tuning harness running. Gets 81% right on first try on 30-page training corpus, with just the "bigger is better" rule and omitting banners.
* Categorize the 4 errors. Headers, hiddenness, and "comic" classes should fix them and generalize well.
    Maybe add general CSS property assertions to Fathom.
    Add CSS class smells, which should get stronger the more they occur across the ancestry.

## Highlights through 2017-10-19
### Fathom
* Get generalized tuning loop running on a null ruleset.
* Figure out a dead-easy way of marking the correct element. (Just add data elements.)
* Read up on [simple hidden-layer neural networks](http://iamtrask.github.io/2015/07/12/basic-python-network/). Encouraged to see sigmoids pop up, as I've been planning to use those to cap scores. An interesting twist was using the derivative of the sigmoid to scale the assertiveness with which weights are updated.

### sphinx-js
* Release sphinx-js 2.2, which adds support for @callback and @typedef tags, more helpful error messages when no JS source is found, and corrections to `six` version pinning.
* Pioneer Studies Add-on Utils is now using sphinx-js. Made a few suggestions to them. Took a few, also. Merged [mythmon's patch](https://github.com/erikrose/sphinx-js/pull/33#pullrequestreview-70057159) to let you manually order only part of a class's contents.
* Chase down what's keeping constructor params from showing up in classes that use the export keyword.

### Other
* Tweeted BuckleScript prod pipeline demo. Got [a fair bit of attention](https://twitter.com/erikrose/status/918135715350896640). Maybe I should publish it properly.
* Merged [up-front pip upgrade in pipstrap](https://github.com/erikrose/pipstrap/pull/13), dodging a bug in old setuptools.
* Read "Trends and Lessons from Three Years Fighting Malicious Extensions".

## Highlights through 2017-10-10
* Add a nice error message for when jsdoc can't find any JS files.
* Figure out why certbot-auto is crashing on Raspbian
* Get certbot-auto working in China
* Talk to Chuck Harmston about comparison-shopping Test Pilot experiment
* Imagine up some rules and scrape out element dimensions for Comics experiment

## Highlights from Q3

### Support intern's creation of product-extracting Fathom rulesets

* Add additionalCost to distance() so we can do visual distances.
* Find way to collect a durable corpus which includes geometry and assets.
* Lots of teaching and reviews

### Improve the state of the JS ecosystem

#### Documentation Tools
sphinx-js bridges jsdoc to sphinx, providing JS a better alternative than jsdoc's simple alphabetical list of routines.

* [Write Hacks article about sphinx-js.](https://hacks.mozilla.org/2017/07/introducing-sphinx-js-a-better-way-to-document-large-javascript-projects/) Got picked up in [a somewhat scrambled article by InfoWorld](http://www.infoworld.com/article/3208754/application-development/mozilla-brings-python-style-project-documentation-to-javascript.html). Let's see if we can turn this giant, awful ship.
* Campaign for and [get jsdoc onto](https://github.com/rtfd/readthedocs-docker-images/pull/39) readthedocs' build boxes so we can use sphinx-js there.
* rhelmer and I are integrating it into mozilla-central so we can have a single, in-tree docs source that won't go out of date like the former MDN docs: https://bugzilla.mozilla.org/show_bug.cgi?id=1389341

#### Other
* Compare various JS-targeting languages, and write up a [full production pipeline example](https://github.com/erikrose/bucklescript-fizzbuzz/) in the winner.

### Make certbot-auto work in China and across changing Linux versions
* [Make certbot-auto work behind the Great Firewall](https://github.com/erikrose/pipstrap/pull/10).
* Release new pipstrap which [brings pip to 9.0.1](https://github.com/erikrose/pipstrap/pull/14), allowing certbot to use wheels on Linux.
* Review [big certbot bootstrap-versioning patch](https://github.com/certbot/certbot/pull/4971), which lets us update the OS packages we need over time.
* Review [certbot-auto's move to /opt](https://github.com/certbot/certbot/pull/4970).

## Highlights through 2017-09-28
### Fathom
* Review attributesMatch() PR. Merge it.
* Release Fathom 2.2.
* Divide corpus.
* Make up some features.

### sphinx-js
* Add Travis support to sphinx-js.

### Medusa
* Spin up on Medusa/Clojure.
* Review Medusa patch.
* [Teach Medusa to handle multiple nightlies per day.](https://github.com/mozilla/medusa/pull/24)
* Start a Medusa test suite.
* Figure out how Medusa is deployed.

### Read
* Text summarization state-of-the-art summary
* Cross-validation: methods, goals, and applicability
* Statistical bootstrapping

## Highlights through 2017-09-14
### Fathom
* Merge when()
* [Help a user make jsdom API version 10 and up play nicely with Fathom](https://github.com/mozilla/fathom/issues/73#issuecomment-328570442)
* Collect fathom-comics corpus.

### Other
* Give Joe Walker feedback on Architecture Review Process.
* [Merge modernization of bleach version and introduction of Travis on py-wikimarkup](https://github.com/pcraciunoiu/py-wikimarkup/pull/10)

## Highlights through 2017-08-31
### Fathom
* Ask Jofish about Fathom as a paper
* Review [when()](https://github.com/mozilla/fathom/pull/71/files/f9cc73dd91f980e59470d053720676c2f84fad7d..c5431ec33e816378d823cff6e5ebdd8dc2c11efa) several times
* Give notes on Swathi's talk

### DXR
* Answer Michael's ES bug comment about "exists" filters
* Re-review [ES 2.4.1 port](https://github.com/mozilla/dxr/pull/652)

### moz-central
* Release sphinx-js 2.1. We should be [all set for a moz-central landing](https://bugzilla.mozilla.org/show_bug.cgi?id=1389341#c25) now.
* Come up with [a way to support @lends without ambiguity errors](https://github.com/erikrose/sphinx-js/pull/15#issuecomment-325449963)
* Merge sphinx-js fix for byte/string mismatch in Python 3 < 3.6.
* [Make sphinx-js build paths right on .jsm files.](https://github.com/erikrose/sphinx-js/issues/25)
* Pontificate on [how to vendor Python packages in moz-central](https://bugzilla.mozilla.org/show_bug.cgi?id=1346026#c10)
* Filed [a bug about search terms with periods getting misinterpreted as addresses](https://bugzilla.mozilla.org/show_bug.cgi?id=1393798)
* Review [sphinx-js integration into moz-central](https://bugzilla.mozilla.org/show_bug.cgi?id=1389341)
* Make sphinx-js [support multiple js_source_paths](https://github.com/erikrose/sphinx-js/pull/26/)

### Let's Encrypt
* Review [Python 3 port of certbot-auto's fetching](https://github.com/certbot/certbot/pull/5060#pullrequestreview-59581845)

## Highlights through 2017-08-24
* Approved Swathi's fathom-products PR. This is probably now as complete as the product recognizer is going to get during her tenure.
* Reviewed Swathi's [shopping webext](https://github.com/swathiiyer2/fathom-webextension/pull/1)
* [Reviewed PR for when()](https://github.com/mozilla/fathom/pull/71), which should greatly improve the brevity of Swathi-style rulesets.
* Planned first Fathom 2.x shaping spike. Going to start with comics, which will be easy to collect a corpus of, pretty easy to do, and will likely reveal the absence of some CSS features.
* [Approved bootstrap versioning certbot PR.](https://github.com/certbot/certbot/pull/4971)
* Reviewed [first phase of ES modernization](https://github.com/mozilla/dxr/pull/652) (to 2.x).

## Highlights through 2017-08-17
* Come up with some concrete Fathom-powered FF features.
* Review Swathi's draft persentation outline.
* Review [Swathi's product-ruleset megachangeset](https://github.com/swathiiyer2/fathom-products/pull/3).
* Shepherd a contrib through [porting DXR to a more modern ES](https://bugzilla.mozilla.org/show_bug.cgi?id=1383248). Suggest why it becomes 3-5x slower.
* Get fizzbuzz in OCaml running in a browser.
* Experiment with dead-code elimination alternatives. Got Fizzbuzz down to 713 bytes.
* Published [production BuckleScript pipeline example](https://github.com/erikrose/bucklescript-fizzbuzz/), as I couldn't find one.

## Highlights through 2017-08-10
### Fathom
* Explore alternative JS-targeting languages: PureScript, TypeScript, Racket, Elm, Dart, Haskell via GHCJS, CLojure, OCaml.
* Write a simple routine in OCaml and Clojure.
* Rad the 0install OCaml porting retrospective.
* Figure out [how best to capture and keep web pages](https://github.com/mozilla/fathom/issues/69), with their assets and geometry intact.
* Look into Gold Standard product corpus Rebecca surfaced. (Mostly not applicable for now, except for titles.)
* Review [massive](https://github.com/swathiiyer2/fathom-products/pull/2) [changesets](https://github.com/swathiiyer2/fathom-products/pull/3) about product rulesets.
* Teach Swathi about profiling. Go through a node profile with her.
* Taught Swathi the "lots of simple rules" heuristic.
* She divided her 50 corpus members in half, then collected 25 more for additional testing members. So she has 25 training, 50 testing. On that corpus of 50 testing, she's scoring 100% on titles, 90% on images, 90-something% on prices.

### General Community
* [Write Hacks article about sphinx-js.](https://hacks.mozilla.org/2017/07/introducing-sphinx-js-a-better-way-to-document-large-javascript-projects/) Got picked up in [a somewhat scrambled article by InfoWorld](http://www.infoworld.com/article/3208754/application-development/mozilla-brings-python-style-project-documentation-to-javascript.html). Let's see if we can turn this giant, awful ship.
* Campaign for and [get jsdoc onto](https://github.com/rtfd/readthedocs-docker-images/pull/39) readthedocs' build boxes so we can use sphinx-js there.
* Review willkg's [Soloist Code Review article](http://bluesock.org/~willkg/blog/mozilla/soloists_code_review.html) a couple times.
* Review rhelmer's secret project.

### Certbot
* Work on [making certbot work in China](https://github.com/erikrose/pipstrap/pull/10).
* Consult on a security vuln in certbot.
* [Patch urllib3](https://github.com/shazow/urllib3/pull/1231) to avoid a crash on import.
* Review [pipstrap patch](https://github.com/erikrose/pipstrap/pull/11) to avoid ownership warnings on the pip cache.
* Review pipstrap patch to [bring pip to 9.0.1](https://github.com/erikrose/pipstrap/pull/14), allowing certbot to use wheels on Linux.
* Release pipstrap 1.2 and 1.3.
* Review [big certbot bootstrap-versioning patch](https://github.com/certbot/certbot/pull/4971).
* Review [certbot-auto's move to /opt](https://github.com/certbot/certbot/pull/4970).
* Review cryptography and ConfigArgParse package update.

## Highlights through 2017-07-06
* Outlined first draft of sphinx-js blog article.
* Added additionalCost to distance() so we can do visual distances.
* Got Lars going with Fathom in FF in a webext.
* Chrome headless tests running except for readability (with Swathi)
* Began in-browser training plugin.

## Highlights through 2017-06-22
### Follow-up to Fathom dependency refactor
* Add a test to confirm the order of aggregate rules can't matter.
* Restore error messages when we require an input type that doesn't exist. And add tests which should have been there.
* Split rules into their own module, separate from rulesets.
* Try writing thresholds and realize how much we need a compilation pass.

### Other
* Spin up intern: tour of Fathom, tour of optimization harness, tour of Readability ruleset.
* Arrange evangelism and helping-hand meetings for Fathom at SF.
* Upgrade DXR to hg 4.x so we can index comm-esr42.

## Highlights through 2017-06-14
* Fathom has a [new dependency resolution algo](https://github.com/mozilla/fathom/commit/a6886737aa2e19696f9dcfe98d06bbf2e70a6251): more general, simpler, more understandable, more optimal query plans.
* [Review design](https://github.com/certbot/certbot/issues/2208#issuecomment-308217841) for upgradable bootstrapping in certbot-auto.
* [Resolve setuptools version conflict.](https://github.com/certbot/certbot/pull/4815)
* Tweak [PyCon Constructive Code Review](https://www.youtube.com/watch?v=iNG1a--SIlk) talk for Mozilla internal use.
* Take [one whack at making pipstrap (and thus certbot-auto) work behind the Great Firewall of China](https://github.com/erikrose/pipstrap/pull/9).
* Put [Fathom roadmap](https://github.com/mozilla/fathom/wiki/Roadmap/) together.

## Highlights 2017-05-11 through 2017-05-24
* Gussy up Constructive Code Review talk for PyCon.
* [Give Constructive Code Review at PyCon.](https://www.youtube.com/watch?v=iNG1a--SIlk) Many people told me it was their favorite talk.
* Sketch some ideas for finer-grained certbot-auto bootstrapping (of OS packages).
* Spin up Conda people on certbot-auto. We might be able to replace a few hundred lines of code—and the need to support multiple versions of Python in certbot-auto—with Conda.
* Review [static function disammiguation](https://github.com/mozilla/dxr/pull/648) in DXR.

## 2017-05-10
* Make ffmetadata webext use Fathom 2.0, run an Activity Stream ruleset, and benchmark it. It takes 3-5ms most of the time.

## 2017-05-08
* Get Hello World dev pane webext working.
* Learn how to write webextensions: possibilities, scope, a little webpack for node libs.
* Get webext port of Fathom metadata viewer running.
* Start polishing PyCon talk.

## Highlights up to 2016-05-04
* [Fathom InfoWorld article](http://www.infoworld.com/article/3193330/javascript/javascript-framework-smartens-up-firefox.html)
* sphinx-js 2.0 released. Now it can support projects of arbitrary size and complexity, because it has a way to disambiguate same-named symbols (one of which would arbitrarily win before). Also has a real parser, so many icky corner-case failures go away.
* Plotting and scheming about Solace/Clarity
* Fathom lightning talk (targeting PMs) at Monday Meeting

## 2017-05-04
* Make sure Python 3 tests pass and release [sphinx-js](https://pypi.python.org/pypi/sphinx-js/) 2.0.

## 2017-05-03
* Video convo with Bram, choosing experiments to validate Clarity
* Debug and write tests for sphinx-js 2.0. Bring readme up to date.

## 2017-05-02
* Long IRC convo with Bram about Solace/Clarity
* Wired suffix tree and parser into sphinx-js renderers. "Should work."

## 2017-04-28
* Do some press for Fathom.
* Review dynamic install_requires rollback and Python 3 official support for certbot.
* Respond to comments on Fathom Hacks article and Hacker News post.

## 2017-04-27
* Get suffix tree running for sphinx-js. Get parser/visitor running end to end.

## Highlights up to 2017-04-27
* Fathom article up on Hack.m.o
* Invited Bram to collaborate on Clarity.
### sphinx-js
* Design namepath alternative
* Design suffix tree disambiguation. Advantages:
  * efficient lookup
  * say what ambiguous alternatives are

## 2017-04-26
* Get sphinx-js disambiguation visitor working.
* Try to recruit Bram into Clarity.

## 2017-04-25
* Get sphinx-js disambiguation grammar working.
* Design suffix tree.
* Submit draft of Fathom article for copy editing.

## 2017-04-24
* Work on grammar design for sphinx-js symbol disambiguation.

## 2017-04-21
* Address comments on Hacks article.
* Reply to Brad about how to represent certbot's argparse dependency. Maybe we'll give env markers a try.
* Request Fathom mailing list.
* Review Voyager docs.
* Start designing unambiguous entity representation (namepath-ish) for sphinx-js.

## 2017-04-20
* Draft Fathom Hacks article.

## 2017-04-19
* Document Fathom's automatic optimization.
* Cut download size by not shipping tests or examples.
* Release Fathom 2.1.

## 2017-04-18
* Document half of annealer.
* Bring clustering docs up to snuff with Fathom 2.1.
* Arrange for Fathom blog post on Hacks.
* Start outlining Hacks post.

## 2017-04-17
* Start documenting annealing-as-coefficient-optimization.
* Start documenting the rest of the stuff in Fathom 2.1, like clustering within rulesets.
* Land clustering-within-rulesets.
* Rethinking cluster routine naming.
* Update version history for 2.1. It's long; a lot has happened.

## Highlights up to 2017-04-07
- Solve RAM leak in Fathom Readability tuning loop. It was jsdom, which just seems to leak in general, no matter what you do. Facebook is having trouble with it under their Jest test framework as well, for large test suites. To work around it, we just reused the docs rather than reconstructing them each time. Chrome's heap dump comparator is pretty decent.
- Add more of Readability corpus: we're up to 10 cases. Score started at 8.2%, and then we improved our scorer (collapsing runs of newlines), bringing it down to 7.5%.
- Started considering header elements as content candidates, bringing our score down to 7.0%.
- Optimize clustersAndDistances into a plain function rather than a generator. This makes running `node readability.js` (which is largely clustering) 26% faster. Converting *all* the generators doesn't get us consistently better.
- Note that Levenshteining the final results is fully 30% of the wall clock time of the tests, so that's some additional slowness we don't have to worry about.
- Found out how to hook Fathom into Firefox web extensions: content scripts. We could also expose Fathom as a library for webexts by providing our own webext hook point, which we can test via a "webext experiment".

## Highlights up to 2017-03-23
- Released sphinx-js 1.5-1.5.2, mostly with auto-member stuff, which tersened Fathom docs and made FF docs more feasible.
- Fathom now uses simulated annealing for rule-weight optimization. Improved score over continuous methods: 30% down to 7%!
- Talked design for DXR markdown support. Worked on ES ops handoff and troubleshooting.
- more-itertools 2.6 released

## Highlights up till 3/15/2017
### Fathom
- Discover sigmoid curves, JS obj destructuring in args with defaults, BFGS optimization algo, Powell's method, gradient functions.
- Take a JS multivariate optimizer for a spin. (That eliminates the need for a .weight() or an .andScore() language element.
- Get a simple content extraction ruleset+function running end to end.
- Get whitespace-indifferent text-difference-measurement working.
- Got rhelmer going on moz-central docs with sphinx-js.
- Cast a True North vision for Clarity browser, true user-agency.
- Load in some more simple tests, and get the solver to tune coefficients. See if that's sufficient or if we need to add more rules. (We need to add more rules.)

### sphinx-js
- Is now the best way to document a JS project if you need more than a single MD file. It's pretty much autodoc for JS.
- Release sphinx-js 1.3 with autoattribute support, and document Fnode class.
- Release sphinx-js 1.4. Here's a sample of the Firefox internal docs rendered with sphinx-js:    http://foxdocs.org/toolkit/mozapps/extensions/addon-manager/AddonManager.html
- Wrote Travis deploy script to put rendered docs up on GH Pages
    - Can't run jsdoc on RTD
    - Can't upload statics
    - But you can massage a JS Travis container to run Python and build Sphinx docs.

### Certbot
- Resolve unconditional argparse dependency PR conflicts (https://github.com/certbot/certbot/pull/2249/)
- Review no-more-conditional-dependencies patch (https://github.com/certbot/certbot/pull/4313#pullrequestreview-26264764)

### On Podcast.init with Dave Beazley
- Basic level intro to parsing
- Bounce around from Windows Scripting Host to Fathom to Probabilistic Parsing to Hy the Python-based Lisp.

### Other
- Chase m-c JS IndexError (1339802)
- Review django-tidings Python 3 compat patch (https://github.com/mozilla/django-tidings/pull/27)
- Read BLENDER paper on differential privacy.

## Highlights up to 2017-02-14
* Made plans with Activity Stream to land Fathom in mozilla-central.
* Release Fathom 2.0.
* Write really nice docs for 2.0. Get them auto-deploying at https://mozilla.github.io/fathom/.
* Try 3 Sphinx/JS solutions. None are very good: two are broken, and one is good only for reference docs. Write sphinx-js, which provides a JS autodoc equivalent.
* Constructive Code Review accepted to PyCon 2017.
* Merge fix for DXR on clang 3.9 and several other small fixes.

## Highlights up to 2017-01-19
* Wrote Readme for Fathom 2.0, with routine reference and conceptual stuff
* Made fnodes lazy (which made ruleset.get(DOM node) inexpensive and killed the type-enumeration-on-fnodes todo)
* Suggested how to keep certbot-auto from blowing away installed third-party plugins reviewed a patch that does it

## Highlights 2017-01-05 to 2017-01-12
### Fathom
* Try jsdoc-sphinx. Meh. It overwrites my changes to index.rst when I re-run it.
* Try sphinx-jsapidoc. Buggy. Fixed an apparent intolerance of .DS_Stores, but still can't get it to work. Says "No documentation found."
* Get sphinx-autoapi working by fixing some bugs in it (but it makes only reference docs, it turns out).
* Decide on max/top/maxScore/score/getScore spelling. Going with atMost() on RHS, atLeast() on LHS as the threshold operator, and keeping max() as both "the top 1" and, in future "the top n". Other contenders for "atMost" were most() (whose inverse, least(), on the LHS would falsely suggest "the lowest ones") and under() (which is technically incorrect and so leads to having to read it and then readjust your thought each time). The LHS threshold operator will thus be atLeast().
* Add a quick practical way of extending rulesets by extracting the rules and re-constructing.
* Started looking into how to apply SVMs to tune score coefficients (rather than classifying entire pages, which seems to be their obvious application).

### DXR
* When pulling a file out of a VCS revision, don't assume its containing folder still exists. Fixes bug 1324026.
* Refactor to create GenerativeTestCase, which should let us write these VCS test cases without tarring up an .hg or .git dir, which is hard to modify or examine and tempts us to couple too many tests together.
* Add more of an inversion-of-control framework to the base TestCase. Make test_unicode work on Mac (HFS+) hosts.

## Highlights up to 2016-12-01
* Make sure all RHSs require a declared or deduced type.
* typeIn() is checked too early, before we've taken into account the possibility of the type being inferred from a LHS in the case that func() does not emit a type. Fix that.
* Get all tests passing.
* Get to near-100% test coverage.
* Throw all the things I need to cover into readme.
* Gather relevant login markup from some representative sites.
* Start writing Fathom Hawaii session
* Fix broken DXR deploys.

## Highlights up to 2016-11-17
* Implement toposort of Fathom rules (and the rest of the theorems that need to be applied in order to ready them for sorting).
* Write toposort-based executor.

## Highlights up to 2016-11-10
* Recruit new maintainer for more-itertools. [Release 2.3](https://pypi.python.org/pypi/more-itertools/), with lots of new routines and a single codebase for Pythons 2 and 3.
* Implement Fathom prerequisite-finding.
* Implement Fathom type reasoning on RHSs.
* Shut down Hello stats.

## Highlights up to 2016-11-03
* Show that toposort on subset of rule tree will work.
* Straighten out PyConAr keynote money.
* Hawaii Fathom session is on.
* Submit Fathom lightning talk for Hawaii.
* Interview on Talk Python To Me.
* Advise Let's Encrypt on conditional dependencies.
* Review Switch-Tree-pinning PR.

## Highlights up to 2016-10-20
### Fathom
* Decent Fathom test coverage (88% and rising)
* Get the first few simple rulesets running, along with all 3 variants of get() (type, node, arbitrary LHS constraint).
* Get per-type scores and score conservation (basic and corner cases) both working
* Some of laziness.
* A few laziness corner cases to do with rule ordering need to be rethought. Recursion doesn't work with unknown indeterminate output types.
* .scoreUpTo() constraint
* .type() constraint on LHS
* out().through() callbacks
* Don't call func() or note() callbacks more than necessary.
* Lots of linter and general cleanliness improvements
* Submit Fathom elective for Hawaii.

### Other
* Review Datomish blog post.
* Help secure our internal mailings in a vague, unspecified way.
* Will be interviews on the Talk Python podcast

## Highlights up till 10/6/2016
### Fathom
* Write top-level RHS functions (type() etc.).
* Move clustering to its own module.
* Squirrel rules away in Ruleset.
* Make Side immutable so it can be used for DRY.
* Some interesting tests are now passing.

### DXR
* Merge proper analysis of chained and nested Python calls.
* Addons is now indexed!
* Merge shift-click highlighting fix.
* Review Switch Tree pinning.

### Other
* Advised Prox on general ML approaches

## Highlights up till 9/29/2016
### Fathom
* Finish the bits of the optimizer that TypeLhs needs: mostly rulesWhichMightAdd() and its dependencies.
* Implement per-type scoring. Design optional score conservation and implement that as well.
* Make room in the syntax for future composition features. I expect this will be the modal way to build fancier abstractions (types) out of simpler ones, expressing relationships such as in, containing, near, before, and after.
* Reply about Prox

### Other
* Review and merge parsimonious fix for crash when comparing Nodes with instances of other classes

## Highlights up till 9/22/2016
* Designed per-type scoring, which allows optimization. This lets you deliver multiple independent scores per ruleset. It also lets Fathom optimize out downstream rules in many cases, since downstream rules' scores no longer back-propagate to upstream types. In the future, per-type scores will enable complex computations with types as composable units of abstraction, open the possibility of over-such-and-such-a-score yankers, and make non-multiplication-based score factors a possibility. The old behavior remains largely available through `.conserveScore()`.
* Jkerim saw a demo of Fathom running on iOS by one of our iOS devs.
* The Fathom-based page-metadata-service is about to roll out to prod Activity Stream.
* Wrote the last pieces of the type-based optimizer.

## Highlights up till 9/15/2016
### Fathom
* Finish RHS "should-work" implementation.
* Decide about many RHS tricky semantics:
 * `.type().type()` (and anything else of the same name) overrides rather than ANDing or interacting in other hard-to-remember, hard-to-explain ways, even for the multi-arg variant of `type()`
 * Multi-arg variant of `type()`, which acts as a runtime check and optimizer hint only, is now spelled `typeIn(...)`.
 * Decide to have `typeIn` and `max` apply until explicitly overridden. That way, if somebody did it as a safety thing way up the override chain that you aren't aware of, you won't stomp on it and break their invariants accidentally.
* Discover that our simple typeMax optimization doesn't work in the face of global scores. We'll disable it for now and do full-on graph traversal post-2.0 if it helps. We'll focus on making/proving the language useful first, and then we'll make it fast.
* Discover that we need to run downstream rules when you query by type, lest the correct final score not come out.
* Start designing interaction between type blackboxes so we can both search *in* a header for nav links and build up a Related Items box *from* nav links. An in() and a containing() seem likely.

### Other
* Parsimonious 0.7.0 is out, with experimental token-based parsing, unified Python 2/3 codebase, and bug fixes.
* DXR is moving to AWS (eventually).

## Highlights up till 9/8/2016
### Fathom
* Figured out caching delegation scheme
* Wrote optimizer for type().max()
* Wrote out() rules, with through() callbacks
* Decide the semantics of type(): advisory or imperative (both, depending on arg count)
* Solve "two senses of type()" problem with Side abstraction
* Implement RHS computation
* Decide against the abilty to specify additional output types on a constructed RHS, since the last func() overrides all previous ones.

### Other
* Plone conf sponsorship intro
* Updated DXR dev env to clang 3.8

## Highlights from the week of 8/22/2016
### Fathom 2
* bound rulesets w/caches
* separate caches to get around no way of building === compound objects in JS
* Is it a problem for multiple rules to take type A and emit the same type? No, it turns out.

### DXR
* comm-aurora building now thank to an upgrade to clang 3.8.
* Only addons remains red. Figuring out how to deal with 88MB-long lines without ES timing out.
* Lost another ES node. Doing DXR new-hardware (or AWS) planning.

### Certbot
* Solving conditional-packaging problems
* Wacthing the Certbot shop

## Highlights from the week of 8/1/2016
* moz-central is indexing again.
* Retooled DXR to [deal with non-Unicode-representable, bag-of-bytes paths](https://github.com/mozilla/dxr/commit/c8924053c7ced8118a2f29c3dcd970f69a9a5f9e) so add-ons tree will index.
* Gave [a talk about GTD](https://air.mozilla.org/webdev-extravaganza-august-2016/#@17m25s) at WebDev Extravaganza.
* Fathom 2.0 algo in progress. Language looks really concise, declarative, memorable, DRY.

## Highlights from the last little while
### DXR
* path promotion review
* XBL review
* language badging review
* blame-link line anchors review
* chasing m-c segfaults and hangs and link errors and in-tree dependency bugs
* make workers per-tree

### Other
* writing Constructive Code Reviews talk
* Oriented 2 new Fathom contribs

## 2016-07-19
* Get fubar on llvm upgrade for c-c.
* padenot is fixing mach Ubuntu deps installer to fix m-c.
* Review XBL plugin again.

## 2016-07-11
* Advise on Java DXR plugin and camel-case RFCs.
* Sort out MXR/DXR redirects.
* DXR update at weekly meeting

## 2016-07-08
* Interview.
* Review [descriptor plugin](https://github.com/mozilla/dxr/pull/561) again.
* Put together a GTD system for work.

## 2016-07-06
* Fix [additional Safari and IE compatibility bugs in DXR](https://github.com/mozilla/dxr/pull/590).
* Figure out most of Fathom 2.0 syntax.

## 2016-07-05
* Review patch to use context-menu cursor over folder links in search results.
* Review .gitignore /dxr/build patch.
* Respond to [RFC about incremental builds in DXR](https://github.com/mozilla/dxr/issues/586).
* Fix [ES6 incompatibilities in DXR JS](https://bugzilla.mozilla.org/show_bug.cgi?id=1283645).

## Weekly Highlights
* DXR PR
* 2-year horizon
* DXR patches like mad. MXR features.
 * XBL
 * linter
 * SELinux for dev
* Fathom 1.1, now FF native-happy
* Linter on DXR
* Hello failure analysis

## 2016-06-29
* Review a million DXR patches.
* Make DXR 2-year roadmap and resourcing estimate.

## 2016-06-28
* Hello analysis future plans & polish
* Review [XBL language plugin for DXR](https://github.com/mozilla/dxr/pull/569/files).

## 2016-06-27
* Talk about DXR's updates in weekly project meeting.
* Review [splitlines factor-up](https://github.com/mozilla/dxr/pull/578/files).
* File London expenses.
* Increase text contrast on DXR.
* Review SELinux docker fix.
* Revert path search anchoring patch, which was throwing people off.
* Release Fathom 1.1.
* Write up Hello funnel analysis.

## 2016-06-24
* Review [DXR linting patch](https://github.com/mozilla/dxr/pull/573).
* Review [path anchoring](https://github.com/mozilla/dxr/pull/574).
* Review for…const fix for Fathom, so it runs in Firefox's idea of ES6 now.
* Review [description-column](https://github.com/mozilla/dxr/pull/561) patch for DXR (MXR parity).
* Review [`make lint` fix](https://github.com/mozilla/dxr/pull/575).

## 2016-06-23
* Various DXR firefighting in response to MXR shutdown

## 2016-06-21
* Design most of Fathom 2.0 dialect.

## 2016-06-20
* Clean up and land clustering on Fathom master.
* [Release Fathom 1.0](https://www.npmjs.com/package/fathom-web).

## 2016-06-10
* Merge fix for overrides/overriddens across translation units.

## 2016-06-09
* Get Peter's official goals filed.

## 2016-06-08
* Worked on clustering.
* Merged [fix to make highlighting a zillion times faster on DXR](https://github.com/mozilla/dxr/pull/560).

## 2016-06-07
* Ship no-globbing patch that makes DXR 100 minutes faster on moz-central.
* Implement more of Fathom clustering.

## 2016-06-06
* Review [fixes for new binary-file handling](https://github.com/mozilla/dxr/pull/557).
* Work on Fathom clustering. Read up on hierarchal clustering techniques. Settle on single-linkage agglomerative.

## 2016-06-03
* Review [DXR memory cutting](https://github.com/mozilla/dxr/pull/554).

### Fathom
* Organize into submodules.
* Test DOM distance algo further: show that similar structures (i.e. by tagName at the moment) rate as closer.
* Teach distance algo to punish the existence of interposed ("stride") nodes at various levels.

## 2016-06-02
* Help Mark Banner understand the Lua behind the Heka-based Hello graphs.
* Review https://github.com/mozilla/dxr/pull/554 and chase DXR mem crashes with Peter.
* Implement basic DOM distance algo.

## 2016-06-01
* Come up with a distance metric for DOM nodes. Nokia had some interesting work on that for segmenting pages for mobile devices. It wasn't directly applicable, but it's nice to see some treatment in the literature. Still needs to take interposed siblings into account.

## 2016-05-31
* Chase broken DXR jobs, likely due to OOM killer. Guide Peter in chasing RAM use.

## 2016-05-27
* Merge the XPIDL activation into prod.
* Re-review and merge [macro-definition-tooltip patch](https://github.com/mozilla/dxr/pull/518).

## 2016-05-26
* Invite Peter to do a DXR: What's New thing at London.

## 2016-05-25
* Rule out Euclidean plane-based (and, more generally, any vector-based) clustering for DOM elements.
* Review [DXR JS support](https://github.com/mozilla/dxr/pull/546/files).

## Weekly Highlights
### Fathom
* First yanker: `max(flavor)`
* Readability demo knows how to score paragraphs based on length of "own text".
* Link-density scaling is implemented.
* Started digging into deep learning. Andrew Ng. Tensorflow. OpenCrawl. Wrappers, wrapper learning, WL^2, and other corners of the literature.

### DXR
* It's about to get JS support. Peter ripped off the stuff from billm's fork.
* It's about to be able to show context in search results.
* Tom and Peter are reviewing each other's PRs and it's glorious.

## 2016-05-24
* Get isBlock() and initial Readability scoring demo going.
* Implement link-density scaling.

## 2016-05-23
* Learn about Deep Learning from Andrew Ng.
* Research prior art in ML-based entity extraction from the web.
* Get inlineTexts() feature going.
* Debiasing Hiring workshop

## 2016-05-20
* Begin turning the sketch of a readability implementation into a running demo.

## 2016-05-19
* Meetingsmeetingsmeetings.
* Talk to billm about merging searchfox into DXR. Roadblocks are DXR's slow indexing, which gives him a bad dev experience and searchfox's non-generality, which would hurt DXR's usefulness on other things than moz-central.

## 2016-05-18
* Wrap up tklein's contract, and chat about JS test harnesses.
* Review [automatic case sensitivity](https://github.com/mozilla/dxr/pull/539) again. r+!
* Make plans to make plans to merge searchfox into DXR.
* Implement a simple max() yanker for Fathom.

## 2016-05-17
* Port the first of jkerim's simple rulesets to Fathom.

## 2016-05-16
* Review [case-sensitivity-inference DXR patch](https://github.com/mozilla/dxr/pull/539).
* Review [path promotion DXR patch](https://github.com/mozilla/dxr/pull/541).
* Review [big templated-function search fix](https://github.com/mozilla/dxr/pull/540).
* Polish Fathom infra:
 * fill out package.json
 * move away from `var`, and update lint settings to enforce it
 * enable Travis

## 2016-05-11
* Release peep 3.1.2, a compat fix for pip 8.1.2.
* Switch Fathom to eslint, which catches more errors and is more extensible.

## 2016-05-10
* License Fathom under the MPL.
* Fix various Fathom bugs, and get type-driven rule dispatch test passing.
* Expand Fathom readme with a decent example.

## 2016-05-09

* Spin up pelmers.
* File bug on [Hello head-in-new-window dropping the call](https://bugzilla.mozilla.org/show_bug.cgi?id=1271444).
* Write Fathom readme.

## 2016-05-06
* Add a test harness, and turn the simple example into a test.
* Make Fathom a proper ES6 module.

## 2016-05-05
* Get node-inspector-based debugging set up.
* Remove Babel in favor of node's new built-in ES6 support.
* Make linting useful: able to find accidental globals and tolerate of node's.
* Get rank phase running!

## 2016-05-04
* Review [extmatch](https://github.com/mozilla/dxr/pull/533/files) DXR plugin.

## 2016-04-15
* Review [fix for Python recursion crash](https://github.com/mozilla/dxr/pull/524).

## 2016-04-14
* Reimplement score(), taking into account the new return shape of the rankers.
* Add initial DOM fact, and implement resultsOf() and its children.

## 2016-04-13
* Track dirty rules. Despecialize DOM nodes. Hone data types.
* Start sketching out design 3 for the rule engine, which takes into account the new return shape of rankers.

## 2016-04-12
* Work on implementation of 2nd design of rule engine.
* Add ruleset, knowledgebase.
* Add lots of notes on future possibilities in case I have to bug out in a hurry.

## 2016-04-11
* Come up with "rank and yank" division.
* Come up with "inline texts" idea which eliminates the "parents are always greater" problem and removes a bunch of special-casing.
* Write should-work inline texts extractor.
* Simplify to only multiplicative scores. It's not yet clear we'll need more.

## 2016-04-07
* MEETINGS!
* Work on rule executor design. Decide to move to our own data structure instead of trying to shoehorn all search and annotation into the DOM. You can't change tagnames in the DOM (without replacing the element), and tagname is about the only non-unique thing you can search for efficiently, so we might as well have a data structure that is better suited to our multiple scores on multiple axes. Invent cousins() scorer. Come up with a set of rules that could plausibly extract the main text of a page. They're shorter, maybe faster, and maybe harder to defeat than Readability's. We shall see.

## 2016-04-06
* Get skeletal matching engine going.
* Outfit project with jshint.
* Choose jsdom to code against for exploratory purposes. It uses nwmatcher as its querySelector impl, which at least tries to be fast, falling through to a native querySelector if available. Headless Firefox is a pain, as is PhantomJS. This lets us get something working; later we can bench it in Firefox.

## 2016-04-05
* Interview
* Advise LE on gotchas when pip-installing into systemwide env.

## 2016-04-04
* Decide CSS selectors (and thus querySelectorAll) won't suffice for rule engine, as we need to do things like case-insensitive comparison of IDs. querySelector and friends aren't designed to be applied to documents not designed to work with the provided selectors.
* Merge Python 2.6 error-reporting bugfix in pipstrap. Release 1.1.1.
* Drill into Firefox querySelector performance. It at least [walks the tree and compares each node to the selector](https://dxr.mozilla.org/mozilla-central/source/dom/base/nsINode.cpp#2660-2673). Single ID selectors [fast-path to a hash](https://dxr.mozilla.org/mozilla-central/source/dom/base/nsDocument.cpp#4993). Class names may too. I don't see any fanciness hidden in the comparison. It looks like an O(>=n) test of each node, following pointers where the selector cares about position in the tree: https://dxr.mozilla.org/mozilla-central/source/layout/style/nsCSSRuleProcessor.cpp#1691. Long, naive, and well-documented. The upshot is, if you want a lookup to be O(1), go with a single ID selector. I actually don't see a fast path for classes or tags, if they're in there. It may be that CSS uses a different code path than querySelector.
* Read PSU capstone paper. Not much there of use except a little more depth on Chrome's distiller algorithm and their own high-level breakdown of the Readability algo.

## 2016-04-01
* Try to get my work todo act together. Try OmniFocus. It looks like the best bet. You can drag tasks in the Forecast perspective, though it's not shaped like a week, and it's not clear how to target brand new tasks in one step, though you can drag them to the Forecast icon to make them due today and then drag to reschedule. Fantastical is a nice try but looks buggy. GCal on Android might do it but needs a newer version of Android than I have in order to create tasks. BusyCal tries but has a lot of deficiencies. You can only scroll the week view a week at a time, and it doesn't scroll as you drag, which means you can't easily move a task from one week to the next. Same for months. And, of course, when you have to drill in and type a date, you have to guess blindly: you can't see what else is going on on the target date. DayLite had potential but wants $30 a month or $300 to run your own server.
* [Reply](https://bugzilla.mozilla.org/show_bug.cgi?id=1222572#c4) to tomklein's analysis of DXR /rev/ crasher.

## 2016-03-31
* Interview debrief
* LE meeting. [Advise LE](https://github.com/letsencrypt/letsencrypt/issues/2647#issuecomment-204100916) how to migrate to a new package name.
* Fix [500s on newly indexed DXR trees](https://bugzilla.mozilla.org/show_bug.cgi?id=1261182).

## 2016-03-30
* Explore various rule-based engines (Rete, etc.) and formulations of rules, Prolog-style.
* Dig into querySelector[All] impl in FF to see what's efficient. "Not much" is the answer. Go with a single ID selector (or maybe a class one?) for [O(1) lookup](https://dxr.mozilla.org/mozilla-central/source/dom/base/nsDocument.cpp#4993). Everything else is a DOM tree walk, comparing each node to the selector as we go. I don't see any other fancy indexing.

## 2016-03-29
* Got basic text extraction of readability-able content working. Next is fallback text for non-readability-able pages.
* Research Rete algo and cogitate on fuzzy rule-based classifiers so we can make this mess more maintainable and extensible (i18n, 3rd party contribs, different extraction facets).

## 2016-03-28
* Peter is hacking away on snuffy. Took it public.
* Work on text extraction based on Readability code.

## 2016-03-25
* Book Mozlondo travel.

## 2016-03-24
* Review DXR PRs.
* Meetingsmeetsingmeetings

## 2016-03-23
* Review [clang macro ref tooltip fix](https://github.com/mozilla/dxr/pull/518).
* Review [more accurate Jump To Definition for function refs](https://github.com/mozilla/dxr/pull/522)

## Weekly Highlights
### Snuffy
* Figure out how to make JS tolerable. Get an ES6-to-ES5 compilation pipeline with Babel and node going.
* Collection of more prior art, indicators, and extraction facets
* Figure out how to build WebExtensions.

### Hello
* Help people understand Hello metrics.
* Find the pattern in the Hello drops with 45. It's 2001s, disproportionately from built-ins, so it looks like a regression in 45.

### Let's Encrypt
* Work around an overzealous wheel cache for `cryptography` in le-auto: the Drown openssl fix was breaking cached wheels.

## 2016-03-22
* Get an ES6-to-ES5 compilation pipeline with Babel and node going.

## 2016-03-21
* Fail to find OmniWeb's relevant source code. Looks like it's gone.
* Summarize Moz's changes to readability since the Arc90Labs work.
* Meet with Dietrich and Nick, and collect more prior art, indicators, and extraction facets.
* Here's a [good reference to the state of the front end](https://medium.com/javascript-and-opinions/state-of-the-art-javascript-in-2016-ab67fc68eb0b).

## 2016-03-18
* Interview
* Kick off Snuffy with a wiki and invitation.

## 2016-03-17
* Read up on making JS tolerable:
 * JS: The Good Parts
 * lodash/[ES6](https://www.reindex.io/blog/you-might-not-need-underscore/). lodash normalizes iteration between Arrays and DOMNodeLists.
* Put together Snuffy project infra.
* Interview

## 2016-03-16
* Work on indexing moz-{a,b,e,r} on DXR.
* Develop Snuffy project vision.

## 2016-03-15
* Help Standard8 understand Hello metrics.
* Report [Dev Edition profile selection not sticking](https://bugzilla.mozilla.org/show_bug.cgi?id=1256991).

## 2016-03-14
* Review and merge [peep testing against pip 8.0.2-8.1](https://github.com/erikrose/peep/pull/136).
* [Clarify Hello exception stats.](https://bugzilla.mozilla.org/show_bug.cgi?id=1256244#c4)
* Chase [DXR scrolling bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1256263).
* Innovation survey and feedback, talking with Bugzilla team, etc.

## 2016-03-11
* Find the pattern in the Hello drops with 45. It's 2001s, disproportionately from built-ins, so it looks like a regression in 45.
* Figure out how to build WebExtensions.

## 2016-03-10
* Chase Hello drops with the release of 45.

## 2016-03-08
* Work around an overzealous wheel cache for `cryptography` in le-auto: the Drown openssl fix was breaking cached wheels.

## Weekly Highlights
* Improving recruiting pipeline
* Proposal back-and-forth
* LE pip 8 migration, other packaging consulting, and reviews. 0.4.1 is out.

## 2016-03-07
* Chase Travis installation hang of MariaDB add-on on GCE infra.
* Finish [pip 8 patch](https://github.com/letsencrypt/letsencrypt/pull/2608) for LE.

## 2016-03-04
* [Respond](https://github.com/letsencrypt/letsencrypt/pull/2599#issuecomment-192351738) to RHEL 7 concerns about LE requiring setuptools>=1.0.
* [Get LE onto pip 8 instead of peep.](https://github.com/letsencrypt/letsencrypt/pull/2608)
* Update pipstrap to work on Python 2.6, like LE needs.

## 2016-03-03
* Chase an LE install issue, resulting in pinning to setuptools>=1.0. Pip's lack of proper dependency resolution was causing pip-install failures.
* Work on ditching peep in LE for pipstrap and pip8, so we can avoid crashing with unicode errors on ancient pip 1.5.x (or old setuptools or whatever's causing it).
* [Move some dependencies around](https://github.com/letsencrypt/letsencrypt/pull/2593) to dodge unpinned code installed by a setup_requires in LE's cryptography lib.
* Review several LE 0.4.2 PRs, like https://github.com/letsencrypt/letsencrypt/pull/2594.

## 2016-03-02
* Interview
* Offered to Recruiting to help improve screening process
* Chased [LE cryptography bug](https://github.com/letsencrypt/letsencrypt/issues/2588). Turns out there are 2 bugs: a cryptography one which we need to fix by upgrading to the latest, and what's likely a pip 1.5.4 bug about unicode. We'll switch from peep to pipstrap/pip8 to deal with that.
* Review [various](https://github.com/letsencrypt/letsencrypt/pull/2592) LE bug patches.

## 2016-03-01
* Various meetings
* Read & commented on v2 Proposal.
* Chased a few (likely false) LE buglets.

## 2016-02-29
* Nothing works. Filed bugs on…
 * [Qualtrics behavior in Firefox](https://github.com/webcompat/web-bugs/issues/2314)
 * webcompat.com itself not working (via IRC)
 * [CSS not loading on the intranet](https://bugzilla.mozilla.org/show_bug.cgi?id=1252202)
 * Then my airmo stream of the weekly meeting just evaporated, and I can't get it back.
* Assisted with LE 0.4.1 launch.

## 2016-02-26
* Merged the restoration of le-auto's ability to bootstrap on --no-self-upgrade.

## Weekly Highlights
* Blogged [an operational definition of privacy](http://grinchcentral.com/privacy-an-operational-definition).
* Proposal
* New peep with some bug fixes
* Various letsencrypt-auto patches
* Reviewed and refactored patch to speed DXR C++ indexing substantially. Blocked on a moz-central build bug atm.

## 2016-02-22
* Blogged [an operational definition of privacy](http://grinchcentral.com/privacy-an-operational-definition).
* Read and thought about Proposal.

## 2016-02-19
* Comment on various LE and peep tickets.
* [Fix](https://github.com/letsencrypt/letsencrypt/pull/2509) the experience of people using the old git-pull-based LE update process.
* Read and thought about Proposal.
* Figure out what privacy is.

## 2016-02-18
* Finished refactoring CSV map patch. Bench it against moz-central. Blocked on [getting m-c to build](https://bugzilla.mozilla.org/show_bug.cgi?id=1249405).
* Reviewed bootstrapper fixes: https://github.com/letsencrypt/letsencrypt/pull/2485.
* Suggested fixes for various LE bugs.

## 2016-02-17
* Chase various LE issues.
* Catch up on expenses.
* Review https://github.com/mozilla/dxr/pull/517. Start refactoring it.

## 2016-02-16
* Garden DXR community contribs: tklein & jmarr.
* Merge le-auto PRs.
 * Merge [venv deletion on le-auto failure](https://github.com/letsencrypt/letsencrypt/pull/2450)
 * Merge [the true public suitability of --no-self-upgrade](https://github.com/letsencrypt/letsencrypt/pull/2451)
* Peep
 * Gardened peep PRs. Closed a few as wontfix, favoring pip 8 instead.
 * Merged fix for URL-based dependencies in `peep port`.
 * Release new peep. Update version history.
 * Update peep in LE: https://github.com/letsencrypt/letsencrypt/pull/2486


## Highlights since 2016-01-26
### DXR
* Met with Ehsan, and planned future DXR C++ analysis at a high level. Got him set up with Docker. He's going to move some of the inheritance analysis into the compiler plugin for speed. It turns out we can, in cases, build moz-central under DXR on Windows, so we could index a Windows build.
* Help nrc troubleshoot DXR rust indexing hangs. The Rust DXR plugin needs to become more memory-efficient; that's what's causing its indexing to hang: the OOM killer. In the meantime, we'll add more RAM to that VM and perhaps reduce the number of workers (already at 2 via a hack).
* Review [DXR indexer plugin modernizations](https://github.com/mozilla/dxr/pull/507) in horrendous depth.
* Chase hanging (segfaulting in prod) DXR indexing jobs. Oddly, they're not segfaulting in the process that runs the C++ code; they're crashing during Python-based indexing. Huge yak-shaving adventure, with setting up gdb to grok Python frames, subtracting stack ptrs, and fun like that. Found and filed [a concurrent.futures bug](https://github.com/agronholm/pythonfutures/issues/52). Turned out to be a stack overflow born of deeply nested itertools calls, itself born of recursive inheritance patterns.
* Review [macro and macro-ref support](https://github.com/mozilla/dxr/pull/515) for DXR's rust plugin.
* Get all trees indexed at format version 17 and deploy the head of the webapp.

### Let's Encrypt
* Help shepherd LE 0.3.0 release, which ships the new le-auto.
* [Post invitation to try new le-auto.](https://community.letsencrypt.org/t/help-test-the-new-letsencrypt-auto-again/9794)
* [Get le-auto tests running on Travis.](https://github.com/letsencrypt/letsencrypt/pull/2318)
* Review [new nginx parser](https://github.com/letsencrypt/letsencrypt/pull/2285/files). Recommend against the approach.
* [Released](https://community.letsencrypt.org/t/announcement-transition-to-the-new-letsencrypt-auto-script/10532) [the new le-auto script](https://github.com/letsencrypt/letsencrypt/pull/2383)!
* Triaged about 17 le-auto PRs.


### Other
* Chased down Hello exception spike on 1/26 with Mark. Looks like a spike in 1554 and 1553 (ICE) and sdk.datachannel.sub: likely something wrong on Tokbox's side. They're looking into it.
* Try xhyve again; it looks like the 3GB RAM limit has been repealed.
 * Got an xhyve-hosted docker-machine up and the container up. Looks good.
 * The "highly experimental" NFS sharing works.
 * The only immediately obvious thing to solve is the wrong ownership on the shared dir, probably needing some NFS config.


### Python packaging ecosystem
* Reviewed hashin, peepin's successor. Recommended it make sure it's checking HTTPS certs, especially on Python <2.7.9.
* Release pipstrap 1.0.1, with flake8 compliance for easier embedding.
* pip 8 found 8 missing packages in Socorro's reqs.txt. :-)
* Reviewed [pip 8 port of Socorro](https://github.com/mozilla/socorro/pull/3179).
* Review [peterbe's pip hashing blog article](http://www.peterbe.com/plog/bestest-python-dependencies). Correct the purpose of pipstrap. (It doesn't free you of trust in a local pip.)
* Review [hashin cert warning](https://github.com/peterbe/hashin/pull/10).
* Review [an improvement to peep's URL-based requirement handling](https://github.com/erikrose/peep/pull/116).

## 2016-02-12
* Triaged le-auto PRs.
 * Close [OpenBSD](https://github.com/letsencrypt/letsencrypt/pull/2048) [stuff](https://github.com/letsencrypt/letsencrypt/pull/2211).
 * Port [ancient-python fix](https://github.com/letsencrypt/letsencrypt/pull/2039).
 * Port [brew warning quieting](https://github.com/letsencrypt/letsencrypt/pull/1988).
 * Review [SUDO switch](https://github.com/letsencrypt/letsencrypt/pull/1969).
 * Close [single-file installer bug](https://github.com/letsencrypt/letsencrypt/pull/1940).
 * Port [var-quoting PR](https://github.com/letsencrypt/letsencrypt/pull/1899).
 * Port [always-use-homebrew-python patch](https://github.com/letsencrypt/letsencrypt/pull/1895).
 * Close [le-auto symlink thing](https://github.com/letsencrypt/letsencrypt/pull/1768).
 * Say [MacPorts support](https://github.com/letsencrypt/letsencrypt/pull/1763) needs to be brought up to date.
 * Port [shell style fixes](https://github.com/letsencrypt/letsencrypt/pull/1751).
 * Close [disabling of pip warnings](https://github.com/letsencrypt/letsencrypt/pull/1623).


## 2016-02-11
* Triaged LE 0.4.0 [release](https://github.com/letsencrypt/letsencrypt/issues/2433) bugs.
* [Make le-auto recover from any bugs that would have been fixed by deleting the virtualenv.](https://github.com/letsencrypt/letsencrypt/pull/2450)
* The Rust DXR plugin needs to become more memory-efficient; that's what's causing its indexing to hang: the OOM killer. In the meantime, we'll add more RAM to that VM and perhaps reduce the number of workers (already at 2 via a hack).
* [Make le-auto --no-self-upgrade bootstrap the OS packages.](https://github.com/letsencrypt/letsencrypt/pull/2451)
* Triaged le-auto PRs.
 * Ported ["success" message after installation](https://github.com/letsencrypt/letsencrypt/pull/2214) to new le-auto.
 * Ported [Gentoo fixes](https://github.com/letsencrypt/letsencrypt/pull/2117) to new le-auto.

## 2016-02-10
* Merge clang compiler plugin cleanups.
* Chase [a missing-callers bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1247316) around a bit.
* Try to replicate hang on rust indexing.
* Give [a hint in the right direction](https://github.com/mozilla/dxr/pull/515) for rust macro indexing support.

## 2016-02-09
* Test [clang compiler plugin cleanups](https://github.com/mozilla/dxr/pull/507). This involved a lot of yak shaving so I could build moz-central, figuring out how to clear away unused docker images, and remaking my docker-machine VM with more HD.
* Help nrc chase rust build hangs.
* Get all trees indexed at format version 17 and deploy the head of the webapp.

## 2016-02-08
* Disabling concurrency turns the DXR hang into a segfault. Looks like there's a deep, deep recursion in itertools.chain: the C stack is 130768 frame deep. I bet we're overflowing the stack.
* Chase the segfault [all over creation](https://bugzilla.mozilla.org/show_bug.cgi?id=1246700), confirming a stack overflow, finding that deep nestings of itertools have the potential to overflow the C stack without warning, and devising a solution.
* Review [macro and macro-ref support](https://github.com/mozilla/dxr/pull/515) for DXR's rust plugin.
* [Released](https://community.letsencrypt.org/t/announcement-transition-to-the-new-letsencrypt-auto-script/10532) [the new le-auto script](https://github.com/letsencrypt/letsencrypt/pull/2383)!

## 2016-02-05
* Get gdb working. Attach to hanging DXR process. Looks like [a concurrent.futures bug](https://github.com/agronholm/pythonfutures/issues/52). Filed. I'm probably going to write my own concurrency stuff out of the multiprocessing primitives.
* [PR to make new letsencrypt-auto the main one](https://github.com/letsencrypt/letsencrypt/pull/2383)

## 2016-02-04
* Chase hanging (segfaulting in prod) DXR indexing jobs. Oddly, they're not segfaulting in the process that runs the C++ code; they're crashing during Python-based indexing.
* Scour the earth for the ancient lore that lets you attach to Python processes using gdb and get Python tracebacks out of them.

## 2016-02-03
* Review [DXR indexer plugin modernizations](https://github.com/mozilla/dxr/pull/507) in horrendous depth.

## 2016-02-02
* Fix [le-auto deps bug under 2.6](https://github.com/letsencrypt/letsencrypt/pull/2343).
* Move to [ship the new le-auto](https://github.com/letsencrypt/letsencrypt/issues/2332#issuecomment-178892353).
* Review [new nginx parser](https://github.com/letsencrypt/letsencrypt/pull/2285/files). Recommend against the approach.
* Review [non-experimental 2.6 support](https://github.com/letsencrypt/letsencrypt/pull/2344).

## 2016-02-01
* [Get le-auto tests running on Travis.](https://github.com/letsencrypt/letsencrypt/pull/2318)
* Review [peterbe's pip hashing blog article](http://www.peterbe.com/plog/bestest-python-dependencies). Correct the purpose of pipstrap. (It doesn't free you of trust in a local pip.)
* Reply to a bunch of LE tickets and comments.
* Review [hashin cert warning](https://github.com/peterbe/hashin/pull/10).
* Review [an improvement to peep's URL-based requirement handling](https://github.com/erikrose/peep/pull/116).
* Help nrc troubleshoot DXR rust indexing hangs.
* Chased [an le-auto regression about unittest2](https://github.com/letsencrypt/letsencrypt/issues/2334).

## 2016-01-29
* Pin rustc. It's broken on Travis. And on prod?
* Try xhyve again; it looks like the 3GB RAM limit has been repealed.
 * Got an xhyve-hosted docker-machine up and the container up. Looks good.
 * The "highly experimental" NFS sharing works.
 * The only immediately obvious thing to solve is the wrong ownership on the shared dir, probably needing some NFS config.
* [Post invitation to try new le-auto.](https://community.letsencrypt.org/t/help-test-the-new-letsencrypt-auto-again/9794)
* [Remove dopey error message from le-auto.](https://github.com/letsencrypt/letsencrypt/pull/2255)

## 2016-01-28
* Chased down Hello exception spike on 1/26 with Mark. Looks like a spike in 1554 and 1553 (ICE) and sdk.datachannel.sub: likely something wrong on Tokbox's side. They're looking into it.
* Release pipstrap 1.0.1, with flake8 compliance for easier embedding.
* pip 8 found 8 missing packages in Socorro's reqs.txt. :-)
* Reviewed [pip 8 port of Socorro](https://github.com/mozilla/socorro/pull/3179).
* LE meetings
* Met with Ehsan.
 * Ehsan's got clang-cl builds working on moz-central. He's going to get it into treeherder so they don't regress, perhaps as early as next week. He'll let me know once he has clang-cl loading plugins; he's not sure how to do that right now.
 * Got him set up with DXR docker. He wasn't sure where to put source code so it'd be durable.
 * Apparently, there's a "clang compilation DB", a JSON file full of mappings between source files and the clang commandlines to run over them. The idea is to have a build system generate that, then run a clang-provided tool over it. moz-central's build system does have some support for generating a compilation DB. If we can get that perfected, we can teach DXR how to take in a compilation DB and run each command, dodging the need to invoke an entire arbitrary build system that does unneeded things like generate code and link libs. We might also consider rewriting the clang compiler plugin atop clang's libtooling, which has facilities for reading the compilation DB itself: we wouldn't even need Python to drive it. I'm not sure which would be simpler.
* [Add a /code dir to DXR where code to be indexed can live durably.](https://github.com/mozilla/dxr/commit/f3c5db88e8d8d9a5f2394606871952d26a5dee36)

## 2016-01-27
* Help shepherd LE 0.3.0 release.
* Make sure le-auto has py2.6 deps.

## 2016-01-26
* [Dug into DXR support for Windows builds](https://bugzilla.mozilla.org/show_bug.cgi?id=1241182) in response to a mail.
* Reviewed hashin, peepin's successor. Recommended it make sure it's checking HTTPS certs, especially on Python <2.7.9.

## Weekly Highlights
### Let's Encrypt
* [Port a CentOS fix to the new le-auto so we can merge it in and get closer to 0.3.0.](https://github.com/letsencrypt/letsencrypt/pull/2266)
* [Try to make sure unconditional argparse dependency doesn't cause trouble on Arch.](https://github.com/letsencrypt/letsencrypt/pull/2249#issuecomment-173970320)
* [Explain the weirdness around ConfigArgParse versioning, toward working around a bug in the old le-auto for -v users.](https://github.com/kuba/ConfigArgParse/pull/1#issuecomment-173963940)
* My new letsencrypt-auto has landed!

### Packaging ecosystem
* Review [pip-8 compatibility patch for peep](https://github.com/erikrose/peep/pull/113) to ease migration.
* Release peep 3.0, and include race-free upgrade instructions to pip 8.
* Write up [an upgrade plan from peep to pip 8](https://github.com/erikrose/peep/wiki/UpgradeToPip8).
* Prodded by a lot of good questions on the webdev list, whipped up [pipstrap](https://github.com/erikrose/pipstrap).

### DXR
* Review Gijs' [solution to the DXR scroll blanking bug that only he could reproduce](https://github.com/mozilla/dxr/pull/510). Land it.
* With fubar, fix DXR indexing farm, which had fallen off the update wagon.

## 2016-01-25
* Release pipstrap.
* Release peep 3.1.
* Review Gijs' [solution to the DXR scroll blanking bug that only he could reproduce](https://github.com/mozilla/dxr/pull/510). Land it.
* Reply to Jack Marr about DXR server specs.
* Upgrade DXR to peep 3.1.
* Merged [downgrade of ConfigArgParse to 0.9.3 on LE to dodge old le-auto's misbehavior](https://github.com/letsencrypt/letsencrypt/pull/2248).
* Noticed that [the Jenkins farm is stuck at an old format version](https://bugzilla.mozilla.org/show_bug.cgi?id=1242790).

## 2016-01-22
* [Port a CentOS fix to the new le-auto so we can merge it in and get closer to 0.3.0.](https://github.com/letsencrypt/letsencrypt/pull/2266)
* [Try to make sure unconditional argparse dependency doesn't cause trouble on Arch.](https://github.com/letsencrypt/letsencrypt/pull/2249#issuecomment-173970320)
* [Explain the weirdness around ConfigArgParse versioning, toward working around a bug in the old le-auto for -v users.](https://github.com/kuba/ConfigArgParse/pull/1#issuecomment-173963940)
* Prodded by a lot of good questions on the webdev list, whipped up [pipstrap](https://github.com/erikrose/pipstrap).
* Review [Kuba's testing cleanup](https://github.com/letsencrypt/letsencrypt/pull/2141) (via IRC).

## 2016-01-21
* Review and merge [universal wheels for acme](https://github.com/letsencrypt/letsencrypt/pull/2177).
* Write up [an upgrade plan from peep to pip 8](https://github.com/erikrose/peep/wiki/UpgradeToPip8).
* Open [a PR to fix the old le-auto's ConfigArgParse version conflict](https://github.com/kuba/ConfigArgParse/pull/1).
* [Upgrade LE's peep to 3.0.](https://github.com/letsencrypt/letsencrypt/pull/2257)

## 2016-01-20
* Build and try Brave. It's noticeably faster than both Chrome and FF. But a big chunk of the page is taken up by ads, relative to just running an ad blocker. The UI is still under construction.
* Review [pip-8 compatibility patch for peep](https://github.com/erikrose/peep/pull/113) to ease migration.
* Help decide what to do about [the version conflict experienced by old le-auto users](https://github.com/letsencrypt/letsencrypt/issues/2243).
* [Make LE argparse dependency unconditional.](https://github.com/letsencrypt/letsencrypt/pull/2249)
* Release peep 3.0, and include race-free upgrade instructions to pip 8.

## 2016-01-19
* Review [pyelasticsearch encoding patch](https://github.com/pyelasticsearch/pyelasticsearch/pull/186).
* Polish [le-auto rewrite](https://github.com/letsencrypt/letsencrypt/issues/1665) yet some more, in an effort to politic it in.

## Weekly Highlights
*

## 2016-01-15
* LE: Unconditionalize dependencies, revert moving mock to test_requires, update installed known-good set, and politic toward getting the new le-auto merged.
* Research [what to do about conditional dependencies in LE](https://github.com/letsencrypt/letsencrypt/pull/2182#issuecomment-172099220).

## 2016-01-12
* Chase down and fix all test-farm regressions of le-auto:
 * Fedora 23 crasher due to missing openssl dependency
 * Ubuntu 14 crasher which I couldn't repro and disappeared on a subsequent run
* File a new [non-regression bug](https://github.com/letsencrypt/letsencrypt/issues/2158) we turned up.
* Got manual-testing branch's merge behavior cleaned up. It should be sane in the future.
* Run a new manual test of le-auto.
* [Get all tests, even le_auto, working on Travis.](https://github.com/letsencrypt/letsencrypt/commit/7ee23b723af6b7cb62f23f2bfdc2e472d80f89ec)

## 2016-01-11
* Go through results of public le-auto test.
* Remove mock from install requirements of LE packages.
* Remove le-auto tests from Travis until we can get all the other ones passing under sudo:required.
* Upgrade DXR to peep 2.5.
* Remove mock as an installation dependencies of LE. This solves the setuptools>=17.1 crasher on old Debian-based distros and simplifies the test setup. Taught all packages to `setup.py test` themselves.

## 2016-01-08
* Review cryptography package rollback for letsencrypt.
* Post [le-auto testing invitation](https://community.letsencrypt.org/t/help-test-the-new-letsencrypt-auto-script/8544).
* Teach le-auto [how to do conditional dependencies](https://github.com/erikrose/letsencrypt/commit/1d719bd89c54adb5f8a4f225bee870a1e1e886e9).
* Get le-auto tests running on Travis (and break the Boulder ones, apparently).

## 2016-01-07
* Finish le-auto's automated tests.

## 2016-01-06
* Get the human-test version of le-auto done.

## 2016-01-05
* Work toward 100-person human test of le-auto across real-world boxes. Come up with test scenarios, and set up mock infra (package servers, signatures, etc.).

## Highlights since 2015-12-01
### DXR
* Merged DXR docker branch. We're now on Docker, not Vagrant! And Travis, not Jenkins! And elsewhere, not PHX1! Babysat the deploy. Went pretty smoothly. Over 40 builds, no spurious failures. Jenkins used to fail a third of the time.
* [Make venv access in Docker on non-Linux platforms 10x faster.](https://github.com/mozilla/dxr/pull/499) This means we can interact during development at a reasonable rate while still not rebuilding our venv every time we tear down the container.
* Have Travis trigger Quay to build a new indexer image when tests pass. This brings us back to full continuous deployment on both the webapp and indexer sides, though Quay itself still fails a lot.
* With fubar, decided not to factor out package installation on indexers between prod and dev. It's about 5 package names, so the cross-repo glue isn't worth it.

### Letsencrypt
* Remake letsencrypt-auto, the beginners' letsencrypt installer. Gets rid of our dependency on git and teaching people to git clone. Collapses it to a single file. Uses hashes and signatures to authenticate what's being installed.
 * Build a build system to create the monolithic script out of manageable pieces.
 * Refactor bootstrap scripts and make them private. le-auto will now do bootstrapping itself, automatically dispatching by OS rather than making people read dev docs. Simplified dev docs.
 * Divide into elegant phases. Each phase checks the staleness only of what it owns the upgrade process for. (46779da3b5eea7b4a768820eab24bd417b746e50 and 5cc69d92e7fc67c52a967af9f9af65df1016d177)
 * Make le-auto testable. Make the hard-coded things replacement via env vars. Create a Python HTTPS server and test harness that uses a fake CA with a cert issued to localhost. Teach openssl to trust my fake CA.
 * Got tests for le-auto going to the point that we mock out network IO using a local CA and off-thread HTTPS server, keep the venv segmented off into an ephemeral temp dir, and generate and sign arbitrarily versioned le-auto scripts for testing version-comparison-driven branches.
 * Work on letsencrypt-auto test suite: add docker to get passwordless sudo (to make the tests noninteractive) and a globally installed fake CA (so we can hit both PyPI and our fake server in one process). First scenario now passes, demonstrating le-auto's ability to self-upgrade, invoke the new version, and use it to install letsencrypt.

### Other
* With kouk, make peep compatible with pip 7.x. Release peep 2.5.
* Led Sgt. Rose's Lonely Coders Club BOF. Talked about giving away and shutting down projects, care and feeding of contribs, and lots more.


## 2016-01-04
* Work on letsencrypt-auto test suite: add docker to get passwordless sudo (to make the tests noninteractive) and a globally installed fake CA (so we can hit both PyPI and our fake server in one process). First scenario now passes, demonstrating le-auto's ability to self-upgrade, invoke the new version, and use it to install letsencrypt.

## 2015-12-31
* Work on letsencrypt-auto test suite.

## 2015-12-30
* Sort through vacation emails.
* Make a design call on [symlink traversals of direct search results](https://bugzilla.mozilla.org/show_bug.cgi?id=1223862#c2).
* Commit [a non-makeshift fix for compiler plugin builds under clang 3.4](https://github.com/mozilla/dxr/commit/4cf94e6a3ee0ef47f0b060a00bb95da44743c307) to dodge [a transient incompatibility between moz-central and clang 3.5](https://bugzilla.mozilla.org/show_bug.cgi?id=1235053).
* Review ["Untracked file" bug fix](https://github.com/mozilla/dxr/pull/505#issuecomment-168094692). Let's make it work right, not just better.
* Review [patch to show subclass/superclass context menu items only when those exist](https://github.com/mozilla/dxr/pull/502). Merge it.

## 2015-12-21
* Try to get the le-auto tests to pass.
* Review [DXR patch to offer to search for sub/super-classes only when some exist](https://github.com/mozilla/dxr/pull/502).

## 2015-12-21
* Got tests for le-auto going to the point that we mock out network IO using a local CA and off-thread HTTPS server, keep the venv segmented off into an ephemeral temp dir, and generate and sign arbitrarily versioned le-auto scripts for testing version-comparison-driven branches.

## 2015-12-17
* Work on letsencrypt-auto test harness.
* Have Travis trigger Quay to build a new indexer image when tests pass. This brings us back to full continuous deployment on both the webapp and indexer sides, though Quay itself still fails a lot.
* Review [Rust-plugin support for Cargo packages](https://github.com/mozilla/dxr/pull/495) like Servo. Merge it into DXR.

## 2015-12-16
* Finish reviewing rust plugin updates.
* Review and merge [patch that lets us recognize overrides of pure virtual functions](https://github.com/mozilla/dxr/pull/497).
* Review [recognition of multiple directly overridden virtual methods](https://github.com/mozilla/dxr/pull/500).
* Work on letsencrypt-auto test harness.

## 2015-12-15
* Shared the venv-on-a-data-volume-container approach with jezdez and pmac, who run projects that use docker as a dev environment. It removes the only remaining reservation I had about my approach.
* Review [updates to DXR's rust plugin for cargo compatibility](https://github.com/mozilla/dxr/pull/495).

## 2015-12-14
* [Make venv access in Docker on non-Linux platforms 10x faster.](https://github.com/mozilla/dxr/pull/499) This means we can interact during development at a reasonable rate while still not rebuilding our venv every time we tear down the container.

## Mozlando
* Led Sgt. Rose's Lonely Coders Club BOF. Talked about giving away and shutting down projects, care and feeding of contribs, and lots more.
* With fubar, decided not to factor out package installation on indexers between prod and dev. It's about 5 package names, so the cross-repo glue isn't worth it.

## 2015-12-04
* Make le-auto testable. Make the hard-coded things replacement via env vars. Create a Python HTTPS server and test harness that uses a fake CA with a cert issued to localhost. Teach openssl to trust my fake CA.

## 2015-12-03
* Teach le-auto to upgrade (itself in Phase 1, LE in Phase 2) only when necessary. This makes everything wonderfully elegant: each phase checks the staleness only of what it owns the upgrade process for. (46779da3b5eea7b4a768820eab24bd417b746e50 and 5cc69d92e7fc67c52a967af9f9af65df1016d177)

## 2015-12-02
* Gather requirement hashes for LE.
* With kouk, make peep compatible with pip 7.x. Release peep 2.5.
* Work on le-auto some more. Make --no-self-upgrade public for paranoid users. rm temp dirs when done. Bootstrap only if needed. Move venv creation to Phase 2. (Besides the practical benefit of ensuring there's a venv if a user passes --no-self-upgrade, this has the philosophical advantage of making Phase 1 more minimal, giving us more latitude to change behavior in updates.) Fix bugs and test.

## 2015-12-01
* Merged DXR docker branch. We're now on Docker, not Vagrant! And Travis, not Jenkins! And elsewhere, not PHX1! Babysat the deploy. Went pretty smoothly.
* Worked on letsencrypt-auto. Build a build system to create the monolithic script out of manageable pieces. Refactored bootstrap scripts and made them private. le-auto will now do bootstrapping itself, automatically dispatching by OS rather than making people read dev docs. Simplified dev docs.

## Highlights since 2015-11-11
### DXR
* Port DXR to Docker and Travis (which supports nested Docker as of August). No more flakey tests. No more allocating RAM on Linux dev envs. No more dependency on boxes people don't love. Better factoring opportunities with prod.
* [Ported DXR deploy script to Travis.](https://github.com/mozilla/dxr/commit/060137c2e17ba5744ccc190f0e1c98f41a9879f1)
* Chase down [broken buglink on prod](https://bugzilla.mozilla.org/show_bug.cgi?id=1212597#c1), which turned out to be a [configobj bug](https://github.com/DiffSK/configobj/issues/97). Worked around it with [a config patch](https://github.com/klibby/dxr-docker/pull/6).
* Reviewed and merged [restoration of overridden/overrides context menus for C++](https://github.com/mozilla/dxr/pull/489).
* Merge a major doc update from a contrib.
* Fixed [bug where CI wouldn't necessarily test with the same dependencies we deployed with](https://bugzilla.mozilla.org/show_bug.cgi?id=1220965).

### Let's Encrypt
* [Plan letsencrypt non-dev release machinery](https://github.com/letsencrypt/letsencrypt/issues/1185#issuecomment-156309112). Currently implementing it.
* Reviewed [nginx directive deduplication patch](https://github.com/letsencrypt/letsencrypt/pull/1388) and okayed for mege.
* Reviewed [nginx HTTPS redirection](https://github.com/letsencrypt/letsencrypt/pull/1372).
* [Remove remaining mentions of DVSNI from letsencrypt.](https://github.com/letsencrypt/letsencrypt/pull/1568)
* Figured out [why letsencrypt-auto isn't working for people with modern pips](https://github.com/letsencrypt/letsencrypt/issues/1469#issuecomment-158991645).
* Got it to the point where it can look up the latest LE release on PyPI, hit the corresponding GH tag, pull down the le_auto script and signature from there, check the signature, upgrade itself, and run the upgraded version.

### Other
* [Advised Cliquet on use of peep](https://github.com/mozilla-services/cliquet/issues/273#issuecomment-156567214).


## 2015-12-01
* Figured out what was wrong with my heredocs (quoted terminators). Merge le-auto with old le-auto to make it make venvs and bootstrap OS packages.

## 2015-11-30
* More letsencrypt-auto. Now it can upgrade itself and run the upgraded version.

## 2015-11-29
* Got release-suitable letsencrypt-auto to the point where it can look up the latest LE release on PyPI, hit the corresponding GH tag, pull down the le_auto script and signature from there, and check the signature.

## 2015-11-25
* letsencrypt-auto. Looked at rustup as another example. It's terrifying, and I don't want to write or maintain one of those in shell. Came up with [a design that doesn't complicate things tooooo much](https://github.com/letsencrypt/letsencrypt/issues/1572#issuecomment-159827232).
* Revised [DVSNI renaming PR](https://github.com/letsencrypt/letsencrypt/pull/1568).
* [Ported DXR deploy script to Travis.](https://github.com/mozilla/dxr/commit/060137c2e17ba5744ccc190f0e1c98f41a9879f1)

## 2015-11-24
* Got DXR builds going on Travis. Fought and won against file ownership issues. The same issues on Linux dev hosts will have to wait until docker-compose supports a --build-arg option.
* Moved tooling cruft out of project root.
* Got images automatically updating before running.
* Reviewed and merged in [Tom Klein's doc patches](https://github.com/mozilla/dxr/pull/493).
* Revised docs for Vagrant → Docker.
* Fixed [bug where CI wouldn't necessarily test with the same dependencies we deployed with](https://bugzilla.mozilla.org/show_bug.cgi?id=1220965).
* Plan how deploys will work with Travis. Get Travis sliding a release tag along.

## 2015-11-23
* Figured out [why letsencrypt-auto isn't working for people with modern pips](https://github.com/letsencrypt/letsencrypt/issues/1469#issuecomment-158991645).
* Got docker-compose going, port forwarding figured out, and many other bits lost to the mists of git rebase.

## 2015-11-22
* Get Dockerization of CI and dev envs half figured out.
 * Move the venv inside the source dir so we don't need to reinstall deps every time the container restarts.
 * Write a `make docker_shell` to support interactive debugging.
 * Got volume sharing with the host figured out.
 * `make docker_test` from the host machine runs the DXR tests in Docker. All but a few pass, and those are due to the ES image being misconfigured.

## 2015-11-20
* Design letsencrypt-auto bootstrapping. Leaning toward peep-till-8.0,-then-just-pip strategy, along with probably one-file packing.
* Flee Jenkins. Figure out Docker migration path. docker-machine [makes it fairly easy to share your VCS checkout onto the nested container](https://docs.docker.com/v1.8/installation/mac/#mount-a-volume-on-the-container). Do that. Could even put the whole venv in there to save reinstalls, but mozilla-payments just has the practice of leaving the dev container up for long periods. They manually type `py.test` to test.

## 2015-11-19
* [Remove remaining mentions of DVSNI from letsencrypt.](https://github.com/letsencrypt/letsencrypt/pull/1568)
* Review [fix for Python unicode errors](https://github.com/mozilla/dxr/pull/492). Merge it.
* Design [specifics of an update process for letsencrypt](https://github.com/letsencrypt/letsencrypt/issues/1185#issuecomment-158210841).

## 2015-11-18
* Get independent Docker images building for DXR.
* With Jeff, decide to try chardet as a fallback for un-decodeable files in DXR and swallow-and-log UnicodeDecodeErrors during Python analysis as a second-level fallback.
* Start scrubbing remaining references to DVSNI out of the letsencrypt code. Decent tour of the codebase.

## 2015-11-17
* Approve [nginx HTTPS redirection](https://github.com/letsencrypt/letsencrypt/pull/1372) for merge.
* Write long response to a contrib who tested our [Indexing Firefox instructions](https://dxr.readthedocs.org/en/es/indexing-firefox.html) and will update them.
* Review [Python plugin fix](https://github.com/mozilla/dxr/pull/491) to unbreak indexing of everything.
* Learn ci.m.o is going away in 8 days. Feverishly potter around with Docker to get free.
* Start pulling together the best of https://github.com/mozilla/dxr/pull/488 and https://github.com/mozilla/dxr/pull/415 and https://github.com/klibby/dxr-docker/tree/master/docker to create a Docker setup for DXR.

## 2015-11-16
* Re-reviewed [nginx directive deduplication patch](https://github.com/letsencrypt/letsencrypt/pull/1388) and okayed for mege.
* Re-reviewed [nginx HTTPS redirection](https://github.com/letsencrypt/letsencrypt/pull/1372).
* Re-reviewed and merged [restoration of overridden/overrides context menus for C++](https://github.com/mozilla/dxr/pull/489).
* [Move my understanding of letsencrypt release process forward.](https://github.com/letsencrypt/letsencrypt/issues/1185#issuecomment-157182904)

## 2015-11-13
* Review [patch to restore overrides/overriddens in menus](https://github.com/mozilla/dxr/pull/489).
* Review [Python coding cookie patch](https://github.com/mozilla/dxr/pull/476) again. Merged.
* [Advised Cliquet on use of peep](https://github.com/mozilla-services/cliquet/issues/273#issuecomment-156567214).
* Chase down [Rust permalink 404ing](https://bugzilla.mozilla.org/show_bug.cgi?id=1216356).
* Chase down [broken buglink on prod](https://bugzilla.mozilla.org/show_bug.cgi?id=1212597#c1), which turned out to be a [configobj bug](https://github.com/DiffSK/configobj/issues/97). Worked around it with [a config patch](https://github.com/klibby/dxr-docker/pull/6).

## 2015-11-12
* Review letsencrypt [nginx](https://github.com/letsencrypt/letsencrypt/pull/1372) [PRs](https://github.com/letsencrypt/letsencrypt/pull/1388).
* [Plan letsencrypt non-dev release machinery.](https://github.com/letsencrypt/letsencrypt/issues/1185#issuecomment-156309112)

## 2015-11-11
* Fight with Docker.

## Weekly Highlights
### DXR
#### Shoring up before switching to letsencrypt
* Fixed a couple of [scroll-blanking](https://bugzilla.mozilla.org/show_bug.cgi?id=1212956) and [case-sensitivity](https://bugzilla.mozilla.org/show_bug.cgi?id=1072546) DXR bugs that were driving everyone crazy.
* [Add `dxr list` command](https://github.com/mozilla/dxr/commit/b1dfbfb4b67b0ef0822bbdb5d8a06fa8d7d03a58), both for fubar but more immediately toward troubleshooting [large-file loading slowness](https://bugzilla.mozilla.org/show_bug.cgi?id=1216266).
* [Made DXR page rendering 4x faster.](https://github.com/mozilla/dxr/pull/485) It was taking 17s before on a 13KLOC file.
* Review [Rust plugin fix](https://github.com/mozilla/dxr/pull/483).

#### Emptying the patch queue
* [Refactor remaining C++ assumptions out of top-level testing harness.](https://github.com/mozilla/dxr/commit/ea076e827004d7d40bc307a82c8617bb44998a78)
* Review and merge a [fix to pop-up handling](https://github.com/mozilla/dxr/pull/480).
* Polish and merge pelmers' [SVG patch](https://github.com/mozilla/dxr/pull/472). We can now both view and search inside SVGs.
* Reviewed Peter's [docker port of DXR](https://github.com/mozilla/dxr/pull/488).

### Other
* Presented Hello starfield charts. Well-received. We now know what's causing 40% of our failures and have some idea on a common cause for another 51%.
* letsencrypt meeting. [Advised the team](https://github.com/letsencrypt/letsencrypt/issues/1185#issuecomment-154196175) on hash-based release repeatability.
* Filed schedule request for Mozlando session: Sgt. Rose's Lonely Coders Club BOF.
* Got xhyve and docker going on OS X. xhyve is a replacement for VBox, not a panacea reimplementation of libcontainer on Darwin.
* My [peep-style hash checking patch](https://github.com/pypa/pip/pull/3137/) has been merged into pip! It'll be part of pip 8, out early 2016.

## 2015-11-09
* Got xhyve and docker going on OS X.
* Reviewed Peter's [docker port of DXR](https://github.com/mozilla/dxr/pull/488).
* Filed schedule request for Mozlando session: Sgt. Rose's Lonely Coders Club BOF.

## 2015-11-06
* Merged slow-rendering patch. Files now render 4x as fast.
* Stop installing in editable mode on prod.
* Update the docs in a few places where they had fallen behind.
* Polish and merge pelmers' [SVG patch](https://github.com/mozilla/dxr/pull/472). We can now both view and search inside SVGs.
* Review [patch letting us index Python files with coding cookies](https://github.com/mozilla/dxr/pull/476).
* Review and merge a [fix to pop-up handling](https://github.com/mozilla/dxr/pull/480).
* Review (and close) the [`npm install --production` patch](https://github.com/mozilla/dxr/pull/380).
* [Refactor remaining C++ assumptions out of top-level testing harness.](https://github.com/mozilla/dxr/commit/ea076e827004d7d40bc307a82c8617bb44998a78)

## 2015-11-05
* Presented Hello starfield charts. Well-received.
* letsencrypt meeting. [Advised the team](https://github.com/letsencrypt/letsencrypt/issues/1185#issuecomment-154196175) on hash-based release repeatability.
* Help nrc get nosetests working (outside the Vagrant box) so he could write some Rust tests.
* Review [Rust plugin fix](https://github.com/mozilla/dxr/pull/483).
* Polished and put up [PR for slow-file-rendering bug](https://github.com/mozilla/dxr/pull/485).

## 2015-11-04
* [Add `dxr list` command](https://github.com/mozilla/dxr/commit/b1dfbfb4b67b0ef0822bbdb5d8a06fa8d7d03a58), both for fubar but more immediately toward troubleshooting [large-file loading slowness](https://bugzilla.mozilla.org/show_bug.cgi?id=1216266).
* Nudged pip hashing PR again.
* Chased slow large-file-rendering behavior. Got it from 17s to 3s locally.

## 2015-11-03
* Fixed a couple of [scroll-blanking](https://bugzilla.mozilla.org/show_bug.cgi?id=1212956) and [case-sensitivity](https://bugzilla.mozilla.org/show_bug.cgi?id=1072546) DXR bugs that were driving everyone crazy.

## Weekly Highlights
### Hello
* Got Hello stats to [take browser-reported state into account](https://github.com/erikrose/hello_stats/commit/c07869d27c8f21fefdf360fe53462a5a87c9732e).
* [Reorganize Hello metrics code into modules](https://github.com/erikrose/hello_stats/commit/7e6b0b5469358f094456dcf20e6c6151a67b71a0) so I don't go insane.
* Do a dump of sessions that get only to Starting for Standard8.
* Session Progress metrics now take exceptions into account.
* Did an ad hoc analysis of a day's Hello data. Found a common cause of 40% of failures.
* Invented starfield charts. Used them to find patterns in the Hello noise. Found a lot of interesting and actionable stuff.

### DXR
* [Add python requirement installation to DXR build system](https://github.com/mozilla/dxr/pull/477) so new-to-Python contribs have a chance of ever getting their requirements updated.
* Chase scroll-blanking bug.

### Lets encrypt
* I'll start with nginx support.

## 2015-11-02
* Upgrade to El Cap. Upgrade a bunch of other yakky things as a result: iStat Menus, vagrant, VirtualBox. Fight with my mouse driver.
* [Add python requirement installation to DXR build system](https://github.com/mozilla/dxr/pull/477) so new-to-Python contribs have a chance of ever getting their requirements updated.

## 2015-10-30
* Session Progress metrics now take exceptions into account.
* Did an ad hoc analysis of a day's Hello data. Found a common cause of 40% of failures.
* Invented starfield charts. Used them to find patterns in the Hello noise. Found a lot of interesting and actionable stuff.

## 2015-10-29
* Turns out ci.m.o is going away (not getting its cert renewed), so that's more work for me.
* Went to letsencrypt dev meeting. I'll start on nginx support in about a week, after I finish up DXR fires and Hello metrics.
* Worked on getting Hello metrics to take exceptions into account. Got the Python going.

## 2015-10-28
* Success! Got Hello stats to [take browser-reported state into account](https://github.com/erikrose/hello_stats/commit/c07869d27c8f21fefdf360fe53462a5a87c9732e).
* [Reorganize Hello metrics code into modules](https://github.com/erikrose/hello_stats/commit/7e6b0b5469358f094456dcf20e6c6151a67b71a0) so I don't go insane.
* Do a dump of sessions that get only to Starting for Standard8.

## Weekly Highlights
### Pip
* Work through UX implications of wheel caches and durability limits of "reproducible" wheel hashes, and make a [stronger pitch](https://github.com/pypa/pip/pull/3137#issuecomment-149794463) that we should launch pip 8 with the wheel cache disabled during hash-checking.
* [Replied](https://github.com/pypa/pip/pull/3137#issuecomment-149924857) to review comments. Got a +1 for merging!
* [Add support](https://github.com/erikrose/pip/commit/f38fc903f27aff9d7a903f65d3c51aca8384b740) for the `--require-hashes` option within requirements files.
* [Write `peep port`](https://github.com/erikrose/peep/pull/109) to port peep requirements files to pip 8's hashing.

## DXR
* Review [DXR patch for SVG search](https://github.com/mozilla/dxr/pull/472).
* Do some design toward new case-sensitivity syntax.
* Review and merge [the last of the removal of the useless called-by filters](https://github.com/mozilla/dxr/pull/473).

## Hello
* Send a fresh set of success/failure dumps over to Tokbox.
* Walked Tokbox through why a certain failure was considered a failure.
* Work on refactoring Hello metrics to pay attention to built-in client state as well.

## MDN
* Review [new MDN subscription feature](https://github.com/mozilla/kuma/compare/watch-tree-842340?expand=1) based on django-tidings. Suggest [a design](https://bugzilla.mozilla.org/show_bug.cgi?id=1157747#c7).
* Review a second round of [MDN tidings work](https://github.com/mozilla/kuma/commit/60b03b6113baae52cc9b5bf8ec277ff1def698cf#commitcomment-13955263).

## 2015-10-27
* Walked Tokbox through why a certain failure was considered a failure.
* Work on refactoring Hello metrics to pay attention to built-in client state as well.

## 2015-10-26
* Finalize `peep port`.
* Do one final round of testing on pip hashing. Turns out it doesn't complain about unpinned requirements if they're already installed (because they're checked only when collecting files), but that's not a showstopper. Ask for merge.
* Review and merge [the last of the removal of the useless called-by filters](https://github.com/mozilla/dxr/pull/473).
* Send a fresh set of success/failure dumps over to Tokbox.

## 2015-10-23
* [Write `peep port`](https://github.com/erikrose/peep/pull/109) to port peep requirements files to pip 8's hashing.
* Review [MDN tidings work](https://github.com/mozilla/kuma/commit/60b03b6113baae52cc9b5bf8ec277ff1def698cf#commitcomment-13955263) again.

## 2015-10-22
* Review [new MDN subscription feature](https://github.com/mozilla/kuma/compare/watch-tree-842340?expand=1) based on django-tidings. Contribute [a design](https://bugzilla.mozilla.org/show_bug.cgi?id=1157747#c7).
* Review [DXR patch for SVG search](https://github.com/mozilla/dxr/pull/472).

## 2015-10-21
* [Add support](https://github.com/erikrose/pip/commit/f38fc903f27aff9d7a903f65d3c51aca8384b740) for the `--require-hashes` option within requirements files.
* [Replied](https://github.com/pypa/pip/pull/3137#issuecomment-149924857) to review comments. Got a +1 for merging!

## 2015-10-20
* Work through UX implications of wheel caches and durability limits of "reproducible" wheel hashes, and make a [stronger pitch](https://github.com/pypa/pip/pull/3137#issuecomment-149794463) that we should launch pip 8 with the wheel cache disabled during hash-checking.

## Weekly Highlights
### Hello
* Deploy new Hello session progress metrics which end each tryst with the terminating event (so we can measure failing trysts' lengths).
* Work on teaching metrics about the built-in client's state reporting.
* Explain segment failures to TokBox at length.

### Pip
* [Disable wheel caching](https://github.com/erikrose/pip/commit/925e4b44667105426de5326f59dcc6daf123c5fa) when pip hashing is enabled. This fixes the default experience unpleasantness and keeps us down to 2 trust anchors, pip itself and the package hashes, without introducing the wheel cache as a third one.
* [Politic](https://github.com/pypa/pip/pull/3137#issuecomment-149272981) toward getting pip hashing merged. Work out how it could merge smoothly into a later "lockfile" implementation.
* Come up with a potential way to have wheel caching *and* security.

### DXR
* Field bugs about a few fires that have cropped up.

## 2015-10-19
* [Politic](https://github.com/pypa/pip/pull/3137#issuecomment-149272981) toward getting pip hashing merged. Work out how it could merge smoothly into a later "lockfile" implementation.
* Document wheel-cache disabling under hash-checking mode.

## 2015-10-16
* Disable wheel caching disabled when pip hashing is enabled. This fixes the default experience unpleasantness and keeps us down to 2 trust anchors, pip itself and the package hashes, without introducing the wheel cache as a third one.

## 2015-10-15
* Did some exploratory testing of pip hashing. Found [an unpleasantness with repeated installs](https://github.com/pypa/pip/pull/3137#issuecomment-148511757).

## 2015-10-14
* Fix Hello metrics crasher in prod.
* Work on teaching metrics about the built-in client's state reporting.
* Explain segment failures to TokBox at length.

## 2015-10-13
* Deploy new Hello session progress metrics which end each tryst with the terminating event (so we can measure failing trysts' lengths).
* Work on teaching metrics about the built-in client's state reporting.

## Highlights since long ago
* A little design work on the [Firefox Pause](https://bugzilla.mozilla.org/show_bug.cgi?id=1200425#c8) feature.
* Took [pip hashing](https://github.com/pypa/pip/issues/1175) from start to ready-to-merge. Advantages over peep:
 * Built into pip. Won't break every time a new pip release comes out.
 * Catches and complains about unfrozen dependencies at install time rather than deferring ImportErrors to runtime.
 * `pip download` and `pip wheel` now have hash support.
 * Nice error messages about unsupported requirement types (VCS checkouts, dirs, unpinned reqs)
 * Sensical interaction with legacy URL-dwelling hashes (#md5=...)
* DXR
 * Got DXR builds unstuck. (The build_* trees weren't triggered when the format version changed because, according to Fubar, Jenkins was having trouble at the time; and deploy was blocked on that.)
 * [Cachebusting](https://github.com/mozilla/dxr/pull/470)
 * Put out DXR, which caught on fire. It lost most of its indices, probably due to some manual intervention fubar had to do awhile back, which in turn was due to deploying a non-CI-passing version off master, which in turn was due to not having CD for awhile.
 * Met with fubar about getting CD working again.
   * He will...
     * Put a ci.m.o query (for the latest passing version) at https://github.com/klibby/dxr-docker/blob/master/docker/ubuntu-indexer/bin/dxr-setup.sh#L24, symmetric with what the web app deploy script now does.
     * Add timer to build* repos so they build regardless of not being updated. These 2 things will get us back to CD.
     * Add me to tree-build-failure notifications, which will suffice as a basic form of monitoring.
     * Move our docker stuff to DockerHub if quay.io doesn't have the build hooks we need. DockerHub has a POST URL you can hit to request a build. We'll hit that from 2 Jenkinses: both the one that builds DXR and the one that builds the docker repo(?).
   * I will...
     * Get a decent `dxr list` command going so fubar can see what's in the catalog. Maybe have it highlight dangling pointers, in the case that an index that should exist doesn't.
   * We'll think about...
     * Merging the docker and DXR repos. Downside: there's Mozilla-specific stuff in the docker repo. It's actually nothing but. Upside: Simpler deploy setup. Potential to share Docker setup once we switch our dev setup to Docker.
* Hello
 * Did a dump of a month's successes and failures we can drill into with TokBox.
 * Hooked up with a Telefonica person who can chase failures with me. Started explaining our metrics.



## 2015-10-12
* Polish PipHashing PR
 * [Restore docs about alternate hash algos in URLs.](https://github.com/pypa/pip/commit/76983f363acd3cff673b64cbcdd2eb1340a7a710)
 * [Factor up the idiom of reading chunks from a file until EOF.](https://github.com/pypa/pip/commit/be6dccb0345be31886f6647251c7c188fc7e1560)
 * [Add an --algorithm option to `pip hash`.](https://github.com/pypa/pip/commit/9e5e34e9f76f0855ed452d9b418abc5880eaa564)

## 2015-10-10
* Respond to review comments on pip hashing: doc clarity, a whitelist for strong hashes, style, support for the upcoming === as a pinning operator.

## 2015-10-08
* Resolve merge conflicts on pip hashing branch.
* Hook up with a Telefonica person who can chase failures with me.
* Respond to PipHashing reviews.
* Chase a [DXR case sensitivity state bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1212956).

## 2015-10-07
* Finish [pip docs on hash-checking mode](https://github.com/erikrose/pip/commit/14506f82611c914d3190a301fa8d8b2d0ee49168).
* [Add `--require-hashes` support on `pip download` and `pip wheel`](https://github.com/erikrose/pip/commit/c62cd71f0f6349689db5bd85b5fc3cc4b84d41c8).
* [Add `pip hash` command.](https://github.com/erikrose/pip/commit/09008bf1902621a965aa65e2380e6ca5568dfa9b)

## 2015-10-06
* Led WebDev Extravaganza. Talked about shipping static file cachebusting in DXR and about make in general.
* Helped jeffbradberry troubleshoot what turned out to be a VBox bug while setting up a DXR dev environment (to work on the Python plugin).
* Wrote pip docs on hash-checking mode.

## 2015-10-05
* Run dump of Tokbox session failures for September, so we can troubleshoot.
* Merge [cachebusting](https://github.com/mozilla/dxr/pull/470).
* Put out DXR, which caught on fire. It lost most of its indices, probably due to some manual intervention fubar had to do awhile back, which in turn was due to deploying a non-CI-passing version off master, which in turn was due to not having CD for awhile.
* Met with fubar about getting CD working again. He will...
 * Put a ci.m.o query (for the latest passing version) at https://github.com/klibby/dxr-docker/blob/master/docker/ubuntu-indexer/bin/dxr-setup.sh#L24, symmetric with what the web app deploy script now does.
 * Add timer to build* repos so they build regardless of not being updated. These 2 things will get us back to CD.
 * Add me to tree-build-failure notifications, which will suffice as a basic form of monitoring.
 * Move our docker stuff to DockerHub if quay.io doesn't have the build hooks we need. DockerHub has a POST URL you can hit to request a build. We'll hit that from 2 Jenkinses: both the one that builds DXR and the one that builds the docker repo(?).
* I will...
 * Get a decent `dxr list` command going so fubar can see what's in the catalog. Maybe have it highlight dangling pointers, in the case that an index that should exist doesn't.
* We'll think about...
 * Merging the docker and DXR repos. Downside: there's Mozilla-specific stuff in the docker repo. It's actually nothing but. Upside: Simpler deploy setup. Potential to share Docker setup once we switch our dev setup to Docker.

## 2015-10-04
* Finish cachebusting makefile.
* Write Flask extension for hashing static-asset URLs.

## 2015-10-02
* Work on cachebusting.
* Take a look at hello stats to see whether we can quickly isolate failing Tokbox sessions so they can troubleshoot.

## 2015-10-01
* Throw away webpack. It does everything in the universe, but it *insists* on doing everything in the universe. I have neither the time nor the inclination to restructure the whole of DXR (not just the JS!) as ES6 modules.
* Give up and start building my own out of makefiles. Bundling is going out of style with HTTP2 anyway.

## 2015-09-28
* Slog through the bad webpack documentation. Think about how to get cachebusting without rearranging all our JS.

## 2015-09-25
* Fix unicode error in Hashes unit test under Python 3.
* Decide against the -H short flag for --hashes for now.

## 2015-09-24
PipHashing:
* Fix remaining broken old tests.
* Move consume() to utils.
* Refactor an old test to use `with requirments_files`.
* Make Python-3-compatible.
* Switch to --hash=sha256:abcde spelling.
* Submit PR.

## 2015-09-23
* Write unit tests for Hashes and MissingHashes.
* Add test for --no-deps implication.
* Rebase and clean up everything.
* Chase a few last test regressions.

## 2015-09-22
* Talk with Standard8 about next steps in Hello metrics. Decide on the next 2-3 todos.
* Get all the PipHashing tests passing. Next, test success, and make sure all 3 hashing spots in pip.download are tested.

## 2015-09-21
* Got DXR builds unstuck. (The build_* trees weren't triggered when the format version changed because, according to Fubar, Jenkins was having trouble at the time; and deploy was blocked on that.)
* Made a date for a tour of the build system so I can help better get the rough edges sanded down.
* Slog through the PipHashing tests, making them pass. One or two are left.

## 2015-09-18
* Retool exception strategy: heavier exceptions, exception aggregation in all cases, nicer reporting, better introspection.

## 2015-09-17
* Move all the PipHashing checking deeper, into _prepare_file(), where the final link is available. This lets us raise more useful errors messages for requirements that don't support hashes, like VCS checkouts--not just "please put a hash there". Also, collect *all* error messages for output all at once, not just those of a single type.

## 2015-09-15
* Help Radika get DXR going on PC BSD.
* Add tests for hash-unsupported requirement types.
* Improve hash-supported error messages: they're no longer obliterated by hash-missing or unpinned ones.

## 2015-09-14
* PipHashing:
 * Simplify and failsafe hash-mismatch reporting.
 * Work on integration tests for the various kinds of mismatches we can have (VCS, file, HTTP, and already downloaded URLs).

## 2015-09-11
* [PipHashing](https://github.com/pypa/pip/compare/develop...erikrose:hashing?expand=1):
 * Got it working! Hashes are now checked at install time.
 * URL-based requirements (#md5=...) are treated just like flag-based ones, except they don't turn on --require-hashes.
 * Outrage Machine-derived URL-based hashes do not satisfy --require-hashes mode when they match, but they are still used to guard against transmission errors.
 * Make Hashes immutable, because it takes time- and order- dependence out of our brain while using it.
 * Have InstallRequirement keep its original Link around so we can differentiate between URL hashes from requirements files and ones downloaded from the (untrustworthy) Outrage Machine.


## 2015-09-10
* [PipHashing](https://github.com/pypa/pip/compare/develop...erikrose:hashing?expand=1):
 * Decide against big pip.download refactoring, which, while nice, will take a (larger) unknown amount of time and make reviews harder, delaying merging. I will, however, unify URL- and reqs-based hashing.
 * Implement unified hash checker class.
 * Come up with reasoning showing that they can be safely unified:

    If --require-hashes is off, all we have in `hashes` is, at most, the link hash (because otherwise we wouldn't get this far, since _check_for_missing_hashes() would have errored out), and it's required to match. If --require-hashes is on, we simply require any hash in `hashes` to match: if a requirements-file hash matches but the URL one pulled off the Outrage Machine by populate_link() doesn't, fine. I can't think of an exploit for that: if someone already controls your requirements file, they can make you run any software they like in any case.
 * Start tracing through pip.download and req_set, checking hashes and raising errors where we can't.

## 2015-09-09
* [PipHashing](https://github.com/pypa/pip/compare/develop...erikrose:hashing?expand=1):
 * Plan how and where to do hashing: will refactor much of download.py. Will unify legacy URL- and new flag-based hash-checking, doing both in a Hashes object. URL-based hashes will suffice to satisfy --require-hashes but not to activate it. The lack of weaker hashes in flags will nudge people in the right direction. May factor discrimination of different types of URLs out of download.py and call it from req_set so we don't have to teach the download machinery about --require-hashes app logic.
 * Add --require-hashes option.

## 2015-09-08
* Met Peter for lunch
* PipHashing:
 * Implement error reporting if hashes are missing or if versions are unpinned in hash-checking mode.
 * Implement --no-deps flip when in hash-checking mode.

## 2015-09-03
* PipHashing.
 * Decided that --no-deps and --require-hashes are implied by having any hashes in reqs.txt. This is a little surprising, but it fails safe: otherwise, dependencies of hashes packages will install without being hash-verified. If you want to be unsafe, you should say --ignore-hashes explicitly. Or have a --no-require-hashes.
 * optparse isn't really geared to expose option order (see its docs for a hacky approach), so we'll implement --sha256 for reqs.txt first and then come back to the CLI later.
 * [Got reqs.txt hash parsing working!](https://github.com/pypa/pip/compare/develop...erikrose:hashing?expand=1)

## 2015-09-02
* A little design work on the [Firefox Pause](https://bugzilla.mozilla.org/show_bug.cgi?id=1200425#c8) feature.
* Confirm that Jenkins VirtualBox support is fixed.
* Dig into the pip code. Let's try adding hashes to InstallRequirement.

## 2015-09-01
* Shaved yaks on the way to pip development: upgrade python, setuptools, virtualenv, brew.

## Weekly Highlights
### DXR
* Indexing is now 20% faster, and context menu machinery is rerwitten, giving us an option on i18n in the future.
* Redid build system. No more Grunt. Node footprint dropped from 30MB to 5MB. Unnecessary things no longer happen.
* Start looking into cachebusting to solve our JS deployment woes. webassets is nice and simple. webpack is the way the wind is blowing, but it's complicated.
* Merge fixes for spurious requests and for offset= and limit= getting into URLs.
* Mused about having DXR's build farm read travis.yml files.

### Hello
* A little over 12% of call attempt (session segment) failures are due to a crash. The rest of attempts that fail do so for some other reason.
* 1.38% of all calls (session segments) crash.
* The most disproportionate crashers are Android (which might also just be due to network timeouts, being on phones) and Windows 7 and 8 (which crash 1.6% of the time vs. 1.38%). p=?
* Crashes are overwhelmingly timeouts; there are hardly any instances of rapid double-joins. So it takes people awhile to restart their browsers, or they just don't bother.

### Advising
* Advised dstufft on ES for PyPI. Talked about a PyPI DXR instance.
* Help Peterbe understand ES flush() and refresh() and best-practice testing patterns.

## 2015-09-01
* Got [VirtualBox fixed on Jenkins](https://bugzilla.mozilla.org/show_bug.cgi?id=1200306) again.
* Advised dstufft on ES for PyPI. Talked about a PyPI DXR instance.
* Got started on [adding hashing to pip](https://github.com/erikrose/peep/wiki/PipHashing).

## 2015-08-31
* Mused about having DXR's build farm read travis.yml files.
* Got [better-makefile branch](https://github.com/mozilla/dxr/pull/467) working and merged.
* Merged optimize-refs branch, taking 25 minutes off moz-central builds (and the rest).
* Start looking into cachebusting to solve our JS deployment woes. webassets is nice and simple. webpack is the way the wind is blowing, but it's complicated.
* Merge [fixes for spurious requests and for offset= and limit= getting into URLs](https://github.com/mozilla/dxr/pull/466).

## 2015-08-29
* Got rid of Grunt, taking our node footprint from 30MB to 5MB. Upgraded nunjucks to 2.0. Upgraded npm-lockdown to 0.0.6.

## 2015-08-28
* Write up Hello crash-analysis results.
* Figure out what was wrong with my copy of DXR master (urllink package was hanging around from branch). Index moz-central to compare index size with optimize-refs before merging.
* Help Peterbe understand ES flush() and refresh() and best-practice testing patterns.
* Review [offset querystring param fix](https://github.com/mozilla/dxr/pull/466/).
* Rewrite DXR makefile so it's not terrible anymore. Keeps track of npm install calls. One "make" does all. We can get rid of Grunt and maybe 30MB of node libs.

## 2015-08-26
* Help Osmose with learning functional programming and writing up his intern job description.
* Hello metrics: explicit and non-tryst timeout capturing, double-Join crash detection. Trying to see how many of our Hello failures are caused by client crashes and whether those are disproportionately Windows. Start working on loading them into a local DB for crosscuts on clicker, browser, and version.

## 2015-08-25
* Get optimize-refs branch ready to merge. Start benching it. Run into OOM killer killing ES. Get through an index of optimize-refs. Index is 14GB. Why is it huge? Is master huge now too, perhaps due to indexing generated files now? It crashes when I try to index.

## Weekly Highlights
### DXR
* Iron out post-go-live kinks in DXR 2.0.
 * Fix [Python plugin unicode error](https://bugzilla.mozilla.org/show_bug.cgi?id=1193286) that was blocking indexing m-c and c-c.
 * Fix [double permalink bug](https://github.com/mozilla/dxr/pull/464).
 * Try to rig Jenkins to slide a "passed" branch along so we can trigger Docker builds off it. This turned out not to be a great approach, as there was no good way to get secrets onto Jenkins that couldn't be straightforwardly read out by anybody who owns a job (or with LDAP creds?). We'll probably switch back to dockerhub (from quay), which has a more diverse selection of triggers.
 * Chase [broken C++ indexing in DXR and 3 dupes](https://bugzilla.mozilla.org/show_bug.cgi?id=1194273). It was due to the lack of `make clean` in our new build process. So now rust, moz-central, and comm-central no longer have holes in their analysis.
* Gave feedback on [rust menu refactor](https://github.com/pelmers/dxr/commit/f40952d8ec25b585709fe62b77efa6d5e14a242c#diff-4be1ff386dc72e4704861aeb5cbe9b81R121) which will let us land our 50% speed boost.
* [Fix TypeError](https://github.com/mozilla/dxr/commit/4ae7a42e4c0d3492bd4f7b2e0fd512749a5f6fed) in config error message reporter which was obscuring config real error message.

### Hello
* Get Session Progress graph rigged up to midnight-spanning state bucket, and re-enable cron job.
* Did preliminary measurements of how long a Hello tryst needs to exist for it to reach bidirectional communication. 90% make it in <8s, 99% in <30s.
* Chased down the Tokbox graph breakage to some files Tokbox is no longer remembering to upload.
* Work on getting a more accurate measurement of the duration of Hello failures.
* With abr, decided to break down how many of Hello session failures are due to apparent client crashes. Within that, an OS split would test the hypothesis that Windows drivers are to blame.

### Other
* Filed 2016 intern request.

## 2015-08-24
* [Bug](https://bugzilla.mozilla.org/show_bug.cgi?id=938222#c20) [gardening](https://bugzilla.mozilla.org/show_bug.cgi?id=1196917) [etc.](https://bugzilla.mozilla.org/show_bug.cgi?id=1197839) [etc.](https://bugzilla.mozilla.org/show_bug.cgi?id=1109011)
* With abr, decided to break down how many of Hello session failures are due to apparent client crashes. Within that, an OS split would test the hypothesis that Windows drivers are to blame.
* Catch up on email from vacation.

## 2015-08-18
* Chase [broken C++ indexing in DXR and 3 dupes](https://bugzilla.mozilla.org/show_bug.cgi?id=1194273). We suspect it was due to the lack of `make clean` in our new build process. Yep! Fixed.
* [Fix TypeError](https://github.com/mozilla/dxr/commit/4ae7a42e4c0d3492bd4f7b2e0fd512749a5f6fed) in config error message reporter.

## 2015-08-17
* Review [PR porting Rust to new menu infra](https://github.com/erikrose/dxr/pull/2). Close it, and move the whole effort to a new integration branch. Fix urllib bug on the new branch, and start porting my left-behind refactorings to it.

## 2015-08-14
* Chased down the Tokbox graph breakage to some files Tokbox is no longer remembering to upload.
* Work on getting a more accurate measurement of the duration of Hello failures.
* Gave feedback on [rust menu refactor](https://github.com/pelmers/dxr/commit/f40952d8ec25b585709fe62b77efa6d5e14a242c#diff-4be1ff386dc72e4704861aeb5cbe9b81R121).

## 2015-08-13
* Did preliminary measurements of how long a Hello tryst needs to exist for it to reach bidirectional communication. 90% make it in <8s, 99% in <30s.
* Filed 2016 intern request.

## 2015-08-12
* Take a 2nd swing at the double-permalink bug. The new fix changes less, is tested, and doesn't change the format version.
* Take a look at [broken macro hovers](https://bugzilla.mozilla.org/show_bug.cgi?id=1193808).
* Rig Jenkins to slide a "passed" branch along so we can trigger Docker builds off it. This turned out not to be a great approach, as there was no good way to get secrets onto Jenkins that couldn't be straightforwardly read out by anybody who owns a job (or with LDAP creds?).
* Get Session Progress graph rigged up to midnight-spanning state bucket, and re-enable cron job.

## 2015-08-11
* Fix [Python plugin unicode error](https://bugzilla.mozilla.org/show_bug.cgi?id=1193286) that was blocking indexing m-c and c-c.
* Fix [double permalink bug](https://github.com/mozilla/dxr/pull/464).



## 2015-08-10
* Finish and give DXR lightning talk.
* Update https://wiki.mozilla.org/Loop/Session and reply to Dan about session division algos.

## 2015-08-09
* Prep DXR lightning talk for Monday meeting.

## 2015-08-07
* Do a couple of counts of mobile success rate for FF39 and 40 to (in)validate Gareth's GA numbers. Everything looks fine from the server end.
* Review XPIDL support one more time. Landed!
* Review [additional menu items for Python](https://github.com/mozilla/dxr/pull/459).
* Write DXR 2.0 lightning talk for Monday.

## 2015-08-06
* Update Session Progress graph with new midnight-spanning algo numbers, manually.
* Review search result truncation. Let's see if we can fix it with markup and CSS changes.
* Approve https://github.com/mozilla/dxr/pull/455.

## 2015-08-05
* Get clang-plugin Refs to a does-work state.
* Review [spurious q= requests again](https://github.com/mozilla/dxr/pull/455).
* r+ [path promotion](https://github.com/mozilla/dxr/pull/443).
* DXR 2.0 is in production!
* Get Hello midnight-spanning algo to a should-work state.

## 2015-08-04
* Troubleshoot deployment some more. Jenkins isn't noticing new commits for some reason. Fixed: bad branch identifier (don't believe the docs). Also discover that the ZLB was caching Jenkins API responses, feeding the deploy script a stale idea of where the tip is.
* Vet Hello Session Progress security with ulfr.
* Get clang-plugin Refs to a should-work state. This is toward our 25-50% indexing speedup.

## Weekly Highlights
* Merge ES branch to master!!!
* Troubleshoot deployment with fubar.
* Review [per-tree es_index option](https://github.com/mozilla/dxr/pull/462).
* Review [symlink handling](https://github.com/mozilla/dxr/pull/458).
* Review [hglib upgrade](https://github.com/mozilla/dxr/pull/461).
* Review [promoted paths](https://github.com/mozilla/dxr/pull/443) again.
* Finish reviewing [XPIDL support](https://github.com/mozilla/dxr/pull/456).
* Add [a per-tree es_shards option](https://github.com/mozilla/dxr/commit/52d4ac144ed90182591bf752834a2921a30191dc) to see if that fixes our stage timeouts. It does!
* Simplify design of new menu system, turning MenuMakers into Ref subclasses.

## 2015-08-03
* Review [per-tree es_index option](https://github.com/mozilla/dxr/pull/462).
* Review [symlink handling](https://github.com/mozilla/dxr/pull/458).
* Review [hglib upgrade](https://github.com/mozilla/dxr/pull/461).
* Merge ES branch to master!!!
* Troubleshoot deployment with fubar.
* Finish _refs_from_view() replacement sketch (should-work) and write the first clang Ref subclass.

## 2015-07-31
* Work on simplifying new menu system, turning MenuMakers into Ref subclasses.

## 2015-07-30
* Finish reviewing [XPIDL support](https://github.com/mozilla/dxr/pull/456).
* Review [symlink support](https://github.com/mozilla/dxr/pull/458).
* Review [promoted paths](https://github.com/mozilla/dxr/pull/443) again.

## 2015-07-28
* Review [path promotion and highlighting patch](https://github.com/mozilla/dxr/pull/443) again.
* Add [a per-tree es_shards option](https://github.com/mozilla/dxr/commit/52d4ac144ed90182591bf752834a2921a30191dc) to see if that fixes our stage timeouts.

## Highlights since 2015-07-14
### DXR
* Reviews
 * Review [path promotion and highlighting patch](https://github.com/mozilla/dxr/pull/443) some more.
 * Review [filter unioning](https://github.com/mozilla/dxr/pull/446) again.
 * Review [XPIDL plugin](https://github.com/mozilla/dxr/pull/456).
 * Review [https://github.com/mozilla/dxr/pull/455](infinite scroll fix).
 * Review [symlink handling](https://github.com/mozilla/dxr/pull/458).
 * Review [promoted results](https://github.com/mozilla/dxr/pull/443) again.
 * Review [https://github.com/mozilla/dxr/pull/455](infinite scroll fix).
* Troubleshoot [ES timeouts for very long lines](https://bugzilla.mozilla.org/show_bug.cgi?id=1183952). Simply ignoring 1 ridiculous file did the trick.
* Refactor rust plugin's menu module for 25% speed boost refactoring.
* Coach new_one on his upcoming presentation.

### Hello
* Hone metrics to make true errors stand out. Encouragingly, the more accurate I make them, the better our success rate.
 * Filter out HTTP errors.
 * Work around ES sorting bug.
 * Filter out unsupported iPad browser which was falsely inflating our denominator and Join line.
 * Implement timeout handling.
* Design Session-Progress algo that groks midnight-spanning sessions. That's the last source of metrics inaccuracy I know about.
* Help dmose figure out [whether our new telemetry is inaccurate](https://bugzilla.mozilla.org/show_bug.cgi?id=1182031#c14). With Standard8, hashed out useful engineering metrics for the near future, talked about possible uses for the new exception logging, and picked his brain about corner cases and likely sources of failures.
* [Chase a suspected-serious Hello bug through the logs.](https://bugzilla.mozilla.org/show_bug.cgi?id=1149097#c6)

## 2015-07-27
* [Chase a particular Hello bug through the logs.](https://bugzilla.mozilla.org/show_bug.cgi?id=1149097#c6)
* Review [promoted results](https://github.com/mozilla/dxr/pull/443) again.
* Coach new_one on his upcoming presentation.
* Review [symlink handling](https://github.com/mozilla/dxr/pull/458).

## 2015-07-24
* Help fubar track down ES timeouts in stage. Bigdesk works these days, but it doesn't track shards and doesn't help me find the active nodes. No luck with Kopf or paramedic or elastichq.
* Pretty up Hello Session-Progress midnight algo.
* Review [https://github.com/mozilla/dxr/pull/455](infinite scroll fix).

## 2015-07-23
* Hello meetings galore. Help dmose figure out [whether our new telemetry is inaccurate](https://bugzilla.mozilla.org/show_bug.cgi?id=1182031#c14). With Standard8, hashed out useful engineering metrics for the near future, talked about possible uses for the new exception logging, and picked his brain about corner cases and likely sources of failures.
* Finish sketch of Hello Session-Progress algo that groks midnight-spanning sessions. That's the last source of metrics inaccuracy I know about.

## 2015-07-22
* Finish [porting rust's menu module to menu makers](https://github.com/mozilla/dxr/pull/453/), for a 25-50% clang indexing speed boost.
* Move description of session computation [to the wiki](https://wiki.mozilla.org/Loop/Session).
* Begin sketch of Hello Session-Progress algo that groks midnight-spanning sessions.

## 2015-07-21
* More porting rust's menu module to menu makers

## 2015-07-20
* Review new_one's end-of-internship talk outline.
* Refactor rust plugin's menu module for 25% speed boost refactoring.

## 2015-07-17
* Try to [smother the Case Sensitive checkbox in its nest](https://bugzilla.mozilla.org/show_bug.cgi?id=1184747#c2).
* Review [XPIDL plugin](https://github.com/mozilla/dxr/pull/456).

## 2015-07-16
* Hello stats: hone metrics to make true errors stand out. Encouragingly, the more accurate I make them, the better our success rate.
 * Filter out HTTP errors.
 * Work around ES sorting bug.
 * Filter out unsupported iPad browser which was falsely inflating our denominator and Join line.
 * Implement timeout handling.
* Design midnight-spanning algorithm.

## 2015-07-15
* Review filter unioning again. r+
* Think about what to do about [ES timeouts for very long lines](https://bugzilla.mozilla.org/show_bug.cgi?id=1183952).
* Get ahold of loop-client logs and finish user-agent breakdown so we can direct our efforts A/B testing "unsupported browser" pages.

## 2015-07-14
* Review [path promotion and highlighting patch](https://github.com/mozilla/dxr/pull/443) some more.
* Review [filter unioning](https://github.com/mozilla/dxr/pull/446) again.
* Submit Q3 goals.
* Offer metrics help to Shell for PL review.
* Book intern spin-down travel.



## 2015-07-13
* Review big [path promotion and highlighting patch](https://github.com/mozilla/dxr/pull/443).

## 2015-07-10
* Reply to Marr about DXR-on-pypy.
* Review [line break display fix](https://github.com/mozilla/dxr/pull/452).
* Review [deep permalink fix](https://github.com/mozilla/dxr/pull/447).
* Review [union_only filters](https://github.com/mozilla/dxr/pull/446).
* Review [blame-link highlight tracking](https://github.com/mozilla/dxr/pull/448).
* Review [VCS link patch](https://github.com/mozilla/dxr/pull/451).

## 2015-07-09
* Chase loop-client logs.
* Orient Saptarshi on Hello arch.

## 2015-07-08
* Report on differences between Google Analytics counts of Hello sessions and mine (and Heka's).
* Add browser and OS breakdown to Hello Kibana graphs.
* Work with bobm to get good browser breakdown numbers from loop-client logs.

## 2015-07-07
* Ported clang to new menu pipeline. Indexing is now 25% faster for moz-central, 50% faster for the Python 3.4 codebase. ES index is 400MB smaller.

## 2015-07-06
* Intern midterm evaluations
* Got initial [new menu pipeline](https://github.com/mozilla/dxr/pull/453) going. This should substantially increase indexing speed and probably even cut the ES storage requirements.

## 2015-07-02
* Optimize indexing. Looks like url_for() is a hot spot, surprisingly. Work on moving that to request time, which should also shrink the index.

## 2015-07-01
* [Restore same-symbol highlighting.](https://github.com/mozilla/dxr/pull/449)
* Refactor to make refs and regions [symmetric](https://github.com/mozilla/dxr/commit/55888117374aaf9399d14a59abd01cc5f593ec7a) and [encapsulated](https://github.com/mozilla/dxr/commit/95d6b8349d0cec68d0deb1f911e713fb178cae41).

## 2015-06-30
* Review [extra line breaks on copy-paste](https://github.com/mozilla/dxr/pull/444).
* Review [harmless-error swallowing for VCS invocations](https://github.com/mozilla/dxr/pull/441).
* Review [trailing slash tolerance for folder URLs](https://github.com/mozilla/dxr/pull/442).
* [Let searches for qualified but argless functions work (bug 1171242).](https://github.com/mozilla/dxr/pull/445)

## 2015-06-29
* Wrote up [a summary of my spam-fighting knowledge](https://github.com/mozilla/webdev/pull/16#issuecomment-116779724).
* Posted [recording of #mozwww DXR 2.0 session](https://vimeo.com/132137703).
* Landed [direct-file searches](https://bugzilla.mozilla.org/show_bug.cgi?id=1171313).
* Reviewed [path trailing slash fix](https://github.com/mozilla/dxr/pull/442).

## 2015-06-19
* Review [search mechanism unification](https://github.com/mozilla/dxr/pull/422) again.
* Review [rust fixes](https://github.com/mozilla/dxr/pull/437).
* Plan Whistler time.
* Design path results with pelmers.

## 2015-06-18
* My Session Progress graph now exists at the bottom of [https://metrics.services.mozilla.com/loop-server-dashboard/](https://metrics.services.mozilla.com/loop-server-dashboard/). It's a start toward figuring out why our sessions go awry. Next comes digging into the failures.
* File a [Jenkins reliability cry for help](https://bugzilla.mozilla.org/show_bug.cgi?id=1176065).

## 2015-06-17
* Review [post-test examination](https://github.com/mozilla/dxr/pull/435/).
* Review [deletion of non-AJAX search](https://github.com/mozilla/dxr/pull/422).
* Review [VCS optimization](https://github.com/mozilla/dxr/pull/436) so pages will load on stage again.
* Nail down plans for initial [PipHashing](https://github.com/erikrose/peep/wiki/PipHashing) work.

## 2015-06-16
* Review [clang function arg extent fixes](https://github.com/mozilla/dxr/pull/434/).
* Approve [a proof of concept](https://github.com/pelmers/dxr/commit/12b1889af2e018a58b6a0c5d45149278a9527a1c#diff-0f568a550b703c2b7eaf0be42f2e42d4) toward addressing our crazy VCS speed issue on stage.

## 2015-06-15
* Review [previous_revisions fix](https://github.com/mozilla/dxr/pull/432).
* [Audit ref and id choices.](https://github.com/mozilla/dxr/pull/428#issuecomment-112127949)

## 2015-06-12
* [Kicked around design for friendlier case-sensitive searching.](https://bugzilla.mozilla.org/show_bug.cgi?id=1174170#c3)
* Helped phrawzty with git and Socorro ES cluster optimization.
* Finish porting Hello full-room-progress metric to S3/JSON/Heroku. It's deployed and running nightly. Now to do the JS graph....
* Questioned the value of promoted results in DXR.

## 2015-06-11
* Port Hello progress metric to S3/JSON.
* Help rhelmer speed up crash migration.
* Sketch a mockup for DXR promoted results.
* Reviewed PRs on [templating bugs](https://github.com/mozilla/dxr/pull/430) and [staging hg issues](https://github.com/mozilla/dxr/pull/429).
* Suggested to rhelmer where the bottleneck for AWS Socorro data loading might be. Now it goes 3x as fast.

## 2015-06-09
* Review [id: and ref: filters](https://github.com/mozilla/dxr/pull/428).
* [Add logging to deploy script.](https://github.com/mozilla/dxr/commit/843fedeeb1e975d2f74c3bcd3e12e69bb81f94bc) We were wondering for a few minutes why deploy was hung on stage.
* [Use](https://github.com/mozilla/dxr/commit/3413ad4637149559584c34f21662364495dd4792) [more](https://github.com/mozilla/dxr/commit/b3ea40371c848bf1c8142d538a27be5db4484212) HTTPS during vagrant setup. (Thanks, April!)
* Heroku looks excellent for my nightly Hello metrics job.
* Designed id: and ref: filters with Peter.
* Jenkins kicked off its first DXR indexing job. (fubar)

## Weekly Highlights

### DXR
* Mailed DXR users inviting them to try out 2.0 on staging. We've been getting good feedback ("Wow, the new DXR is fast!") and minor bug reports. Squashed some of those:
 * Review [title fix for AJAX searches](https://github.com/mozilla/dxr/pull/423).
 * [Fixed](https://github.com/mozilla/dxr/commit/a88c4e57d9d22fa39212c3c7dc55148d19d44178) [HTML-escaping bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1171154) on the es branch.
* Fubar started setting up Jenkins yesterday
* Help pelmers merge the big [permalink patch](https://github.com/mozilla/dxr/pull/419).
* Talk over [result-mixing](https://wiki.mozilla.org/DXR_Result_Mixing) mockups with pelmers.
* Talk over design of id: and ref: filters with pelmers.
* Reviewed permalink PR again. r+ at last!
* Reviewed [binary clickability](https://github.com/mozilla/dxr/pull/421) PR. r+

### Hello
* Put together [a histogram of furthest reached states](https://github.com/erikrose/hello_stats/blob/96a031c388786cbf49916a394d4639b83734372d/state_histogram.py) for Hello rooms that had 2 people in them simultaneously. ("some of the best numbers we've ever had")
* Shopped around for places to stick my Hello metrics script.
* Got access to Heka code that computes the Loop dashboard numbers.
* Figured out why participant counts differ between my state reconstruction and the logs.
* Got access to Tokbox logs so I can drill in farther with Hello metrics. Next, one of…

## 2015-06-08
* Help pelmers merge the big [permalink patch](https://github.com/mozilla/dxr/pull/419).
* Talk over [result-mixing](https://wiki.mozilla.org/DXR_Result_Mixing) mockups with pelmers.
* Collect some IDL knowledge from jcranmer and Mook_as.
* Talk over design of id: and ref: filters with pelmers.
* Review [title fix for AJAX searches](https://github.com/mozilla/dxr/pull/423).
* Shopped around for places to stick my Hello metrics script.

## 2015-06-05
* Asked KP for collab on figuring out why our Hello numbers are so different.
* Got access to Heka code that computes the Loop dashboard numbers.
* Asked about getting my histogram into the dashboard.
* Reviewed permalink PR again. r+ at last!
* Reviewed [binary clickability](https://github.com/mozilla/dxr/pull/421) PR. r+

## 2015-06-04
* Figured out why participant counts differ between my state reconstruction and the logs.
* [Fixed](https://github.com/mozilla/dxr/commit/a88c4e57d9d22fa39212c3c7dc55148d19d44178) [HTML-escaping bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1171154) on the es branch.
* Got access to Tokbox logs so I can drill in farther with Hello metrics. Next, one of…
 * Get with KP and see why our numbers are different.
 * Get these histograms onto the dashboard.
 * Go get deeper bidirectional-comm indications from somewhere (tokbox's S3 buckets?), and make my numbers more reliable thereby.

## 2015-06-03
* Put together [a histogram of furthest reached states](https://github.com/erikrose/hello_stats/blob/96a031c388786cbf49916a394d4639b83734372d/state_histogram.py) for Hello rooms that had 2 people in them simultaneously.
* Mailed DXR users about 2.0 beta being up on staging.

## 2015-06-02
* Review second half of [humongous permalink patch](https://github.com/mozilla/dxr/pull/419).

## 2015-06-01
* Review first half of big permalink patch.
* Formulate specific Hello stat to gather.

## 2015-05-29
* Help Siemens try DXR on a humongous codebase.
* Help Peter with (1) committing .git dirs to git (2) VcsTree class naming (3) CI build failures.
* Start sketching a state reconstructor for the Loop server log data.
* Review [no-binary-file-clicky path](https://github.com/mozilla/dxr/pull/421) again.
* Showed abr how to query for a session ID in ES. Analysis was throwing him off. Use the sessionId.raw subfield.

## 2015-05-28
* Reviewed Peter's no-binary-file-clicky patch.
* Planned concrete first goal for Hello analytics with abr.
* Added HTTPS support to pyelasticsearch so I can hit Loop's ES server.

## 2015-05-27
* Found out whd is the one to ask about Kibana access. Got Kibana and direct API access to Loop logs.
* Started integrating everything I know about Hello into a wall-size architecture diagram: everything I have to work with to get the answers we need.
* 1:1 with Peter
* Answer Peter's questions. He's working on decoupling DXR from hg's license.
* More spot-reviews of the continuing [permalink work](https://github.com/mozilla/dxr/pull/419#)

## 2015-05-26
* Decided with jezdez when to pair on peep hashing stuff. Also, https://github.com/pypa/pip/pull/2537/ may allow a nicer syntax than we had decided on earlier.
* Fix schema lib's peep hash in DXR.
* Whoops, hg is GPL. Having Peter switch us to piped access via hglib to avoid a complicated dual-licensing situation.
* Reviewed [pip 7.x fix for peep](https://github.com/erikrose/peep/pull/94).
* Started collecting access to the systems I need to chase the Hello "behavior".
* Did a cursory review of [Peter's permalink patch](https://github.com/mozilla/dxr/pull/419). Had a conversation with him about it. We decided to…
 * Move the permalink emission to core.py. We want deployers to be able to turn off the other VCS links without turning this off.
 * Move VCS URL-building to vcs.py, since omniglot doesn't care, per se, what VCS is in use; we might as well make use of the polymorphism that the class hierarchy already provides.
 * Have a VcsManager constructed in build.py that tree_to_repos() and vcs_for_path() can live on. Then the caches can live in its instance vars and go away after a tree is done being indexed. The access patterns work out perfectly with regard to each worker having its own cache.
 * Submit a patch to python-hglib to fix its "unknown" version problem that make it impossible to install from PyPI.

Omniglot will be pretty much gutted, with most of it being promoted into vcs.py. We should rename what's left, as "omniglot" is an awfully ambitious name for a 12-line thing that produces 4 links.

## 2015-05-21
* Paired more on permalinks etc. Figured out we can store newlines in ES and thus avoid a lot of code complexity w.r.t. skimmers.
* Chased [pyelasticsearch urllib3-on-Ubuntu issue](https://github.com/pyelasticsearch/pyelasticsearch/issues/174).

## 2015-05-20
* Paired with Peter on permalinks and making file skimmers happen (which also lays the foundation for syntax-colored and interactive search results).

## 2015-05-19
* Finish [merge of master into es to bring it up to date](https://github.com/mozilla/dxr/commit/b2dbd5b1e637afae0100085f9e5a532d3bd04b54). Also fix some failing tests that have been hiding behind buggy clang-version checks.

## 2015-05-18
* Spun up Intern Peter.
* Reinstated DXR indexing of comm-central.

## 2015-05-15
* CircleCI and drone.io are the 2 major test-in-Docker-containers contenders I see. They both demand full read and write GH access.
* [Invited a POC of a Jedi-based Python analyzer.](https://github.com/mozilla/dxr/pull/409#issuecomment-102504721)
* Read up on Hello networking: ICE, STUN, TURN.
* Determined that the mozharness build failure was due to an hg outage. And now people are complaining about comm-central being disabled. Jenkins and independent builds can't come soon enough.

## 2015-05-14
* [Fix thousands separators on staging.](https://github.com/mozilla/dxr/commit/b07d18c9a8b959a5ad7fb1ba2a569f732f245a14)
* Look into [docker on Jenkins](https://github.com/mozilla/dxr/pull/415#issuecomment-102134363).
* Read up on ICE.
* Decided what Peter will be working on: [permalinks](https://bugzilla.mozilla.org/show_bug.cgi?id=962108). This might be followed by [searching paths by default](https://wiki.mozilla.org/DXR_Query_Language_Refresh#Simple_Searching) or [indexing generated files](https://bugzilla.mozilla.org/show_bug.cgi?id=842547). We'll see what's at the top of the hopper after the first thing is done. It's not a small thing.

## 2015-05-13
* Got brain dump from Adam Roach about Hello failures.
* [Order Filters menu items](https://github.com/mozilla/dxr/commit/ffd5e9d95a71858395941ec92d54e543e5fe918e). Fixes bug 1122684.
* Sketched some ideas for a simpler, more consistent, CLI-compatible requirements.txt syntax (under Questions at https://github.com/erikrose/peep/wiki/PipHashing)
* [MERGED RUST SUPPORT!](https://github.com/mozilla/dxr/commit/d0f9d8f8ea0430196e45a798d55c3509959e9047)

## 2015-05-12
* Talked with Fubar. We'll build a new web cluster in SCL3, running the ES branch. That'll become the new prod. It'll be closer to ES, reducing latency. We can cut over with a DNS change. We'll run a Jenkins in SCL3 to coordinate indexing.
* Planned pip+hash support with jezdez. Wrote up a [lightweight spec](https://github.com/erikrose/peep/wiki/PipHashing), just for us. We're going to pair on it in a couple weeks.
* Got hooked up with Adam Roach, to get some Hello metrics in place.

## 2015-05-11
* Add thousands separators to the result count.
* Review [binary file display](https://github.com/mozilla/dxr/pull/386) again. Merge it in.
* Work on polishing the behavior of the Filters menu for multi-language codebases: sorting, indicating which filters work on which languages.

## 2015-05-08
* Add a result count. jrudermann uses this to do "google fights" to track trends in the codebase.
* Factor out some repetition in templates.
* Migrate from hand-built URLs to url_for().
* Give pelmers a selection of things to do for his internship.

## 2015-05-07
* Lightly review [new DXR Docker port](https://github.com/mozilla/dxr/pull/415).
* Upgrade the necessary bits of DXR so we can run on pypy.
* Got [Rust DXR tests](https://github.com/mozilla/dxr/pull/393) passing and integrated with the main test runner. Got the vagrant provisioner to install rust.

## 2015-05-05
* Re-review https://github.com/mozilla/dxr/pull/414 and merge in its Python analysis fixes.
* Work on integrating Rust plugin's tests with the greater suite.

## Highlights since 4/1/15

### DXR
* Staged ES branch (w/fubar).
* moz-central is now on [the staging DXR](http://dxr.allizom.com/)!
* Ported to ES 1.4.
* Fix crazy-wrong line numbers, an es prod blocker. Fixes [bug 1151034](https://bugzilla.mozilla.org/show_bug.cgi?id=1151034).
* [Taught `dxr delete` how to delete only named indices.](https://github.com/mozilla/dxr/commit/c081d93375125cd3dffae782a8df3a6dd72eeb30)
* Make deploy script tolerate NFS lock files and lag and failures when deleting old builds.
* Add a retry loop around the final refresh() during indexing. This let us finally get through moz-central.
* Lots of reviews
* Finish fixing the nav pane. [Types now contain all their members.](https://bugzilla.mozilla.org/show_bug.cgi?id=1127364#c4) And [there are no phantom macro entries](https://bugzilla.mozilla.org/show_bug.cgi?id=1127362).
* Fubar got DXR building releng repos based on a Docker image with a [custom entrypoint](https://github.com/klibby/dxr-docker/blob/master/entrypoint.py). Bounced some ideas back and forth with him. May add a repo_url to dxr.config and institute a `dxr pull` command to update or check out a repo so we wouldn't need a meta config file that generates DXR config files.
* Bring DXR docs up to date for the es branch.
* Fix skip_stages=index.
* Make object_folder default to source_folder's value to reduce the need for boilerplate and make spin-up simpler.
* Squash [Jenkins uinreliability](https://github.com/mozilla/dxr/commit/59a5db9b56ab914c8f7ca3e3a2f27abd75b07f31).
* [Determined that images are no longer a significant factor in index size or indexing time](https://bugzilla.mozilla.org/show_bug.cgi?id=1132740).
* Exploratory testing of es branch, looking for more prod blockers
* Talk to Hal about DXR launch plans.
* Write [an overview of DXR's index structure and plugin use](https://dxr.readthedocs.org/en/es/development.html#how-indexing-works).
* [Fix definitions links showing for things outside the source tree](https://github.com/mozilla/dxr/commit/a994140ce557e1147ef7c75d5d297543ab5fe6a8) (bug 1156984). That's the last known prod blocker!

### pyelasticsearch
* Fix some bugs with `_all` indices.
* Release [pyelasticsearch