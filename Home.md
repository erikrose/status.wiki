To do
=====

Done Things
===========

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
* Release [pyelasticsearch 1.2.3](https://pypi.python.org/pypi/pyelasticsearch/).
* Correct broken docs links in pyelasticsearch. Release 1.2.1 and 1.2.2.

### peep
* Merge a bunch of peep PRs.
  * Use the new 'link' attribute instead of the now deprecated 'url', bringing compat with pip 6.1.0 and 6.1.1.
  * Run Travis tests on the new, container-based workers for speed.
  * Experiment with running the full tox suite on Travis.
* Release peep 2.3.
* Merge [third-party index support and other requirements-file-dwelling-flag support](https://github.com/erikrose/peep/pull/71) into peep.
* Release [peep 2.4](https://pypi.python.org/pypi/peep/), with support for pip command-line flags within requirements.txt files.
* Made edmorley a committer on peep. Too many good patches. Sorry, Ed!
* Rewrote peep's readme a bit to bring it up to date with the state of PyPI and improve flow and formatting.
* Merge [flake8 addition to peep's travis runs](https://github.com/erikrose/peep/pull/88).
* [Batten down peep error handling](https://github.com/erikrose/peep/pull/90) so it tolerates weird/corrupt pip installations.

### Other
* Moved django-tidings to Mozilla GitHub org and made jezdez a maintainer so MDN doesn't get blocked.
* Chase Hello bugs.

## 2015-05-04
* File Q2 goals.
* Review [a nice collection of Python plugin fixes](https://github.com/mozilla/dxr/pull/414).

## 2015-05-01
* Write [an overview of DXR's index structure and plugin use](https://dxr.readthedocs.org/en/es/development.html#how-indexing-works).
* Talk to Hal about DXR launch plans.
* Exploratory testing of es branch, looking for more prod blockers

## 2015-04-30
* [Determined that images are no longer a significant factor in index size or indexing time](https://bugzilla.mozilla.org/show_bug.cgi?id=1132740).
* Tried to [get Jenkins to be more reliable](https://github.com/mozilla/dxr/commit/59a5db9b56ab914c8f7ca3e3a2f27abd75b07f31).
* Rewrote the 2nd half of the DXR docs for ES.

## 2015-04-29
* [Fix definitions links showing for things outside the source tree](https://github.com/mozilla/dxr/commit/a994140ce557e1147ef7c75d5d297543ab5fe6a8) (bug 1156984). That's the last known prod blocker!
* Fix skip_stages=index.
* Chase [image bloat in DXR indices](https://bugzilla.mozilla.org/show_bug.cgi?id=1132740).
* Make object_folder default to source_folder's value to reduce the need for boilerplate and make spin-up simpler.
* Bring DXR docs up to date for the es branch.

## 2015-04-28
* Finish fixing the nav pane. [Types now contain all their members.](https://bugzilla.mozilla.org/show_bug.cgi?id=1127364#c4) And [there are no phantom macro entries](https://bugzilla.mozilla.org/show_bug.cgi?id=1127362).
* Chase errant [jump to definition locations](https://bugzilla.mozilla.org/show_bug.cgi?id=1156984).

## 2015-04-24
* Chase [bad](https://bugzilla.mozilla.org/show_bug.cgi?id=1127364) [nav](https://bugzilla.mozilla.org/show_bug.cgi?id=1127362) links. Got a repro working.
* Fubar got DXR building releng repos based on a Docker image with a [custom entrypoint](https://github.com/klibby/dxr-docker/blob/master/entrypoint.py). Bounced some ideas back and forth with him. May add a repo_url to dxr.config and institute a `dxr pull` command to update or check out a repo so we wouldn't need a meta config file that generates DXR config files.
* Passed along some ES cluster experience from Lex Machina to the Socorro devs.

## 2015-04-23
* Chase [bad](https://bugzilla.mozilla.org/show_bug.cgi?id=1127364) [nav](https://bugzilla.mozilla.org/show_bug.cgi?id=1127362) links.
* Chase Hello bugs.
* [Batten down peep error handling](https://github.com/erikrose/peep/pull/90) so it tolerates weird/corrupt pip installations.

## 2015-04-22
* Review [jump to definition menu for Python](https://github.com/mozilla/dxr/pull/409).
* Chase [bad](https://bugzilla.mozilla.org/show_bug.cgi?id=1127364) [nav](https://bugzilla.mozilla.org/show_bug.cgi?id=1127362) links.

## 2015-04-21
* [Reviewed](https://github.com/mozilla/dxr/pull/410#issuecomment-94841241) infinite scroll again.
* Chased [blank nav entries](https://bugzilla.mozilla.org/show_bug.cgi?id=1127362).

## 2015-04-20
* Reviewed [infinite scroll fix](https://github.com/mozilla/dxr/pull/410/).
* Fix crazy-wrong line numbers, an es prod blocker. Fixes [bug 1151034](https://bugzilla.mozilla.org/show_bug.cgi?id=1151034).

## 2015-04-17
* Made edmorley a committer on peep. Too many good patches. Sorry, Ed!
* Rewrote peep's readme a bit to bring it up to date with the state of PyPI and improve flow and formatting.
* Merge [flake8 addition to peep's travis runs](https://github.com/erikrose/peep/pull/88).
* With Selena, come up with Maintainer and Maintainer Needed badges.
* pyelasticsearch:
 * Make delete_all_indexes() work.
 * Fix some bugs with `_all` indices.
 * Release [pyelasticsearch 1.2.3](https://pypi.python.org/pypi/pyelasticsearch/).
* Filed a PR against elasticsearch-py asking for the pyelasticsearch authors to be cited as a source.

## 2015-04-16
* Come up to date on FFOS plans, town halls, Ignite, etc.
* Merge [third-party index support and other requirements-file-dwelling-flag support](https://github.com/erikrose/peep/pull/71) into peep.
* Merge [an error message fix](https://github.com/erikrose/peep/pull/77) into peep.
* Release [peep 2.4](https://pypi.python.org/pypi/peep/), with support for pip command-line flags within requirements.txt files.
* Talk with people about Moz's direction.

## 2015-04-15
* Expenses, trip planning, paperwork, yay!
* Moved django-tidings to Mozilla GitHub org and made jezdez a maintainer so MDN doesn't get blocked.
* Merge a bunch of peep PRs.
  * Use the new 'link' attribute instead of the now deprecated 'url', bringing compat with pip 6.1.0 and 6.1.1.
  * Run Travis tests on the new, container-based workers for speed.
  * Experiment with running the full tox suite on Travis.
* Release peep 2.3.

## 2015-04-09
* Correct broken docs links in pyelasticsearch. Release 1.2.1 and 1.2.2.

## 2015-04-07
* Final review of [Python module filter](https://github.com/mozilla/dxr/pull/405)
* PyCon tutorial prep

## 2015-04-06
* Consider Wikimedia's [source_regex plugin](https://bugzilla.mozilla.org/show_bug.cgi?id=1150947#c1) for lower-memory regex searches.
* More PyCon tutorial prep. Sent setup instructions to the class.

## 2015-04-04 and 2015-04-05
* More PyCon tutorial work

## 2015-04-03
* moz-central is now on [the staging DXR](http://dxr.allizom.com/)!
* Review [`dxr shell` command](https://github.com/mozilla/dxr/pull/411).
* Review [module filter](https://github.com/mozilla/dxr/pull/405) (2nd round).
* Work on PyCon tutorial.

## 2015-04-02
* Make deploy script tolerate NFS lock files and lag and failures when deleting old builds.
* Improve output while indexing: [progress bars](https://github.com/mozilla/dxr/commit/04d3519d142141ba913660a3835a8d5030747b15), homogenized messaging
* Add a retry loop around the final refresh() during indexing. This let us finally get through moz-central.
* Work on PyCon tutorial.

## 2015-04-01
* ES branch is now staged!
* [Taught `dxr delete` how to delete only named indices.](https://github.com/mozilla/dxr/commit/c081d93375125cd3dffae782a8df3a6dd72eeb30)
* Patched [ES 1.4 long-line problem](https://bugzilla.mozilla.org/show_bug.cgi?id=1149170).
 * This run will fetch from _source. Let's see if it's too slow on common trigrams like "the". It takes tens of seconds reading at 20MB/s all the while. "regexp:for" takes 18s. Index folder is 5.75GB.
 * Indexing took 28 minutes. This run makes content a stored field. "regexp:for" takes 44s—even slower than _source! Index folder is 11.79GB, twice as big.
 * 28m again. Hybrid solution, using doc where we can and _source for things over 8919 Unicode points. "regexp:for" times out after 60s. :-P Index is 8.2GB after restarting ES and presumably thus some merging. Maybe I need to let merging settle down before I bench anything. Then ran an _optimize call. After that, IO calmed down to 0. Still times out after 60s. Started hitting CircuitBreakingException: [FIELDDATA] Data too large, data for [content] would be larger than limit of [622775500/593.9mb]] as well.
     * 15s: '(new RegExp(pattern, flags)).test((doc["{field}"].value === undefined ? _source["{field}"][0] : doc["{field}"].values[0]))'.format(field=raw_field),
     * 13s: '(new RegExp(pattern, flags)).test((doc["{field}"].value === undefined ? _source["{field}"][0] : doc["{field}"][0]))'.format(field=raw_field),
     * 15s: '(new RegExp(pattern, flags)).test((doc["{field}"].value === undefined ? _source : doc)["{field}"][0])'.format(field=raw_field),
     * 3s: '(new RegExp(pattern, flags)).test(doc["{field}"][0])'.format(field=raw_field),
     * Maybe use try/catch or something? That test is really expensive. Maybe an "if" would behave better; maybe it's not being lazy. Yeah, it's as slow as always using _source:
     * 15s: '(new RegExp(pattern, flags)).test(_source["{field}"][0])'.format(field=raw_field),
     * 15s: 'var re = new RegExp(pattern, flags); if (doc["{field}"].value === undefined) re.test(_source["{field}"][0]); else re.test(doc["{field}"][0]);'.format(field=raw_field),

## Weekly Highlights
* Land [parallel tree indexing](https://github.com/mozilla/dxr/commit/374f7adbefd8e0aa05463701e6aa18b12abcb01d), which lets us
 * Got `dxr clean` working.
 * Port `dxr serve` to Click.
 * Finish and manually test parallel-indexing-savvy deploy script.
 * Removed all top-level makefiles from test harnesses. Less boilerplate!
* Review [Python overrides filters and analysis refactoring](https://github.com/mozilla/dxr/pull/406).
* Review [Python class hierarchy menus](https://github.com/mozilla/dxr/pull/407).
* Upgrade to ES 1.4 in hopes of solving the refresh-hang bug at the end of indexing moz-central.

## 2015-03-31
* Land parallel indexing.
* Upgrade to ES 1.4
* Support fubar in staging the latest.
* Chase >32K-line bug.

## 2015-03-30
* Give [peep flake8 fixes](https://github.com/erikrose/peep/pull/78) another round of review, and merge it.
* Finish and manually test parallel-indexing-savvy deploy script.

## 2015-03-27
* Begin revising documentation for parallal indexing and some ES changes I missed.
* Begin porting deploy script for parallel indexing.

## 2015-03-26
* Push [massive parallel indexing commit](https://github.com/mozilla/dxr/commit/374f7adbefd8e0aa05463701e6aa18b12abcb01d).
* Review [Python class hierarchy menus](https://github.com/mozilla/dxr/pull/407).
* Port `dxr serve` to Click.

## 2015-03-25
* Review [Python overrides filters and analysis refactoring](https://github.com/mozilla/dxr/pull/406).
* Work on getting tests to pass under parallel tree indexing.

## 2015-03-24
* Got `dxr clean` working.
* Removed all top-level makefiles from test harnesses. Less boilerplate!

## Highlights
### General
* Landed [request-time rendering](https://github.com/mozilla/dxr/commit/559c7f69e1a299ceb72302619e9e61de9a5fad42). That's quarterly goal number 2.
* [Parallel indexing](https://wiki.mozilla.org/DXR_Parallel_Tree_Indexing), goal number 3, is coming along nicely. Indexing works. The web app works. Next: deployment.
* Release [pyelasticsearch 1.2](https://pypi.python.org/pypi/pyelasticsearch/).
* With Fubar, troubleshoot DXR staging deployment. [Add timeout and refresh config options for ES](https://github.com/mozilla/dxr/commit/24ee329cd3de2e08e36c43a0f606c423e8321260) so we can twiddle them.
* Started scheming with Kendall about a new DXR build system (Jenkins or whatever).
* Clean up DXR's CLI:
 * Rewrite dxr-build command in click. Get multilevel command with subcommands working. `dxr index` works!
 * Switch to a proper entrypoint-based command-line tool.
 * Support relative paths in config file.
 * Design away the top-level makefile in each test instance.
* Looked into Minion (hasn't been updated since 9/2014, but it's getting a FTE soon) and asked Luke about the website-scan-as-a-service stuff.

### Outreach
* Helped Ricky deploy with peep on Heroku. He'll need a custom buildpack, but forking Heroku's own should be easy.
* Review peep linter PR: https://github.com/erikrose/peep/pull/78.
* Helped pmac on cached, repeatable deployments. **It's really high time to add caching to peep. Set aside some time for that.** Everyone's solving it themselves, ad hoc, and taking a lot of time on it.
* Advised mythmon on npm-lockdown.
* [Advised MozReview folks how to get .h files to highlight as C++](https://bugzilla.mozilla.org/show_bug.cgi?id=1143713#c4).
* Brainstorm Python virtualenv redesign ideas with rhelmer and selena. Proposal: if the entrypoint has embedded libs (base64'd zip file, a la pip or setuptools), use those (and none other). Otherwise, search upward from the entrypoint until you find a .python dir, and use that.

### Major Reviews
* Review [Rust plugin, especially its tests](https://github.com/mozilla/dxr/pull/393).
* Review [Python callers analysis and another refactor](https://github.com/mozilla/dxr/pull/399).
* Reviewed [invalid Python trapping](https://github.com/mozilla/dxr/pull/400).
* A last round of review for [bases and derived filters](https://github.com/mozilla/dxr/pull/390)

## 2015-03-24
* Started scheming with Kendall about a new DXR build system (Jenkins or whatever).

## 2015-03-20
* Rewrite dxr-build command in click. Get multilevel command with subcommands working. `dxr index` works!
* Switch to a proper entrypoint-based command-line tool.
* Support relative paths in config file.
* Design away the top-level makefile in each test instance.
* Next: Implement "dxr clean" and config.clean_command, and get rid of dxr.config.in.

## 2015-03-19
* Review [contribute.json proposal for peep](https://github.com/erikrose/peep/pull/75).
* Help mkelly decide how to build on a schedule on Travis without giving up his GH auth token.
* Parallel tree indexing:
 * Finish designing.
 * Get the web app, the build process, the test harness, and tree-deployment process to a should-work state.
 * Next: the command-line tool (get it working, then rewrite in Click and turn into a single entrypointed command with subcommands after committing and maybe upgrading Flask), see if any of the tests pass. Look at all the TODOs; we need to make some parallelism fixes like not sharing a predictably named temp dir.

## 2015-03-18
* Helped pmac on cached, repeatable deployments. It's really high time to add caching to peep. Set aside some time for that. Everyone's solving it themselves, ad hoc, and taking a lot of time on it.
* Remove all URL builders in favor of Flask's url_for().
* Brought [parallel tree indexing design](https://wiki.mozilla.org/DXR_Parallel_Tree_Indexing) up to date.

## 2015-03-17
* Landed [request-time rendering](https://github.com/mozilla/dxr/commit/559c7f69e1a299ceb72302619e9e61de9a5fad42). That's quarterly goal number 2.
* Looked into Minion (hasn't been updated since 9/2014) and asked Luke about the website-scan-as-a-service stuff.
* Advised mythmon on npm-lockdown.

## 2015-03-16
* Got request-time rendering to a mostly working state. Not all tests pass yet.
* Helped Ricky deploy with peep on Heroku. He'll need a custom buildpack, but forking Heroku's own should be easy.
* Review peep linter PR: https://github.com/erikrose/peep/pull/78.
* [Advised MozReview folks how to get .h files to highlight as C++](https://bugzilla.mozilla.org/show_bug.cgi?id=1143713#c4).

## 2015-03-13
* Get ES tag generation passing tests.
* Get request-time file rendering from ES tags to a should-work state.

## 2015-03-12
* Review [Python callers analysis and another refactor](https://github.com/mozilla/dxr/pull/399).
* Get to a should-work state on ordered, balanced tags going into ES.

## 2015-03-11
* Review [Rust plugin, especially its tests](https://github.com/mozilla/dxr/pull/393).
* Work on request-time rendering.
* Help Fubar stage es branch. After talking to phrawzty, take a wild-ass guess that upping the shard count might dodge an hypothetical ES bug.
* Field a contrib who patched some omniglot bugs on master. Shunt him over to es and give him something to do.
* Discuss location of Python tokenization with Osmore and jeffbradberry. We're going to try to keep it local rather than moving it to post-build.

## 2015-03-10
* Brainstorm Python virtualenv redesign ideas with rhelmer and selena. Proposal: if the entrypoint has embedded libs (base64'd zip file, a la pip or setuptools), use those (and none other). Otherwise, search upward from the entrypoint until you find a .python dir, and use that.
* Stuck a sleep in the Jenkins script to make it fail at `vagrant ssh` less.
* Lay out mappings for request-time rendering.

## 2015-03-09
* Chased https://bugzilla.mozilla.org/show_bug.cgi?id=986522. Determined to make Jump To Definition a dynamic thing so we can find the definitions of entities that are referenced across translation units.
* Reviewed [invalid Python trapping](https://github.com/mozilla/dxr/pull/400).
* A little more request-time rendering

## 2015-03-06
* Fix a proxying corner case and release [pyelasticsearch 1.2](https://pypi.python.org/pypi/pyelasticsearch/), with a few other fixes.
* Help fubar troubleshoot staging deployment of DXR. [Add timeout and refresh config options for ES](https://github.com/mozilla/dxr/commit/24ee329cd3de2e08e36c43a0f606c423e8321260) so we can twiddle them.
* A last round of review for [bases and derived filters](https://github.com/mozilla/dxr/pull/390)
* Tried to repro [missing callers](https://bugzilla.mozilla.org/show_bug.cgi?id=986522) on es branch. I think it's fixed. Waiting for confirmation.
* Started [request-time file rendering](https://bugzilla.mozilla.org/show_bug.cgi?id=1045183).

## Weekly Highlights
* We have now Python module and package filters. (mkelly)
* Super- and subclass filters are also reviewed and on the way.
* [Add default support to schema](https://github.com/keleshev/schema/pull/52), so I can use it in DXR's config system.
* [Merge config system rewrite.](https://github.com/mozilla/dxr/commit/44678fc186d8dfb3a17eecf52dadc58fbeab7ef8)
* Help fubar track down the cause of a DXR ES indexing failure. [Swallow even more errors at error-time index deletion.](https://github.com/mozilla/dxr/commit/0e7bb4a)
* Wrote [an appendix to the docs detailing how to index mozilla-central with DXR](http://dxr.readthedocs.org/en/es/indexing-mozilla-central.html).
* Chased ci.m.o failures. Fixed them all!
 * [Got its vbox kernel module updated to jibe with last night's new kernel.](https://bugzilla.mozilla.org/show_bug.cgi?id=1139502)
 * [Switch to using a virtualenv.](https://github.com/mozilla/dxr/commit/12c739a51075c0595b65686718aa2d0902c5c146)
 * [Restore the broken clang++ link for clang 3.5.](https://github.com/mozilla/dxr/commit/37ebe7cf7cf5c791dc70c5a09afd7a73d2232775)
 * [Add Mercurial as a dependency.](https://github.com/mozilla/dxr/commit/218d6a797baf942a5c7c292d8918c679a8c2f604)
 * [Adapt to new anonymous namespace spelling in clang 3.5.](https://github.com/mozilla/dxr/commit/5582161e7ac874dd8bc39b611e3fb553128b3845)

## 2015-03-05
* [Responded to](https://bugzilla.mozilla.org/show_bug.cgi?id=986522) a clang bug.
* Chased ci.m.o failures some more. Fixed them all!
 * [Switch to using a virtualenv.](https://github.com/mozilla/dxr/commit/12c739a51075c0595b65686718aa2d0902c5c146)
 * [Restore the broken clang++ link for clang 3.5.](https://github.com/mozilla/dxr/commit/37ebe7cf7cf5c791dc70c5a09afd7a73d2232775)
 * [Add Mercurial as a dependency.](https://github.com/mozilla/dxr/commit/218d6a797baf942a5c7c292d8918c679a8c2f604)
 * [Adapt to new anonymous namespace spelling in clang 3.5.](https://github.com/mozilla/dxr/commit/5582161e7ac874dd8bc39b611e3fb553128b3845)

## 2015-03-04
* Wrote [an appendix to the docs detailing how to index mozilla-central with DXR](http://dxr.readthedocs.org/en/es/indexing-mozilla-central.html).
* Chased ci.m.o failures. [Got its vbox kernel module updated to jibe with last night's new kernel.](https://bugzilla.mozilla.org/show_bug.cgi?id=1139502)
* Reviewed [class hierarchy filters for Python](https://github.com/mozilla/dxr/pull/390/files).

## 2015-03-03
* [Merge config system rewrite.](https://github.com/mozilla/dxr/commit/44678fc186d8dfb3a17eecf52dadc58fbeab7ef8)
* Met with mkelly. He's going to do the context menus for the Python plugin next.

## 2015-03-02
* Help fubar track down the cause of a DXR ES indexing failure. [Swallow even more errors at error-time index deletion.](https://github.com/mozilla/dxr/commit/0e7bb4a)
* Finish up config rewrite.

## 2015-02-27
* In `schema`, prioritize Optionals based on one level of depth traversal. This enables DXR to demand a 'foo' key with a default but also take arbitrary other, optional str keys.
* Replace `validate` with with newly improved `schema` lib in DXR config system.

## 2015-02-26
* [Add default support to schema](https://github.com/keleshev/schema/pull/52), so I can use it in DXR's config system.
* Reviewed [Python bases/derived filters](https://github.com/mozilla/dxr/pull/390/).
* Reviewed [Python module/package filters](https://github.com/Osmose/dxr/commit/b8df3e79623afd059f0304267214018fb683e140).




## Weekly Highlights
* Config system rewrite, all the live-long week
* mkelly simplified the Python plugin and has a PR open for super- and subclass queries. Now he's working on module and package ones. 

## 2015-02-25
* Review [Python plugin refactor](https://github.com/mozilla/dxr/pull/389).

## 2015-02-23
* DXR config rewrite. Realized some of the difference between the index-time and request-time configs is essential complexity and edited https://wiki.mozilla.org/index.php?title=DXR_Parallel_Tree_Indexing to show where it will go in the "tree" doctype. Unification will happen when we do request-time rendering. Rather than copying a config file into an instance, we'll simply point to the same file we used during indexing.

## 2015-02-20
* DXR config rewrite

## 2015-02-19
* DXR config rewrite

## Weekly Highlights
* Released pyelasticsearch 1.1, with the best bulk API in the business.
* Wrote most of new DXR config system. Looking good. Buglink plugin collapsed by half, losing its TreeToIndex class completely and slimming down its FileToIndex by 3 instance vars. Mostly-redundant request-time config file will go away.
* Reviewed [rhelmer's S3 LRU proxy](https://gist.github.com/rhelmer/70d6709622e807cf8b92), fixing a bunch of race conditions and such.

## 2015-02-18
* Reviewed the Socorro's S3 proxy some more, finding a bunch of race conditions and such.
* DXR config rewrite

## 2015-02-17
* Wrote most of new DXR config system. Looking good. Buglink plugin collapsed by half, losing its TreeToIndex class completely and slimming down its FileToIndex by 3 instance vars.
* Reviewed [rhelmer's S3 LRU proxy](https://gist.github.com/rhelmer/70d6709622e807cf8b92).

## 2015-02-13
* Determined index size inflation is indeed caused by images.
* Designed new config system for DXR.

## 2015-02-12
* Released pyelasticsearch 1.1, with the best bulk API in the business.
* Ruminated with mkelly about whether we need to include an example instance with DXR.
* Registered for PyCon.
* Reviewed binary-file indexing.

## Weekly Highlights
* Design and implement entirely new bulk API for pyelasticsearch. It solves my DXR timeouts while indexing moz-central and closes several long-open feature requests.
 * Support all types of actions
 * Offer an alternate byte-based ceiling (which we need for DXR now that we index images)
 * Detect per-action errors
* Got through the an index run of the entire moz-central codebase on the new DXR!
* Explained DXR indexing and the Python plugin to mkelly.
* Helped nrc get started on tests for the Rust plugin.
* drone.io might be a good place to migrate DXR's CI to. They support nested containerization.

## 2015-02-12
* Polish commits and docs for pyelasticsearch 1.1 release.

## 2015-02-11
* Reimplement pyelasticsearch bulk indexing based on external iteration design. Works. Passes tests. Happy.
* Updated pyelasticsearch docs for release.
* Got through the an index run of the entire moz-central codebase on the new DXR. The pyelasticsearch bulk fix did the trick!

## 2015-02-10
* Realized the bulk API design won't work: it requires each call (of which potentially there are many, across different functions) to be wrapped in exception handling. Redesigned based on external iteration and helpers.
* Explained DXR indexing to mkelly.

## 2015-02-09
* Helped nrc get started on tests for the Rust plugin.
* marcell got DXR running on nixOS, and jamon discovered drone.io, which does CI on custom docker containers. That might suit us.
* Talked with Osmose about self-service DXR.
* Discovered some of my bulk action methods are kind of awkward and/or not good enough (don't expose useful params and make callers construct huge dicts all the time). Redesigned them.

## 2015-02-06
* Design new bulk API for pyelasticsearch
 * Support all types of actions
 * Offer an alternate byte-based ceiling (which we need for DXR now that we index images)
 * Detect per-action errors

## Weekly Highlights
* Release peep 2.2, with download progress bar.
* Fix [search crash on es branch](https://bugzilla.mozilla.org/show_bug.cgi?id=1127363) by rewriting highlight coalescing. I always wondered how that worked. It didn't.
* Re-reviewed mkelly's [help menu patch](https://github.com/mozilla/dxr/pull/379), did a little cosmetic work, and merged it in.
* Review pelmers' [image thumbnail indexing](https://github.com/mozilla/dxr/pull/379) and merge it in. Now we have thumbs and image viewing in DXR.
* Uniquify search needles coming out of clang. I wouldn't be surprised if this cuts the index size in half, which means cheaper AWS.
* DXR no longer emits confusing errors when used against non-GitHub git repos.
* Filed a bunch more Firefox UI bugs:
 * [Torn-off tabs can't be restored.](https://bugzilla.mozilla.org/show_bug.cgi?id=1128060)
 * [Context menus can't be used until mouseup.](https://bugzilla.mozilla.org/show_bug.cgi?id=1128072)
 * [Backgrounded windows jump to the fore while loading.](https://bugzilla.mozilla.org/page.cgi?id=voting/bug.html&bug_id=1128078)

## 2015-02-04
* Stop inserting duplicate needles into ES.
* Tolerate image files that contain non-ASCII-foldable unicode.
* Rejigger bulk-index batching so large images don't bunch up and cause timeouts. Add a generic bulk routine to pyelasticsearch, and give it a bytewise cap.

## 2015-02-03
* Review pelmers' [image thumbnail indexing](https://github.com/mozilla/dxr/pull/379) and merge it in. Now we have thumbs and image viewing in DXR.
* [Hide the changes to .hg/dirstate from git.](https://github.com/mozilla/dxr/commit/3e270f6e4d9ee70eccba377046c9cd8862cfd64f)

## 2015-02-02
* Release peep 2.2, with download progress bar.
* Fix [search crash on es branch](https://bugzilla.mozilla.org/show_bug.cgi?id=1127363) by rewriting highlight coalescing.
* Re-reviewed mkelly's [help menu patch](https://github.com/mozilla/dxr/pull/379), did a little cosmetic work, and merged it in.

## 2015-01-30
* Enticed Osmose deeper into DXR with Docker and our Python plugin.
* Gave [omniglot non-github error](https://github.com/mozilla/dxr/commit/73c11edc4a60689246c2600c54a943844c91cb64) a final review and polish, and merged it in.
* Review [infinite scrolling fix](https://github.com/mozilla/dxr/pull/384) and suggest some design directions.
* Reviewed an [attempted checkbox fix](https://github.com/mozilla/dxr/pull/383) and tried to reorient a contrib out of his depth.
* Gave [image thumbnailing](https://github.com/mozilla/dxr/pull/370) another round of review. Getting close now.
* Started reviewing [a peep patch to support 3rd-party indices](https://github.com/erikrose/peep/pull/71).
* Filed a bunch more Firefox UI bugs:
 * [Torn-off tabs can't be restored.](https://bugzilla.mozilla.org/show_bug.cgi?id=1128060)
 * [Context menus can't be used until mouseup.](https://bugzilla.mozilla.org/show_bug.cgi?id=1128072)
 * [Backgrounded windows jump to the fore while loading.](https://bugzilla.mozilla.org/page.cgi?id=voting/bug.html&bug_id=1128078)
* [Added download progress indication to peep.](https://github.com/erikrose/peep/commit/eda366463ef93eea801ccfe12bb5769963e5c8ad)

## 2015-01-29
* Moved papercuts discussion forward a notch.
* Mailed back Sean, a potentially delicious contrib who solve a whole mess of his own exotic problems with DXR and took the time to write me a very thoughtful 10K mail.
* Reviewed mkelly's DXR patch again.

## Weekly Highlights
* Release [pyelasticsearch 1.0](https://pypi.python.org/pypi/pyelasticsearch/). Pulling 5000 downloads a day.
 * Support modern versions of ES.
 * Fix broken Python 3.x support.
 * Go 15x faster (pushed up all the optimizations I did for DXR).
 * [Lots more](http://pyelasticsearch.readthedocs.org/en/latest/changelog/#v1-0-2015-01-23)
* Release [peep 2.1.2](https://pypi.python.org/pypi/peep/), with a cosmetic error message fix.
* Advised Stephen Donner on Python linters.
* [Fixed Pygments hang that was keeping DXR from making it through moz-central.](https://bugzilla.mozilla.org/show_bug.cgi?id=1124220) We can now index moz-central without hanging when we stage DXR-elasticsearch.
* Other DXR fixes around indexing moz-central
 * [Make computation of class hierarchy and method overriding 300,000 times faster for bad cases.](https://github.com/mozilla/dxr/commit/fe3765b0819739e4e64032297c885ec27dc23fa6) That gets us down to 108 minutes to index moz-central (after building). So we're in business again (or "after all").
 * Fixed a KeyError on visiting nonexistent indices.
 * Fixed a tacky redirect to a 404. (Just 404, please.)
 * [Tolerate warnings that aren't the result of a command-line -W option.](https://github.com/mozilla/dxr/commit/85e4889d7a0927dc56088c6ddb1f3d94bee3e307)
* Filed [request to stage ES branch](https://bugzilla.mozilla.org/show_bug.cgi?id=1126877).
* Contributors
 * Threw some design at [VCS hash in footers](https://github.com/mozilla/dxr/pull/369#issuecomment-71891548).
 * Reviewed [GitHub git-scheme fix](https://github.com/mozilla/dxr/pull/367/files#diff-774aa5331e788024187a2e0038014c07R191) again.

## 2015-01-28
* Filed [request to stage ES branch](https://bugzilla.mozilla.org/show_bug.cgi?id=1126877).
* Noticed [duplicate needles](https://bugzilla.mozilla.org/show_bug.cgi?id=1126922).
* Threw some design at [VCS hash in footers](https://github.com/mozilla/dxr/pull/369#issuecomment-71891548).
* Chased bad extents in search.
* Reviewed [GitHub git-scheme fix](https://github.com/mozilla/dxr/pull/367/files#diff-774aa5331e788024187a2e0038014c07R191) again.
* Responded to [a bug about a longstanding broken query](https://bugzilla.mozilla.org/show_bug.cgi?id=1111675#c5) and [one about permalinks](https://bugzilla.mozilla.org/show_bug.cgi?id=1097091#c4).
* Chased kernel panics on my machine. Upgraded the OS. Turned off graphics switching.

## 2015-01-27
* Played with my local index of moz-central.
 * Fixed a KeyError on visiting nonexistent indices.
 * Fixed a tacky redirect to a 404. (Just 404, please.)
 * Chased more indexing slowness. We had been running without the CSVs before; they were in /tmp and got deleted between runs.
 * [Make computation of class hierarchy and method overriding 300,000 times faster for bad cases.](https://github.com/mozilla/dxr/commit/fe3765b0819739e4e64032297c885ec27dc23fa6) That gets us down to 108 minutes to index moz-central (after building). So we're in business again (or "after all").
 * [Tolerate warnings that aren't the result of a command-line -W option.](https://github.com/mozilla/dxr/commit/85e4889d7a0927dc56088c6ddb1f3d94bee3e307)

## 2015-01-26
* Advised Stephen Donner on Python linters.
* Cleaned up pyelasticsearch's PyPI page.
* Chased Pygments hang. [Fixed it.](https://bugzilla.mozilla.org/show_bug.cgi?id=1124220) We can now index moz-central without hanging when we stage DXR-elasticsearch.

## 2015-01-23
* Release pyelasticsearch 1.0.
 * Support modern versions of ES.
 * Fix broken Python 3.x support.
 * Go 15x faster (pushed up all the optimizations I did for DXR).
 * [Lots more](http://pyelasticsearch.readthedocs.org/en/latest/changelog/#v1-0-2015-01-23)
* Release peep 2.1.2, with a cosmetic error message fix.
* Upgrade DXR to peep 2.1.2.

## Weekly Highlights
* Made DXR ES indexing itself 3.25x faster and ES communication 15x faster.
* Update pyelasticsearch to work with ES 1.0 and greater. Drop support for ES<1.0. Fix all failing tests. Update and redesign some routines.
* Run a single-process indexing job to dodge futures hanging bug or uncover whatever exception is causing jobs to hang intermittently. [Turns out it's a pygments bug.](https://bugzilla.mozilla.org/show_bug.cgi?id=1124220#c2)

## 2015-01-22
* Finish porting pyelasticsearch to new transport layer.
* Write pro/con list of ES clients for documentation.
* Update pyelasticsearch to work with ES 1.0 and greater. Drop support for ES<1.0. Fix all failing tests. Update and redesign some routines.

## 2015-01-21
* Run a single-process indexing job to dodge futures hanging bug or uncover whatever exception is causing jobs to hang intermittently. [Turns out it's a pygments bug.](https://bugzilla.mozilla.org/show_bug.cgi?id=1124220#c2)
* Port pyelasticsearch to a transport that's 15x faster (rather than just hacked up locally) so we can stage ES branch.
* Papercuts with Doug

## 2015-01-20
* Planned for papercuts meeting.
* Worked on [further optimizing ES indexing](https://bugzilla.mozilla.org/show_bug.cgi?id=1122685#c4).
* Victory! Indexing now takes 18 minutes, not 41 hours. We can stage the ES branch.

## 2015-01-16
* [Chased DXR indexing slowness](https://bugzilla.mozilla.org/show_bug.cgi?id=1122685). Pushed [a 3.25x speedup](https://github.com/mozilla/dxr/commit/ab3f5d659f6750b48f7c7d35e8695ec30c9a4f31).

## Weekly Highlights
### Peep
* Sugardough now uses peep (2.1) by default.
* Diagnosed a [peep bug](https://github.com/erikrose/peep/issues/70) about support for pip args in requirements file lines.
* Released peep 2.1.1, fixing GitHub archive-based installs for things like funfactory.
* [Helped Elmo get through some difficulties in their migration to peep.](https://bugzilla.mozilla.org/show_bug.cgi?id=958077#c30)
* Also, Air Mozilla now uses peep. This removes a vendor lib with 1200 files.
* Reviewed [Socorro update to peep 2.1.1](https://github.com/mozilla/socorro/pull/2573).

### DXR
* Gave [enabled-filters-only](https://github.com/mozilla/dxr/pull/373) another round of review and laid a big refactoring of my own on top of it. Merged at last!!!
* Chased down the cause of the macro test failures from the clang plugin. Built moz-central under my revised clang plugin. No more bad extents! This is huge. Merged revisions down to es branch.
* We could now stage ES! (Though I think I'll do some optimizing first so it doesn't take 41 hours to build moz-central.)
* Reconsidered DXR's onboarding process.
* Eval'd internship candidates.
* Reviewed upcoming attractions:
 * Another round of review for [image previews](https://github.com/mozilla/dxr/pull/370/files)
 * Another round of review for [help menu](https://github.com/mozilla/dxr/pull/379)
* Help espressive and Vedad start collaborating on the JS tests. Pushed Vedad's work to a mozilla-repo branch after rebasing it from master to es.
* DXR is now on HTTPS (fubar).

## 2015-01-16
* Built moz-central under my revised clang plugin. No more bad extents! Merged revisions down to es branch.
* We could now stage ES! (Though I think I'll do some optimizing first so it doesn't take 41 hours to build moz-central.)

## 2015-01-15
* Released peep 2.1.1, fixing GitHub archive-based installs for things like funfactory.
* [Helped Elmo get through some difficulties in their migration to peep.](https://bugzilla.mozilla.org/show_bug.cgi?id=958077#c30)
* Also, Air Mozilla now uses peep. This removes a vendor lib with 1200 files.
* Reviewed [Socorro update to peep 2.1.1](https://github.com/mozilla/socorro/pull/2573).
* Fixed all DXR macro test failures! All tests pass!

## 2015-01-14
* Helped anmolj with his "easy" bug.
* Reconsidered DXR's onboarding process.
* Eval'd internship candidates.
* Diagnosed a [peep bug](https://github.com/erikrose/peep/issues/70).
* Chased another peep bug: it not upgrading GitHub-derived zips.

## 2015-01-13
* Gave [enabled-filters-only](https://github.com/mozilla/dxr/pull/373) another round of review and laid a big refactoring of my own on top of it. Merged at last!!!
* Chased down the cause of the macro test failures. Tomorrow, I attempt a fix!

## 2015-01-12
* Meetings
* Help espressive and Vedad start collaborating on the JS tests. Pushed Vedad's work to a mozilla-repo branch after rebasing it from master to es.
* Continue chasing last failures in clang compiler plugin location-handling revision.

## 2015-01-09
* Review [filter-filtering PR](https://github.com/mozilla/dxr/pull/373).
* Tried to review the end-of-search whitespace PR, but noticed infinite scroll is broken on es branch. [Filed that and sicced Schalk on it.](https://bugzilla.mozilla.org/show_bug.cgi?id=1119862)
* Another round of review for [image previews](https://github.com/mozilla/dxr/pull/370/files)
* Another round of review for [help menu](https://github.com/mozilla/dxr/pull/379)
* Chased last failures in clang compiler plugin location-handling revision.

## 2015-01-08
* Sugardough now uses peep (2.1) by default.
* Chased menu test failures on the way to ES branch staging. Got from 10 failing tests down to 4.
* Fixed macro-ref menus. Down to 3 failing tests!
* DXR is now on HTTPS (fubar).

## Weekly Highlights
* Release [peep 2.1](https://pypi.python.org/pypi/peep/), with pip 6.x support and better error reporting.
* Filed 2015 Q1 goals.
* Agreed with willkg on a security-preserving PR review policy for peep: he and others can do initial reviews, and I'll be second-tier, giving it a final okay to merge.
* Internship candidate decisions
* Merged patches:
 * [clang 3.5 fixes](https://github.com/mozilla/dxr/pull/381/)
 * [nav panel width capping](https://github.com/mozilla/dxr/pull/378)
* Chased untenably slow moz-central indexing cause by incorrect extent emission by the clang compiler plugin. That thing never made sense to me. Heavily revised it to make sense (say, to not traverse into macros haphazardly), which should correct the backward extents. Currently chasing a few last test failures. Then I'll try it on moz-central again. This is the last blocker to staging the es branch.

## 2015-01-07
* Release [peep 2.1](https://pypi.python.org/pypi/peep/), with pip 6.x support.
* Make [plans for peep's Travis to run all tox combinations](https://github.com/erikrose/peep/issues/67#issuecomment-69051433).

## 2015-01-06
* Got the clang compiler plugin down to 10 test failures.

## 2015-01-05
* Filed [bug on location bar text retractions](https://bugzilla.mozilla.org/show_bug.cgi?id=1117801).
* Filed 2015 Q1 goals.
* Agreed with willkg on a security-preserving PR review policy for peep: he and others can do initial reviews, and I'll be second-tier, giving it a final okay to merge.
* Internship stuff
* Reviewed [clang 3.5 fixes](https://github.com/mozilla/dxr/pull/381/).

## 2015-01-02
* Merge [nav panel width capping](https://github.com/mozilla/dxr/pull/378).
* Review mkelly's DXR help button.
* Finish first pass at revising location boundaries in compiler plugin. Started at 56 test failures. Now at 37 and falling. [Ed: 24!] When we get to 0, I hope we will no longer have extents where the end comes before the beginning when building Firefox.

## 2015-01-01
* Nearly finish revision of clang compiler plugin to not burrow into macros for reasons I don't see.

## 2014-12-20
* Caught up on expenses.

## Weekly Highlights
* Did cost estimates for DXR on AWS.
* Merge "kind" KeyError patch, which enables us to not crash when indexing moz-central.
* Lots of intern interviews and such
* Demoted bad extents to a warning from an exception so at least we don't crash when indexing.
* Chased indexing slowness. Found it in the bad extents we're emitting.
* Started redoing the row/column port of the compiler plugin.
* Got pyelasticsearch moved to a GitHub org so I can deputize people. Deputized willkg.
* Lots of reviews
* [Weigh in on elmo deployment.](https://bugzilla.mozilla.org/show_bug.cgi?id=958077#c21)
* Reviewed willkg's better peep error reporting.

## 2014-12-18
* Hypothesized that slowness could be due to outrageously log errant extents emitted by the clang compiler plugin. Tested this. Found that many outrageously long ranges are indeed being emitted. Let's go back to the old byte-offset-based code and try porting again, now armed with the definitons of clang's "presumed", "expansion", and "spelling" locations.
* Started redoing the port of the compiler plugin.
* Got pyelasticsearch moved to a GitHub org so I can deputize people. Deputized willkg.

## 2014-12-17
* Review [multi-language Filters menu filtering patch](https://github.com/mozilla/dxr/pull/373/).
* Interview interns.
* [Weigh in on elmo deployment.](https://bugzilla.mozilla.org/show_bug.cgi?id=958077#c21)
* Merged ability to skip redoing the build in a DXR run.
* Tried to get through a moz-central run again, this time with "kind" key fixes and tolerance of bad extents in the deprecated span_to_lines(). Maybe I need to use the fast version of pyelasticsearch.
* Seems to get through but is impractically slow (14 days). I can think of 4 sources of slowness:
 * Communicating with ES  -- This is known to be a thing. Got it using elasticsearch-py again. We'll see if this gets it past 2 workers done.
 * ES itself on the VM  -- Relocated to the host to eliminate that.
 * Some weird futures holdup
 * Raw Python computation

## 2014-12-16
* Merge "kind" KeyError patch.
* Fix calendars and mail.

## 2014-12-15
* Demoted bad extents to a warning from an exception.
* Interviewed an internship candidate.
* Migrated to new mail and calendar.
* Chased indexing slowness.
* Reviewed "kind" KeyError patch.

## 2014-12-12
* Did cost estimates for DXR on AWS.
* [Decided to replace DXR context menus with HTML 5 ones.](https://bugzilla.mozilla.org/show_bug.cgi?id=1098649)
* Drilled a bit into how much releng can help us with DXR indexing.
* Started reviewing [Robin's patch](https://github.com/mozilla/dxr/pull/369/files).

## Weekly Highlights
* Did high-level 2015 roadmap for DXR:
* Ticket-gardened. The [MXR retirement ticket](https://bugzilla.mozilla.org/show_bug.cgi?id=1097091) is now pretty solid.
* Went through the whole intern application queue and picked out the ones I want to talk to.
* Porting direct searchers to ES.
* Lay out some front-end things for Schalk for Q1.

## 2014-12-10
* Did high-level 2015 roadmap for DXR:
 * Make MXR retireable.
 * Support more languages for structural search.
 * Index trees independently and in parallel, meaning 1 broken build doesn't scuttle the other trees.
* Ticket-gardened. The [MXR retirement ticket](https://bugzilla.mozilla.org/show_bug.cgi?id=1097091) is now pretty solid.
* [Moved the "search within" design forward in response to a user report.](https://bugzilla.mozilla.org/show_bug.cgi?id=1098649)
* Caught up on intern evals.
* Went through the whole intern application queue and picked out the ones I want to talk to.

## 2014-12-09
* Finish porting direct searchers to ES.
* Review [mythmon's peep caching patch](https://github.com/erikrose/peep/pull/61).
* Lay out some front-end things for Schalk for Q1:
 1. Test harness (https://bugzilla.mozilla.org/show_bug.cgi?id=937568)
 2. A revised Filter menu to accomodate multi-language support (needs design)
 3. Turning the nav pane into a popup menu
 4. The Search Within thing we never got around to (https://wiki.mozilla.org/DXR_UI_Refresh#Search_Within)
 5. Autocompletion of search terms. In general, I think we could do wondrous things with as-you-type interactivity in the query field.

## 2014-12-08
* Start porting direct searchers to ES.

## During work week
* Sprint with nrc on Rust support for DXR. Got a search working. He couldn't tell whether the problem was in the input-into-ES or the filter-from-ES phase.
* Finish and release peep 2.0. Add tox harness against the cross-product of pip and Python versions.
* Talked to hwine about moving DXR builds back over to releng. He's onboard. As a bonus, he gets his trees indexed.
* Talked with Clint. I'm headed in the right direction with the result mixing/bubbling.
* Nathan Freud thinks I should use Reflect.parse because it'll always keeps up with FF. Then I can write my own analysis stuff.
* Finished test harness for peep 2.0. Next, tox.

## 2014-11-25
* Merge [pelmers](https://github.com/mozilla/dxr/pull/360) and [rricard](https://github.com/mozilla/dxr/pull/366/)'s PRs.
* Found more DXR internship interviewers.
* Got peep 2.0 to the point where it installs things.

## 2014-11-24
* Pare down pip download routines to the kernel needed for peep.
* Strategize about cross-version pip compatibility: what we can import, what can be conditional, and what we have to copy.

## 2014-11-21
* DXR intern interview
* Rewrote much of peep.

## 2014-11-19
* [Fix crashing buglink plugin.](https://github.com/mozilla/dxr/commit/87c65ee99a0193b39cdf9755bf1845647eab12f4) Add some more tools to the global test harness.
* Help Jamon get the ES branch's tests passing on Docker. (Needed the right JS plugin version for his ES.)
* Push chunking of ES bulk requests so ES doesn't time out during indexing.

## 2014-11-10
* Have another try at building moz-central on the ES branch. (Update to moz-central tip. Confirmed built fine without DXR/clang.) Got through a build by applying https://bugzilla.mozilla.org/attachment.cgi?id=8391668&action=edit (at least a little of it, which may not even do anything) and using a Debian version of libvpx, a la https://bugzilla.mozilla.org/show_bug.cgi?id=982693#c6. Looks like I have the refresh time and such well tuned. Spent 3 seconds total doing Lucene segment merges for 14M documents. Also on the upside, the ES index, 2 thirds done, is 4.4G, so it'll end up pretty small. The generated HTML is 5.6GB, also 2 thirds done. So we're looking at around 15GB complete. I had guesstimated 22GB at one point, so…pretty good. And when we move the data necessary to realtime-render the markup into ES, it'll shrink, because we won't have to store the markup: just the tigher source data.
* Polish presentation for PyCon Argentina.

## 2014-11-07
* [Exorcise the last of file-based offsets.](https://bugzilla.mozilla.org/show_bug.cgi?id=1089813), which should solve crashes while indexing the BSD userland source.
* Try building mozilla-central on the ES branch.

## 2014-11-06
* Polish up base and derived searches.

## 2014-11-05
* Prepared for Argentina trip.
* Fix the test that was spuriously reporting that CSV loading was broken.
* [Make "bases" and "derived" searches work.](https://github.com/mozilla/dxr/commit/6b5b9a73565963721948ad13e731afcc5da6348c) That's the last of the needles!

## 2014-11-04
* Reviewed and merged basic Python plugin. DXR is now officially multi-language!
* Played with configobj as solution to config system refactoring. Came up with [some syntax sketches](https://bugzilla.mozilla.org/show_bug.cgi?id=959728#c11).
* Found a [possible interrim solution](https://github.com/mozilla/dxr/pull/336#issuecomment-61724326) for Docker on Travis.
* [Take C++'s implicit upcasting into account for "callers" searches.](https://github.com/mozilla/dxr/commit/c11239edb12a1e3f2017e50168f02b7f1682a81e)

## 2014-11-03
* Got the quotes for Poetic APIs translated into Spanish. Thanks, Ricky!
* Jammed with Luke and John about powering an automated checked from the same data as will populate MDN's browser compatibility tables. Put enough stuff in the model to extend a Parsimonious grammar to recognize and a visitor to tag (with various supporting browser versions) whatever you're checking.
* Reviewed basic Python plugin for DXR.
* [Make "override" searches take indirect inheritance into account.](https://github.com/mozilla/dxr/commit/9ac6f1cb4a66f2ca086716c906d8e6dc1a01c7ed)
* Make Config no longer dependent on filesystem objects.
* Fix config bug wherein specifying `*` for `enabled_plugins` or `disabled_plugins` wouldn't take all the plugins into account.

## 2014-10-31
* [Make "overridden" needles take indirect inheritance into account.](https://github.com/mozilla/dxr/commit/e2bffb1104224c4ff67d0c84b2e2263d1ddb24ef)
* Start adding deeper inheritance support for "override" needles.

## 2014-10-30
* Make overridden searches work, modulo indirect inheritance.

## Weekly Highlights
* https://wiki.mozilla.org/DXR_Intern_Job_Description
* Got some level of facility with the clang C++ API. After a lot of digging and some asking, it doesn't look like you can efficiently walk from a method down to its overrides.
* Refactored CSV-processing machinery to support a more generic whole-program pass. Wrote the whole-program pass for "overridden" needles.
* [Make member searches work.](https://github.com/mozilla/dxr/commit/f89d8346578fc9b0044f4496a4a5181ef5370441)
 * As a bonus, fix some old bugs. "member" searches for a class no longer find the class: only its actual members. "member" searches also now find class-scoped typedefs.
* Stop processing scopes into a special data structure. It wasn't necessary, and the code is simpler without it.
* Delete last traces of call graph, which it doesn't look like we'll need.
* Overrides searches work.
* Met with Fubar to sketch out the next year.
 * Soon, we'll have independent tree-building (and parallel!). If Jenkins is just a matter of spinning up a jar, that'd be easier than stitching a bunch of shell scripts and cron jobs together.
   * Fubar will try Jenkins. He'll try getting it building things on stage, and we'll see if that works and whether it seems like it'll be nightmare to maintain.
 * LLVM 3.5?
   * Will try on staging. He's found a decent-looking tarball targeted at Fedora 20 that looks pretty similar to the tarball we're currently using.
 * Future plans
   * We'll re-up the warranty on the build box and disk array for one year. In the next year, we'll get a tree or more building on releng's infra as a trial. (We'll have their build scripts auto-update DXR, but, if they're running an older version, it should be fine. At worst, analysis is buggier or it ends up writing fruitlessly to an index of an old format version.) We'll secure access to ES either with networks or by layering on basic auth somehow (plugin or proxy). (A lot of releng builds are in SCL3, where it's a non-issue. Some are on Amazon spot instances, but we have a virtual private circuit to those, so the network security thing might suffice.) We should think about where the ES cluster sits with relation to the releng boxes. Indexing a tree like mozilla-central could be >=20GB of traffic, which might be expensive to move from Amazon.
* Call searches work, except for inheritance.
* Caller searches work.
* Remove called-by filter. It's stupid and useless.
* Help rhelmer debug failure to analyzer certain files in the FreeBSD kernel.
* Spun up new_one, who wants to apply for the DXR internship.


## The Week Before That

* [Fixed bad folder links in folder listings.](https://github.com/mozilla/dxr/commit/969c97a5ec6e2d5604928650dde5b7fec56d59bf)
* [Got type-decl, function-decl, and var-decl searches working.](https://bugzilla.mozilla.org/show_bug.cgi?id=1087465)
* [Make macro and macro-ref searches work.](https://github.com/mozilla/dxr/commit/7e6a15ca766724eeacd7c13a2c3f09dbdeae6e9b)
* Chase extent-less macro ref CSV lines all over the codebase and all over history. Turns out they were no-ops on master. They blow up our stuff. Made them not blow up our stuff anymore. That means all the macro tests now pass.
* [Make warning and warning-opt searches work.](https://github.com/mozilla/dxr/commit/0940c8f883328e95dc72163f100a9b3cb7ae6791)
 * Refactor to create _NameFilter, a single-value filter for needles without qualnames. _SymbolFilter becomes _QualifiedNameFilter. Some symbols, like macros, don't have qualnames [that are meaningfully different from regular names], after all.
* [Make namespace and namespace-alias searches (and their ref searches) work.](https://github.com/mozilla/dxr/commit/ec8513a7e988352a9964060f6bba4d4fbc46cd07)
* Merged several pulls into production, many from rhelmer
 * [No longer surprisingly linking full page widths for search results, so you can actually click in whitespace to defocus the search field](https://github.com/mozilla/dxr/pull/355)
 * [Fix broken highlighting in Chrome.](https://github.com/mozilla/dxr/pull/354)
 * [Don't show context menus when clicking in whitespace after EOL.](https://github.com/mozilla/dxr/pull/353)
 * [Jeff's doc fixes](https://github.com/mozilla/dxr/pull/356)
* Helped rhelmer troubleshoot his CSV max field length overflow. Turned out to be a pathologcal 200K array-bounds expression in a type.
* Looked at the clang-analysis framework. We could switch over to or add that and get a lot of deeper analysis work for free.
* [Inspired some Socorro docs](https://twitter.com/roberthelmer/status/524294198648791041) with the DXR docs.
* [Make var and var-ref searches work.](https://github.com/mozilla/dxr/commit/8e80fd54578a46075d870f0f6e53bab4f7068478)
* [Make type and type-ref searches work.](https://github.com/mozilla/dxr/commit/d57fa71fe0ab508ff6e3e1e534e9cafe7fc872e6)
* [Make function-ref searches work. Emit qualnames for most references in the compiler plugin, saving a lot of post-processing work.](https://github.com/mozilla/dxr/commit/4b5d580b2632073b03ad88f79671f4ebd0a82ca5)
* [Make function searching work: case sensitive/insensitive, qualnames, highlighting, everything.](https://github.com/mozilla/dxr/commit/6fee80c9e79f585ae9d657702bb945919c463a6f)
* Helped rhelmer spin up on DXR.
* Advised Luke about static analysis with regard to his browser-compat-as-a-service project.

## 2014-10-29
* https://wiki.mozilla.org/DXR_Intern_Job_Description
* Improve tracebacks for farmed-out tasks so multiprocessor stuff is easier to debug. Make it possible to use pdb in "farmed out" tasks.
* Emit "overridden" needles, except that they point to declarations rather than definition at the moment.

## 2014-10-28
* I don't think there's a way of walking down inheritance trees in clang. Started designing a second pass in Python and figuring out what data structures to build for overridden and derived/bases queries.
* Got the whole-program pass needed for "overridden" needles to a should-work state.
* Refactored CSV-processing machinery to support a more generic whole-program pass.

## 2014-10-27
* Remove some failing unit tests, kill some dead code, and unskip several tests whose functionality is now implemented.
* [Make member searches work.](https://github.com/mozilla/dxr/commit/f89d8346578fc9b0044f4496a4a5181ef5370441)
 * As a bonus, fix some old bugs. "member" searches for a class no longer find the class: just its members. "member" searches now find class-scoped typedefs.
 * Stop processing scopes into a special data structure. It wasn't necessary, and the code is simpler without it.
* Delete last traces of call graph, which it doesn't look like we'll need.
* Try to get compiler plugin to spit out methods that override the one we're currently looking at. No luck yet; it will only go up the tree, not down it.

## 2014-10-24
* Worked on overrides needles.
* Thought about how to make CSV loading efficient.
* Hoped we don't need a global scratchpad for "overridden" needles. Maybe we can further hack the compiler plugin to go find overrides of base methods when we encounter the base methods.
* Meeting with Fubar
 * Soon, we'll have independent tree-building (and parallel!). If Jenkins is just a matter of spinning up a jar, that'd be easier than stitching a bunch of shell scripts and cron jobs together.
   * Fubar will try Jenkins. He'll try getting it building things on stage, and we'll see if that works and whether it seems like it'll be nightmare to maintain.
 * LLVM 3.5?
   * Will try on staging. He's found a decent-looking tarball targeted at Fedora 20 that looks pretty similar to the tarball we're currently using.
 * Future plans
   * We'll re-up the warranty on the build box and disk array for one year. In the next year, we'll get a tree or more building on releng's infra as a trial. (We'll have their build scripts auto-update DXR, but, if they're running an older version, it should be fine. At worst, analysis is buggier or it ends up writing fruitlessly to an index of an old format version.) We'll secure access to ES either with networks or by layering on basic auth somehow (plugin or proxy). (A lot of releng builds are in SCL3, where it's a non-issue. Some are on Amazon spot instances, but we have a virtual private circuit to those, so the network security thing might suffice.) We should think about where the ES cluster sits with relation to the releng boxes. Indexing a tree like mozilla-central could be >=20GB of traffic, which might be expensive to move from Amazon.

## 2014-10-23
* Add call needles except for inheritance. Make "callers:" searches work. Fix bug 930911. Fix bug 1082102.
 * Modify compiler plugin to emit everything we need. No more concrete call graph needed on the Python side.
 * Remove called-by filter. It's stupid and useless.
 * "callers:" queries now find actual callsites, not just the functions containing callsites!
* Help rhelmer debug failure to analyzer certain files in the FreeBSD kernel.

## 2014-10-22
* Woo, Elmo is now using peep! No more vendor libraries.
* [Fixed bad folder links in folder listings.](https://github.com/mozilla/dxr/commit/969c97a5ec6e2d5604928650dde5b7fec56d59bf)
* [Got type-decl, function-decl, and var-decl searches working.](https://bugzilla.mozilla.org/show_bug.cgi?id=1087465)
* Remove some redundant tests, and refactor duplication out of needle building.
* Start on call needles.

## 2014-10-21
* [Make macro and macro-ref searches work.](https://github.com/mozilla/dxr/commit/7e6a15ca766724eeacd7c13a2c3f09dbdeae6e9b)
* Chase extent-less macro ref CSV lines all over the codebase and all over history. Turns out they were no-ops on master. They blow up our stuff. Made them not blow up our stuff anymore. That means all the macro tests now pass.

## 2014-10-20
* [Make warning and warning-opt searches work.](https://github.com/mozilla/dxr/commit/0940c8f883328e95dc72163f100a9b3cb7ae6791)
 * Refactor to create _NameFilter, a single-value filter for needles without qualnames. _SymbolFilter becomes _QualifiedNameFilter. Some symbols, like macros, don't have qualnames [that are meaningfully different from regular names], after all.
 * Make WarningFilter and WarningOptFilter _NameFilters, along with MacroFilter and MacroRefFilter so I don't forget later.
 * Unskip warnings tests. Amend expected strings. We no longer (at least for now) support wildcard searches in every little filter. That's part of why SQLite-based DXR was so slow.
* [Make namespace and namespace-alias searches (and their ref searches) work.](https://github.com/mozilla/dxr/commit/ec8513a7e988352a9964060f6bba4d4fbc46cd07)
* Merged some pulls:
 * [No longer surprisingly linking full page widths for search results, so you can actually click in whitespace to defocus the search field](https://github.com/mozilla/dxr/pull/355)
 * [Fix broken highlighting in Chrome.](https://github.com/mozilla/dxr/pull/354)
 * [Don't show context menus when clicking in whitespace after EOL.](https://github.com/mozilla/dxr/pull/353)
 * [Jeff's doc fixes](https://github.com/mozilla/dxr/pull/356)
* Helped rhelmer troubleshoot his CSV max field length overflow. Turned out to be a pathologcal 200K array-bounds expression in a type.
* Looked at the clang-analysis framework. We could switch over to or add that and get a lot of deeper analysis work for free.
* [Inspired some Socorro docs](https://twitter.com/roberthelmer/status/524294198648791041) with the DXR docs.

## 2014-10-17
* [Make var and var-ref searches work.](https://github.com/mozilla/dxr/commit/8e80fd54578a46075d870f0f6e53bab4f7068478)
* [Make type and type-ref searches work.](https://github.com/mozilla/dxr/commit/d57fa71fe0ab508ff6e3e1e534e9cafe7fc872e6)
* Unify needle-naming conventions.
* [Make function-ref searches work. Emit qualnames for most references in the compiler plugin, saving a lot of post-processing work.](https://github.com/mozilla/dxr/commit/4b5d580b2632073b03ad88f79671f4ebd0a82ca5)
* [Make function searching work: case sensitive/insensitive, qualnames, highlighting, everything.](https://github.com/mozilla/dxr/commit/6fee80c9e79f585ae9d657702bb945919c463a6f)
* [Report the correct exception when something fails during indexing before the index is created.](https://github.com/mozilla/dxr/commit/5a18478a838445f66def5f3a353986d3f6b9629e)

## 2014-10-16
* Helped rhelmer spin up on DXR. Merged several JS patches from him.

## 2014-10-15
* Advised Luke about static analysis.
* Simplify clang plugin's needle emission. Redesign it to be clearer, smaller, and support additional more than one piece of data on a needle, like a name and a qualname.
* Delete some dead code, and organize clang needle code better.

## Highlights
* Write [test harness for contextual menus](ed513f4e99401cff8351d4c2cd8661f68dd3ffdf).
* Fix menus for declarations of structs, classes, enums, functions, etc. Fix an Extent-construction mess-up having to do with definition locations.
* Add tests for all remaining menu types. [Bug 1082099](https://bugzilla.mozilla.org/show_bug.cgi?id=1082099) is done!
* Make all the other menus work.
 * Add Jump To Declaration to all ref menus.
* Upgrade Vagrant VM to clang and LLVM 3.5.
* Teach compiler plugin to output qualified names of reference targets. This should save us making a whole SQLite lookaside buffer during indexing.
* Add *.pyc deletion to makefile so switching branches doesn't result in ImportErrors.
* Do a big, ugly merge of master into es to solve some conflicts before I completely forget what the right answers were. Pick up Google Analytics support, linked line numbers, and a few other things.
* Move clang-related tests into clang plugin.
* Remove trilite steps from the provisioning script.
* Revise deployment docs now that trilite's been replaced with ES. Write a section about configuring ES.

## 2014-10-14
* Write [test harness for contextual menus](ed513f4e99401cff8351d4c2cd8661f68dd3ffdf).
* Fix macro menu.
* Fix menus for declarations of structs, classes, enums, functions, etc. Fix an Extent-construction mess-up having to do with definition locations.
* Add tests for all remaining menu types. [Bug 1082099](https://bugzilla.mozilla.org/show_bug.cgi?id=1082099) is done!

## 2014-10-13
* Pick away at remaining clang work.
 * Add menus to function refs.
 * Add Jump To Declaration to all ref menus.
 * Get all other menus, with refs, to a might-work state.
 * Get include menus working.

## 2014-10-10
* Upgrade Vagrant VM to clang and LLVM 3.5.
* Teach compiler plugin to output qualified names of reference targets. This should save us making a whole SQLite lookaside buffer during indexing.

## 2014-10-09
* Make function and variable menus build without crashing.
* Fix broken links in browse view.
* Merge Clement's empty-tree build fix to master.
* Add mappings for clang needles.
* Add *.pyc deletion to makefile so switching branches doesn't result in ImportErrors.
* Delete LD_LIBRARY_PATH sets.

## 2014-10-08
* Do a big, ugly merge of master into es to solve some conflicts before I completely forget what the right answers were. Pick up Google Analytics support, linked line numbers, and a few other things.
* Move clang-related tests into clang plugin.
* Standardize executable names in tests so they get gitignored properly.
* Fixed the trusty64 box on Jenkins (no more Juju), knocking 5 minutes off tests.
* Remove trilite steps from the provisioning script.
* Revise deployment docs now that trilite's been replaced with ES. Write a section about configuring ES.

## Weekly Highlights
* Cleaned up module structure to make clang plugin work comprehensible.
* Peep work: start of a test suite, partial-line comments, pip wheel bug workaround
* Landed direct search. Chased and stubbed away clang plugin failures so we could merge direct search without the tests going red. (Clang is no longer a no-op, since we fixed the bug keeping CSV files from being found.)
* Write up Q3 and Q4 goals.
* Work on finishing clang plugin.

## 2014-10-07
* Made decision on [peep wheel patch](https://github.com/erikrose/peep/pull/53).

## 2014-10-06
* Reviewed, polished, and merged peep patches.
* Wrote the beginnings of a peep test suite.

## 2014-10-03
* Finish module reorg. I apparently don't understand the Python import process as well as I thought.

## 2014-10-02
* Continue module reorg.
* Merged direct search.
* Chased clang plugin failures around so we could do the merge without tests going red.

## 2014-10-01
* Begin major reorg of DXR modules so my brain can operate while working on the clang plugin.

## Weekly Highlights

## 2014-09-30
* Write up accomplishments in support of Q3 goals.
* Write [Q4 DXR goals](https://wiki.mozilla.org/Platform/2014-Q4-Goals#DXR).
* Fix clang filter names to match prod.
* Fix @negation of Nones.
* Start organizing submodules of clang plugin.

## 2014-09-29
* [Port direct search to ES.](https://github.com/mozilla/dxr/pull/345)
* Helped troubleshoot [Firefox external-link bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1017595).
* Spun up new contrib: Anmol.
* Reviewed [clang needle test fixes](https://github.com/mozilla/dxr/pull/343). Refactored them and the code they test to be clearer and consistent.
* Reviewed and merged [removal of trilite](https://github.com/mozilla/dxr/pull/342).
* Review and merge [Google Analytics support](https://github.com/mozilla/dxr/pull/332).
* Review, fix up, and merge [linking of line numbers in search results](https://github.com/mozilla/dxr/pull/344).

## 2014-09-26
* Chased broken refs implementation in clang plugin.
* Talked with Marcell. Found out there's more to do on the clang plugin:
 * function_menu is supposed to only create menus for functions. Big surprise. Don't pass self.condensed['ref'] items in there.
 * Instead, handle refs separately, passing them the self.condensed['ref'] items along with a handle to some kind of lookup table  (SQL or RAM) so they can map their targets (by filename and Position) to target qualname. We'll need to build that lookup table somewhere like post_build().
* Delete a bunch of SQLy dead code: 3 modules and a routine.
* Merge fix for Vagrant allocating the wrong amount of RAM to the VM.

## 2014-09-25
* Reported on DXR's PII.
* Implemented simple highlighting for exact-match stored-extent filters.
* Shifted clang compiler plugin to 0-based indices so we can use them as Python slices.

## Highlights
* Taught regex parser to understand char classes.
* Finished regex substring tree extractor (previously trigrammer).
* Implemented translation of DXR regexes to Python and JS.
* Wrote path, ext, and regex filters, fully trigram-accelerated.
* Discovered that fewer shards is faster, as are fewer segments. Lowered shard count and increased refresh interval in response.
* Released Parsimonious 0.6, which adds support for the `unwrapped_exceptions` DXR needed to report bad regexes to the user.
* Advising and such
 * Encouraged gps's leanings toward peep for deploying the hg servers.
 * Helped jamon find something to do.
 * Helped Naveen with a changes-not-taking-effect problem.
 * Helped Sritanu with Guest Additions and network interface binding.
 * Advised Vedad on JS tests. Reviewed some of his pre-PR work.
 * Spun up new contrib gvenkat. Reviewed [his Google Analytics patch](https://github.com/mozilla/dxr/pull/332).
 * Pointed SUMO to npm-lockdown.
 * Give a little sermon on asserts in #webdev.
* Fix FILE-domain search result machinery. All of test_basic passes except test_structural_and, which awaits a working `function:` filter.
* Submitted PyCon proposals.
* [Address merging of FILE and LINE mappings](https://github.com/mozilla/dxr/pull/331), one of the last ES blockers.
* Arrange PyCon Argentina travel.
* Drop the Jinja bytecode cache; it was causing test_strings to fail. Benchmarks showed it didn't make any difference.
* Reviewed, tweaked, and merged [update to Ubuntu 14.04 for the Vagrant box](https://github.com/mozilla/dxr/pull/326).
* Skip the tests whose functionality we haven't implemented yet, and fix a few broken ones. Now the ES tree is green, and we can see what we're doing.
* Bump Vagrant RAM to 1GB so contribs are no longer terrorized by the OOM killer when building.
* In the query machinery, tolerate queries that don't end up filtering anything. (ES would complain before.)
* Totally rewrite search controller (or view, for Django-ites). No more incomprehensible spaghetti!
* We now have a publishable, reasonable REST API for searching, triggered by an Accept header of application/json. No more format= querystring param. Bad queries return a 400 so you can detect that easily.
* Redesign error reporting machinery. Show error messages for regexes that are malformed or unable to be accelerated.
* Have indexer actually pay attention to file-scoped needles from plugins.
* Design ES-ified direct search.
* Discuss dockerization of DXR and config system redo.
* Chase down latent bugs in clang plugin. Got first end-to-end structural query working.

## 2014-09-24
* Chase down latent bugs in clang plugin.
* Release parsimonious 0.6.1.

## 2014-09-23
* Design ES-ified direct search.
* Discuss dockerization of DXR and config system redo.
* Merge search controller rewrite.

## 2014-09-22
* Give a little sermon on asserts in #webdev.
* Spin up a contrib on https://bugzilla.mozilla.org/show_bug.cgi?id=1049111.
* Pointed SUMO to npm-lockdown.
* Have indexer actually pay attention to file-scoped needles from plugins.
* Implement ext: filter.

## 2014-09-19
* Totally rewrite search controller (or view, for Django-ites). No more incomprehensible spaghetti!
* We now have a publishable, reasonable REST API for searching, triggered by an Accept header of application/json. No more format= querystring param. Bad queries return a 400 so you can detect that easily.
* Show error messages for regexes that are malformed or unable to be accelerated.
* In the query machinery, tolerate queries that don't end up filtering anything. (ES would complain before.)
* Fix bugs on error page wherein (1) part of the content would be hidden behind the search panel and (2) you couldn't do searches from them. (All the attrs of the div tag are necessary.)
* Catch the right exception in test_build_failure. All unskipped tests now pass!

## 2014-09-18
* Fix crash when indexing zero-length files. This brings failing unskipped tests down to 2.
* Remove the filter_langage and directory_index config directives, which are obsoleted by the new plugin architecture and request-time folder rendering, respectively.
* Bump Vagrant RAM to 1GB so contribs are no longer terrorized by the OOM killer when building.
* Work on refactoring search view so we can nudge the user about bad query terms.

## 2014-09-17
* Drop the Jinja bytecode cache; it was causing test_strings to fail. Benchmarks showed it didn't make any difference.
* Finish RegexFilter.
* Skip the tests whose functionality we haven't implemented yet. This brings failures down to 3 so we can see what we're doing.

## 2014-09-16
* Reviewed, tweaked, and merged [update to Ubuntu 14.04 for the Vagrant box](https://github.com/mozilla/dxr/pull/326).
* Merged master into es branch. We hadn't done that in a long time. Got the OS upgrade and lots of features and fixes.
* Spun up new contrib gvenkat. Reviewed [his Google Analytics patch](https://github.com/mozilla/dxr/pull/332).
* [Teach TextFilter how to punt on terms shorter than 3 chars](https://github.com/mozilla/dxr/commit/ab8067145cca9fc1eedf8aed5d2a49da4bc6411b).
* Write RegexFilter.
* Chase Jinja bytecode cache bug triggered by test_strings.

## 2014-09-15
* [Address merging of FILE and LINE mappings](https://github.com/mozilla/dxr/pull/331), one of the last ES blockers.
* Work on PyCon RFPs.
* Arrange PyCon Argentina travel.

## 2014-09-12
* Complete path filter.
* Fix FILE-domain search result machinery. All of test_basic passes except test_structural_and, which awaits a working `function:` filter.
* Work on PyCon RFPs.

## 2014-09-11
* Completed JS regex translation and started and finished Python translation. Now we should be able to both filter and highlight.
* Discovered that fewer shards is faster, as are fewer segments. Lowered shard count and increased refresh interval in response.

## 2014-09-10
* Fixed unicode whoops on [char classes](https://github.com/mozilla/dxr/pull/327).
* Worked on translation of regexes to JS regex dialect.

## 2014-09-09
* Finished proper, full parsing of bracketed character classes.
* Released Parsimonious 0.6, which adds support for the `unwrapped_exceptions` DXR needed to report bad regexes to the user.

## 2014-09-08
* Another 2 rounds of review for [clang filter registration](https://github.com/mozilla/dxr/pull/324)
* Community:
 * Helped jamon find something to do.
 * Helped Naveen with a changes-not-taking-effect problem.
 * Helped Sritanu with Guest Additions and network interface binding.
 * Advised Vedad on JS tests. Reviewed some of his pre-PR work.
* Recommended peep to gps for hg servers.
* Announced creation of DXR submodule.
* Got parsing of char classes mostly working.

## 2014-09-05
* [Push the trigrammer toward a working implementation of the FREE method.](https://github.com/mozilla/dxr/commit/d0d4132b207b9eef4a3619a8c600495135c1302e)
* [Sketch a PathFilter that uses the regex machinery to handle globbing.](https://github.com/mozilla/dxr/commit/5497d3e99ff0db48bdc3fb4e4fd0c6258caa68cf)
* Reviewed [clang filter registration](https://github.com/mozilla/dxr/pull/324).

## 2014-09-04
* Did Leadership Circle survey.
* Got a new contrib started on [showing the VCS hash](https://bugzilla.mozilla.org/show_bug.cgi?id=938222).
* Took [a guess](https://github.com/mozilla/dxr/issues/305#issuecomment-54543642) on someone's deployment problem.
* Worked on bringing trigrammer to a working state.

## Weekly Highlights
* Started arranging PyCon Argentina trip.
* Merged [highlighter and line number fixes](https://github.com/mozilla/dxr/pull/319).
* Sent Bob Moss a link to my Why The DXR Community Works recording.
* Shared my JS test harness shopping results with Schalk and the webdev list.
* Reviewed, polished, and merged [typedef and macro support in direct search](https://github.com/mozilla/dxr/pull/306).
* Put [ES-branch docs](http://dxr.readthedocs.org/en/es/development.html#writing-plugins) up on readthedocs so people like nrc can start developing plugins.

## 2014-09-04
* Shared my JS test harness shopping results with Schalk and the webdev list.
* Reviewed code of a potential hire.

## 2014-09-03
* Reviewed, polished, and merged [typedef and macro support in direct search](https://github.com/mozilla/dxr/pull/306).
* Put [ES-branch docs](http://dxr.readthedocs.org/en/es/development.html#writing-plugins) up on readthedocs so people like nrc can start developing plugins.
* Have Filter base class [remember the term](b8a120be31d0aceb5e8e4df766a2d0d29e48b792).
* Dust off the regex trigram extraction machinery I started 6 months ago for adaptation to ES.

## 2014-09-01
* Review and merge https://github.com/mozilla/dxr/pull/323.

## 2014-08-29
* Started arranging PyCon Argentina trip.
* Merged [highlighter and line number fixes](https://github.com/mozilla/dxr/pull/319).
* Sent Bob Moss a link to my Why The DXR Community Works recording.

## Highlights
* Made a DXR module so we have an official paper trail for reviews. willkg and marcell are module peers.
* [Implement request-time folder views](https://github.com/mozilla/dxr/commit/ccd1a709fd849c6519afc798c2a3da2c1122d68f).
* Got query building working, toward displaying ES-based search results.
* [Improve highlighting API](https://github.com/mozilla/dxr/commit/846c82ef680249e0fc99b4fac75616bf12531ec4) by implementing separate fields' highlighting as separate methods.
* [Make the build env the union of all the tree-indexers' envs](https://github.com/mozilla/dxr/commit/0f66bd07655753c967769f91dc6688bd53bba890).
* Implement negation for TextFilter.
* Implement case-insensitive text searching.
* [Wrote developer documentation for the new plugin API.](https://github.com/mozilla/dxr/commit/6fb5c2d83c004e3005aa33ccd3dc7a1ac61d934f)
* Went shopping for JS test frameworks because vedad wants to work on that bug next. [Picked some.](https://bugzilla.mozilla.org/show_bug.cgi?id=937568#c2)
* Reviews
 * [macro and typedef direct search](https://github.com/mozilla/dxr/pull/306).
 * Reviewed [separation of sig: from type:](https://github.com/mozilla/dxr/pull/320).
 * Reviewed [highlighter and line number fixes](https://github.com/mozilla/dxr/pull/319).
* Helping
 * Helped fubar with peep, which he was trying to use to deploy reviewboard.
 * Helped Marcell plan type search.
 * Helped rhelmer figure out why inserting arbitrary JSON docs into ES was failing. (It had previously guessed an incompatible mapping.)

## 2014-08-28
* Chased OSCON reimbursements.
* Emptied email box.
* Started PathFilter.

## 2014-08-27
* Reviewed [highlighter and line number fixes](https://github.com/mozilla/dxr/pull/319).
* Merged willkg's [locale fix](https://github.com/mozilla/dxr/pull/316).
* Reviewed [direct results for macros and typedefs](https://github.com/mozilla/dxr/pull/306).
* Reviewed [separation of sig: from type:](https://github.com/mozilla/dxr/pull/320).

## 2014-08-26
* Went shopping for JS test frameworks because vedad wants to work on that bug next. [Picked some.](https://bugzilla.mozilla.org/show_bug.cgi?id=937568#c2)
* [Finished developer documentation for the new plugin API.](https://github.com/mozilla/dxr/commit/6fb5c2d83c004e3005aa33ccd3dc7a1ac61d934f)

## 2014-08-22
* Start bringing DXR dev docs up to date with new plugin API.

## 2014-08-20
* [Improve highlighting API](https://github.com/mozilla/dxr/commit/846c82ef680249e0fc99b4fac75616bf12531ec4) by implementing separate fields' highlighting as separate methods.
* [Make the build env the union of all the tree-indexers' envs](https://github.com/mozilla/dxr/commit/0f66bd07655753c967769f91dc6688bd53bba890).
* Implement negation for TextFilter.
* Implement case-insensitive text searching.

## 2014-08-19
* Got basic text searches working! Query machinery, highlighting, etc.
* Helped Marcell plan type search.
* Helped rhelmer figure out why inserting arbitrary JSON docs into ES was failing. (It had previously guessed an incompatible mapping.)

## 2014-08-18
* Reviewed Marcell's intern presentation.
* Made a DXR module so we have an official paper trail for reviews. willkg is module peer.
* Got query building working, toward displaying ES-based search results.

## 2014-08-15
* Reviewed [macro and typedef direct search](https://github.com/mozilla/dxr/pull/306).
* Helped fubar with peep, which he was trying to use to deploy reviewboard.

## 2014-08-14
* Explained query machinery to Marcell.
* Huge changeset: [implement request-time folder views](https://github.com/mozilla/dxr/commit/ccd1a709fd849c6519afc798c2a3da2c1122d68f).

## Weekly Highlights
* Zillions of reviews
* 3 new contribs! Already they've [redone our search result presentation](https://github.com/mozilla/dxr/pull/304/files) and added macro and typedef direct-search.
* ES indexing pipeline now works. We can build test_basic!
* Released pyelasticsearch 0.7 and 0.7.1.
* Ported test harness to ES.
* Help Marcell get started implementing filters.
* Help bkero and friends chase hg spins.
* Work on request-time folder listings.

## 2014-08-14
* Did final review of [inheritance needles](https://github.com/mozilla/dxr/pull/300). Looked at [clang needles](https://github.com/mozilla/dxr/pull/302) again to wake it up. Reviewed [refs and annotations](https://github.com/mozilla/dxr/pull/303).

## 2014-08-13
* Merge ES port of test harness and indexing framework.
* Add multifields to mappings.
* Help Marcell get started implementing filters.
* Help vedad get started on some nav pane and context menu bugs.
* Help bkero and friends chase hg spins.
* Work on request-time folder listings.

## 2014-08-12
* Help averi over at Gnome get his DXR installation running.
* Released pyelasticsearch 0.7 and 0.7.1.
* Put up [ES test harness and framework PR](https://github.com/mozilla/dxr/pull/308).

## 2014-08-11
* Reviewed [search results CSS revamp](https://github.com/mozilla/dxr/pull/304/files).
* Cleaned up last couple weeks' commit history.
* Got test_basic building!

## 2014-08-08
* Reviewed:
 * [Type search needles](https://github.com/mozilla/dxr/pull/298)
 * [Inheritance needles](https://github.com/mozilla/dxr/pull/300)
 * [Search result polish](https://github.com/mozilla/dxr/pull/304)
 * [Overrides, overridden, and member needles](https://github.com/mozilla/dxr/pull/302)

## Weekly Highlights
* DXR
 * Refactored build process to make testing under ES possible.
 * Figured out who's going to swap ES aliases and where. Figured out intermediate deployment strategy, for the period during which an FS instance persists.
 * Fixed a million little bugs and unfinished things in new ES-based build pipeline. Headed toward builds working and integration tests passing.
 * We may switch regions and refs to be sparse in the plugin API. It'll save work and CPU.
* Peep
 * Reviewed Pike's peep patch. Rewrote it. Peep 1.3 will pass things like ``--install-options`` through to the pip invocation that actually installs the downloaded archives, so you can do things like target the installation to some vendor folder.
 * [Made peep Python 3.4 compatible.](https://github.com/erikrose/peep/issues/44).
 * Made it name scripts with the python version included.
 * Released peep 1.3.
* New DXR contribs: Anmol, Naveen, Vedad
* Helped peterbe with peep multiple hashes. (He didn't know about them.)
* Helped troubleshoot hg.mozilla.org spins.

## 2014-08-07
* Reviewed [search-results polish patch](https://github.com/mozilla/dxr/pull/304).
* Helped troubleshoot hg.mozilla.org spins.
* Reviewed [type-searching needles](https://github.com/mozilla/dxr/pull/298).

## 2014-08-06
* Spun up new contrib: Anmol.
* Worked on moving DXR's ES-based build pipeline from "should work" to "does work". Fix a million little bugs.
* Helped Naveen fix macro direct-result bug.
* Helped marcell with regex flags.
* Took a quick look at why moz-central build is failing.

## 2014-08-05
* Spun up new contrib: vedad. We talked about bad search.html markup nesting, nunjucks, and polishing the search result.
* Helped peterbe with peep multiple hashes. (He didn't know about them.)
* [Made peep Python 3.4 compatible.](https://github.com/erikrose/peep/issues/44). Made it name scripts with the python version included. Released peep 1.3.
* Got ES build pipeline in DXR to a "should work" state.

## 2014-08-04
* Reviewed and merged fix for [not being able to check out DXR on Windows](https://github.com/mozilla/dxr/issues/297).
* Scheduled 1:1s with willkg.
* Reviewed Pike's peep patch. Rewrote it. Peep 1.3 will pass things like ``--install-options`` through to the pip invocation that actually installs the downloaded archives, so you can do things like target the installation to some vendor folder.

## 2014-08-01
* Refactored build process to make testing under ES possible.
* Figured out who's going to swap ES aliases and where. Figured out intermediate deployment strategy, for the period during which an FS instance persists.
* Reviewed https://github.com/mozilla/dxr/pull/295 again.

## Weekly Highlights
* comm-central [will be reindexed](https://bugzilla.mozilla.org/show_bug.cgi?id=1042403) soon. We're pinning to a version that actually built; the tree itself is unstable atm.
* Get ES on the Vagrant box so we can run integration tests.
* Did some benchmarks to determine the feasibility of request-time rendering. So far, so good. Fetching all 2M lines of sqlite3.c from ES takes 1.4s. 700ms is query time, 700ms is transfer plus JSON serialization. Then add whatever Python spinning is necessary, which should be fast based on how fast index-time HTML-building is.
* Port build system to new plugin API. test_build now passes again.
* Fix crasher in all_plugins(). test_plugins now passes again.
* Helping people
 * Render feedback about multi-datacenter ES for Marketplace.
 * Give peterbe ideas on how to find slow PG queries.
* Reviews and support:
 * Finished reviewing [clang tests PR](https://github.com/mozilla/dxr/pull/292).
 * Fed back on [Windows checkout difficulties](https://github.com/mozilla/dxr/issues/297).
 * Reviewed [clang needles patch](https://github.com/mozilla/dxr/pull/295).
 * Helped Naveen get DXR up on a non-Vagrant (via email).
* [Let's have Google Analytics](https://bugzilla.mozilla.org/show_bug.cgi?id=1045204) so we can see if DXR's usage is increasing.

## 2014-07-30
* Get ES on the Vagrant box.
* Fed back on [Windows checkout difficulties](https://github.com/mozilla/dxr/issues/297).
* Reviewed [clang needles patch](https://github.com/mozilla/dxr/pull/295).

## 2014-07-29
* Port build system to new plugin API. test_build now passes again.
* Fix crasher in all_plugins(). test_plugins now passes again.
* Render feedback about multi-datacenter ES for Marketplace.
* Give peterbe ideas on how to find slow PG queries.
* Work on getting ES onto the Vagrant box so we can run integration tests.
* Removed networkx dependency, which was broken under peep anyway.

## 2014-07-28
* [Let's have Google Analytics](https://bugzilla.mozilla.org/show_bug.cgi?id=1045204) so we can see if DXR's usage is increasing.
* Ticketed [request-time rendering](https://bugzilla.mozilla.org/show_bug.cgi?id=1045183) and did some benchmarks to determine its feasibility. So far, so good.
* Finished reviewing [clang tests PR](https://github.com/mozilla/dxr/pull/292).

*OSCON happened here.*

## Weekly Highlights
* Reviewed [clang tests and fixes PR](https://github.com/mozilla/dxr/pull/292).
* Reviewed [clang call graph support](https://github.com/mozilla/dxr/pull/291).
* Came up with [a way to keep app-side joins correct in the face of ES index swaps](https://bugzilla.mozilla.org/show_bug.cgi?id=813516#c7).
* Prepared OSCON ES tutorial.
* We found out what's wrong with omniglot that's making the Rust PR fail tests for me.
* Helped Bob Silverberg with MySQL autoincrement weirdness.
* Met with Fubar about indexing more trees.
 * It's a quarterly goal of his. He'll do some of [the releng ones](https://bugzilla.mozilla.org/show_bug.cgi?id=820531#c3) first, because they're easy (no build step) and they'll make our teammates happy (and those teammates know how to build everything else, it so happens).
 * Stage box will be ready at some point, with completely separate storage, to stage ES on. He thinks all that's left to do is to get the processor building at it.
 * Shared my far-future dreams about getting back onto releng infra before we have more builds to do than our 1 processor box can handle in 1 day. It will be easier when there are no FS artifacts to tar up and throw around, and hopefully the DXR CLI will be stabilized by then (no more ".py" in the commands, etc.).
 * Shared https://wiki.mozilla.org/DXR_Parallel_Tree_Indexing with him. First, we'll move to ES but keep building in series. Then, we'll think about parallel. We may end up with a Jenkins or something on our processor box to manage builds.

## 2014-07-24
* Reviewed [clang tests and fixes PR](https://github.com/mozilla/dxr/pull/292).
* Expanded docs of refs_by_line().
* Came up with [a way to keep app-side joins correct in the face of ES index swaps](https://bugzilla.mozilla.org/show_bug.cgi?id=813516#c7).

## 2014-07-17
* Reviewed [clang call graph support](https://github.com/mozilla/dxr/pull/291).
* Prepared OSCON ES tutorial.

## 2014-07-16
* Suggested some bugs to new DXR contrib Gerard.
* Prepared OSCON ES tutorial.
* We found out what's wrong with omniglot that's making the Rust PR fail tests for me.

## 2014-07-15
* Helped Bob Silverberg with MySQL autoincrement weirdness.
* Prepared OSCON ES tutorial.

## 2014-07-11
* Worked on ES indexing.
* Replied to several DXR bugs: people having trouble getting started developing.

## 2014-07-10
* Met with Fubar about indexing more trees.
 * It's a quarterly goal of his. He'll do some of [the releng ones](https://bugzilla.mozilla.org/show_bug.cgi?id=820531#c3) first, because they're easy (no build step) and they'll make our teammates happy (and those teammates know how to build everything else, it so happens).
 * Stage box will be ready at some point, with completely separate storage, to stage ES on. He thinks all that's left to do is to get the processor building at it.
 * Shared my far-future dreams about getting back onto releng infra before we have more builds to do than our 1 processor box can handle in 1 day. It will be easier when there are no FS artifacts to tar up and throw around, and hopefully the DXR CLI will be stabilized by then (no more ".py" in the commands, etc.).
 * Shared https://wiki.mozilla.org/DXR_Parallel_Tree_Indexing with him. First, we'll move to ES but keep building in series. Then, we'll think about parallel. We may end up with a Jenkins or something on our processor box to manage builds.

## Weekly Highlights
* DXR ES framework implementation:
 * Implemented framework for link-gathering.
 * Played with map-reduce idea with Marcell. Another (the final, I hope) [marathon plugin API discussion](https://etherpad.mozilla.org/dxr-coroutines).
 * Worked on framework for combining refs and regions.
* Came up with DXR Q3 goals
* Merged [clang 3.5 compatibility](https://github.com/mozilla/dxr/pull/290).
* Reviewed https://github.com/mozilla/dxr/pull/288/ (JS plugin).
* Reviewed [Marcell's work on the clang plugin port](https://github.com/mozilla/dxr/pull/289). Helped him understand what's going on in the current one.
* Worked on OSCON ES tutorial.

## 2014-07-09
* Merged [clang 3.5 compatibility](https://github.com/mozilla/dxr/pull/290).
* Helped marcell understand where CSVs are created by the clang compiler plugin.
* Finished reviewing https://github.com/mozilla/dxr/pull/288/ (JS plugin).
* Reviewed [Marcell's work on the clang plugin port](https://github.com/mozilla/dxr/pull/289).

## 2014-07-08
* Worked on ES tutorial.
* Facilitated some of the porting work on the clang plugin.
* Reviewed https://github.com/mozilla/dxr/pull/288/ (JS plugin).

## 2014-07-02
* Implemented framework for link-gathering.
* Played with map-reduce idea with Marcell. Another (the final, I hope) [marathon plugin API discussion](https://etherpad.mozilla.org/dxr-coroutines).
* Worked on framework for combining refs and regions.
* Came up with DXR Q3 goals

## Weekly Highlights
* Sketch ES-based index-building process.
* Post to m.d.platform thread about adding JS dynamic analysis hooks. We'd love to add dynamic possibilities to DXR.
* Write deep dict merging for mapping and analyzer registration.
* Half port build system to ES. Looking like we'll lay down static HTML for files but build folder listings dynamically. It's too much of a pain to arrange the parallelism so all the members of a folder are in the same child. Plus, this way, we pilot request-time page generation on fairly small documents.
* Got top level of build system ported. Added ES indexing. Wrote util routines for merging ES data from plugins. Still have to port some rendering pipeline segments.
* Restored error reporting for workers.
* Reviewed [marcell's tern work](https://github.com/mozilla/spiderflunky/pull/18). Decided to split it into a separate project or suck it into a DXR plugin. Talked more about project plans.

## 2014-07-01
* Reviewed [marcell's tern work](https://github.com/mozilla/spiderflunky/pull/18). Decided to split it into a separate project or suck it into a DXR plugin. Talked more about project plans.
* Ran WebDev Extravaganza. Talked about setuptools entry points and concurrent.futures.
* Got top level of build system ported. Added ES indexing. Wrote util routines for merging ES data from plugins. Still have to port some rendering pipeline segments.
* Restored error reporting for workers.

## 2014-06-30
* Post to m.d.platform thread about adding JS dynamic analysis hooks. We'd love to add dynamic possibilities to DXR.
* Write deep dict merging for mapping and analyzer registration.
* Half port build system to ES. Looking like we'll lay down static HTML for files but build folder listings dynamically. It's too much of a pain to arrange the parallelism so all the members of a folder are in the same child. Plus, this way, we pilot request-time page generation on fairly small documents.

## 2014-06-27
* Reviewed [Rust support](https://github.com/mozilla/dxr/pull/270).

## 2014-06-26
* Meetings galore
* Sketch index-building process, focusing on the details of when ES indices are created and aliased.

## Weekly Highlights
* Lots of discussion with Marcell. He's off chasing caller-finding algorithms like CFA2 and weighing their implementation difficulty against ready-made but not quite suitable projects like ternjs.
* Refactored plugin base classes. It began while trying to figure out how to detect text vs. binary files, guess encodings, and provide file contents efficiently to the plugins. That led to a cascading minor restructuring of the FileToIndex and FileToSkim constructors, which FINALLY gave them symmetry (at last!) and enabled us to completely do away with the vexatiously difficult to conceptualize FileViewData abstract class. Now FileToIndex is a kind of FileToSkim, method implementations are shared, and all is right with the world. This plugin architecture is now starting to have pretensions of elegance.
* Figuring out the text vs. binary condundrum opens the door to plugins which process binary files. So, for example, we could search for JPEGs by dimension or EXIF data or turn up debug-build binary blobs that reference certain symbols.
* Sketched in fine detail the framework that calls into the plugins and handles parallelization of work.
* Port pygmentize and omniglot plugins to the new API.
* Designed two new deployment processes: [one to support our initial ES deployment](https://bugzilla.mozilla.org/show_bug.cgi?id=1030309#c2), and [a parallel one for later, after we switch to request-time rendering](https://wiki.mozilla.org/DXR_Parallel_Tree_Indexing).
* Filed [bugs for remainder of ES port](https://bugzilla.mozilla.org/show_bug.cgi?id=1030307).

## 2014-06-25
* Filed [bugs for remainder of ES port](https://bugzilla.mozilla.org/show_bug.cgi?id=1030307).
* Designed two new deployment processes: [one to support our initial ES deployment](https://bugzilla.mozilla.org/show_bug.cgi?id=1030309#c2), and [a parallel one for later, after we switch to request-time rendering](https://wiki.mozilla.org/DXR_Parallel_Tree_Indexing).
* Prepared to give Poetic APIs talk tomorrow.

## 2014-06-24
* Thought a bit more about a new config system. I would really prefer not to fix that right now before landing ES, unless it drastically cleans up the code I have to write for that.
* Port pygmentize plugin to new API.
* Port omniglot to new plugin API.
* Merge master into es, just to get up to date (new docs, woo).
* Chose with Marcell to do a spike of the DXR JS plugin using ternjs to see where that takes us. Should be only a day or two. The downside is tern wants to be asked specifically about each function, so we still have to parse the source ourselves to come up with the list. We'll see how much of a drag that is. Our other frontrunner is doing it ourselves in spiderflunky. We'll see how we feel after trying it the tern way.

## 2014-06-23
* Landed the plugin base class refactor.
* Passed the tree config into skimmers. The plugin API is stable enough to write against now.
* Gave review-cycle feedback to Laura, Kendall, Schalk. Solicited some more.

## 2014-06-20
* Refactored plugin base classes. It began while trying to figure out how to detect text vs. binary files, guess encodings, and provide file contents efficiently to the plugins. That led to a cascading minor restructuring of the FileToIndex and FileToSkim constructors, which FINALLY gave them symmetry (at last!) and enabled us to completely do away with the vexatiously difficult to conceptualize FileViewData abstract class. Now FileToIndex is a kind of FileToSkim, method implementations are shared, and all is right with the world. This plugin architecture is now starting to have pretensions of elegance.
* Figuring out the text vs. binary condundrum opens the door to plugins which process binary files. So, for example, we could search for JPEGs by dimension or EXIF data or turn up debug-build binary blobs that reference certain symbols.
* Sketched in fine detail the framework that calls into the plugins and handles parallelization of work. This shook out the specs for many plugin base class methods, telling plugin authors what to expect with regard to process boundaries and the resulting consequences of large objects.
* Added a way for plugins to express their interest (or lack thereof) in each file, including a default implementation and a convenience method for limiting interest to text files. This saves a step in the urllink and buglink plugins and saves a mistake most plugin authors would have had to make and correct.

## 2014-06-19
* Refined the plugin API based on our functional-inspired discussions. Sketched multiprocessing approach.
* Came up with [what do do after caller queries for JS](https://github.com/mozilla/spiderflunky/issues/15): property ones.

## Weekly Highlights
* Plugin API work:
 * We can have third-party plugins now, living outside the codebase, registered with entry points.
 * The DB is no longer coupled to the plugins.
 * Plugins are now shorter. Simple ones are 1 file instead of 3 files and a folder.
 * Parallelism for free
* Moved spiderflunky repo to the mozilla org, as it's starting to get attention (and I want notification mails to go to the right account). Got perms sorted out.
* [Shopped for a new config system.](https://bugzilla.mozilla.org/show_bug.cgi?id=959728#c6)
* Port buglink and urllink to new plugin API.

## 2014-06-18
* Thought long and hard about functional plugin API possibilities. It doesn't look good. (https://etherpad.mozilla.org/dxr-functional-plugins)

## 2014-06-17
* Reviewed [Marcell's autogeneration of an analysis framework from the JS parser spec](https://github.com/erikrose/spiderflunky/pull/12). Clarified some things about the plugin system for him.
* [Shopped for a new config system.](https://bugzilla.mozilla.org/show_bug.cgi?id=959728#c6)
* Moved spiderflunky repo to the mozilla org, as it's starting to get attention (and I want notification mails to go to the right account). Got perms sorted out.
* [Played with recasting plugin arch in more functional terms.](https://etherpad.mozilla.org/dxr-functional-plugins)

## 2014-06-16
* Do urllink in the new plugin API. Correct some of the problems it revealed.
* Port buglink to new plugin API.
* Rip an unused datum out of refs() contract.
* Correct docs of plugin API. Materialize a TreeIndexer out of thin air if a plugin lacks one: less boilerplate for simple things like urllink.

## 2014-06-13
* Rename DxrPlugin to Plugin. Factor out the methods that are the same between FileIndexer and FileSkimmer. Make some vocab more consistent (file vs. doc, 2 different kinds of "path").
* Design and implement (but not test yet) a plugin registration system based on setuptools entry points.

## 2014-06-12
* DXR documentation and query language limitations: https://bugzilla.mozilla.org/show_bug.cgi?id=813516#c6

## Weekly Highlights
* Marcell is doing great. He got a couple of DXR patches in just to orient himself. We have a plan to attack JS analysis, and it's forward-compatible if we get ambitious and try for multi-file analysis someday. He's taking ownership of spiderflunky, cleaned it up, and ported it to optionally use acorn.js.
* Completed the [big doc rewrite](https://dxr.readthedocs.org/) (Q2 goal).
* Made an official #peep channel, due to popular demand.
* Put [new plugin API sketch](https://github.com/mozilla/dxr/blob/es/dxr/plugins.py#L44) in place on a branch so Marcell can base stuff on it. (Next: use it.)

## 2014-06-12
* Inbox 0! Started making toothier mail filters.
* Reviewed [macro corner case fix](https://github.com/mozilla/dxr/pull/287/files).
* Reviewed the beginning of a [JS-grammar-parsing grammar](https://gist.github.com/mvcisback/e7d6315e12b3a8cd50a7).

## 2014-06-11
* Reviewed [AST refactor on spiderfluky](https://github.com/erikrose/spiderflunky/pull/3).
* Talked with Marcell about JS fuzzers for testing and autogenerating our Node subclasses from the [JS parser spec](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Parser_API).
* Caught up on expenses.

## 2014-06-10
* Started shoveling through my 666 emails, mostly.
* Booked travel and hotel for OSCON.
* Helped a new DXR contrib [get set up](https://github.com/mozilla/dxr/issues/286#issuecomment-45553495).
* Miscellaneous intern questions

## 2014-06-09
* Finished up the [big doc rewrite](https://dxr.readthedocs.org/).
* Chased a `callers:` bug jwatt found, with abbeyj.
* Decided with marcell what JS parsing lib to use. Looking like acorn.js.

## 2014-06-06
* Reviewed and merged Marcell's 2nd PR: [the factoring out of the no-results message](https://github.com/mozilla/dxr/pull/284).
* Made an official #peep channel, due to popular demand.
* Clean up es branch (which defines the new plugin interface), and push it so Marcell can base stuff on it.

## 2014-06-05
* Planned the world with Marcell. Now we know how we're going to attack JS analysis. Step one: Marcell reviews existing work. Then he chases searching by function name.

## Weekly Highlights
* Merged [a third-party rewrite of the deployment docs](https://github.com/mozilla/dxr/pull/278).
* Started rewriting and bringing up to date the rest of the docs. Finished so far:
 * Getting Started (completely new)
 * Configuration (now true and with proper grammar)
 * Deployment (true and simpler)
 * End-User docs
* To come: Development, Architecture

## 2014-06-04
* Finished Configuration documentation.
* Morphed the highlighting docs into general end-user docs.
* Started Development chapter.

## 2014-06-03
* Worked on Configuration documentation.

## 2014-06-02
* Spun up Marcell. Did DXR brain dump, housing, set up 1:1s, lappie setup.
* Merged [warning message for badly formed URL-based requirements](https://github.com/erikrose/peep/pull/41) into peep.

## 2014-05-30
* Improved documentation, a Q2 goal.
 * Merged [a third-party rewrite of the deployment docs](https://github.com/mozilla/dxr/pull/278).
 * Wrote a Getting Started doc.
 * Rewrote Deployment docs.
* Put up repo with ES tutorial outline.

## Highlights
* Loaded mozilla-central into ES. Optimized so we can do it in half an hour rather than 5 hours (11K docs/sec).
* Worked out ES analyzers and query shapes for trigram-accelerated phrase matching, glob matching, and regex searching. Benchmarked. Substring matches take 20ms.
* Noticed ES wasn't using the trigrams to speed the regexes. After losing heart because one of ES's search consultants and I couldn't find an explanation, came up with [a way to speed regex and glob matching from 500ms to 100ms](https://groups.google.com/d/msg/elasticsearch/OINfxL6hIK8/E5aSd1qA4tsJ).
* Moved [Rust support](https://github.com/mozilla/dxr/pull/270) toward landing. Made a few clean-up commits and asked for at least smoke tests.
* Designed [new plugin API](https://github.com/erikrose/dxr/blob/86fb88c17b8a3a81895ec4a56b5c1f1bf4c205b5/DXR%20plugin%20redesign.py), which enables Marcell's JS work and the ES work.
* Coordinated Marcell's first day.


## 2014-05-29
* [External links fail to open in Firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=1017595).
* Worked on plugin API some more.
 * Htmlifiers are going away, to be replaced with realtime property generators, which will allow us to syntax-color code out of a VCS at request time.
 * We'll be able to parallelize tree building thanks to no shared on-disk state.

## 2014-05-28
* Worked more on plugin API redesign. Now it also...
 * Enables the transition to request-time rendering
 * Doesn't have so many fancy objects
* Coordinated Marcell's first day.

## 2014-05-27
* Helped Jamon with his Stripe Open-Source Retreat proposal.
* Redesigned DXR's plugin interface to...
 * [Split out language-specific (and potentially other) filters](https://bugzilla.mozilla.org/show_bug.cgi?id=1015411) so the work on Rust and JS aren't blocked on the ES transition (and for general modularity)
 * Make indexing storage-format-agnostic and querying somewhat so
 * Elminate global vars
 * Be made of actual packages so you can import them, improving testability and ultimately letting us have third-party plugins, registered with entrypoints or some other mechanism.
 * Have less boilerplate
* Got sant0sh spun up working on some CSS bugs.

## 2014-05-23
* Worked on landing [Rust support](https://github.com/mozilla/dxr/pull/270). Made a few clean-up commits and asked for at least smoke tests.
* Sketched first design of [moving language-specific filters to plugins](https://bugzilla.mozilla.org/show_bug.cgi?id=1015411).

## 2014-05-22
* Spoke with Martijn over at ES. He has no idea why the `and` pipeline is so slow either, and now we're both confused. Yay! But, in retrospect, I actually have this going about as fast as trilite does in production, and I'm doing it line-based instead of file-based. So really, it's quite impressive, and it beats the pants off the SQLite-base line-based searching. I can do any regex query on the 16M lines of moz-central code in <500ms. Substring matches take <20ms. So let's put the fact that it *should* be even faster on a shelf, call this a success, and go forward. And maybe one of these days I'll figure out what's going on and make everything 20ms. The upside is I don't have to finish my trigram extractor before going live, because ES runs naive regex queries just as fast as trigram-filtered ones. So that saves dev time. It's algorithmically unsatisfying, but there you go. So I think I'll take a day or two and merge some of the outstanding PRs, like Rust, and, if I don't have any further brilliant ideas while showering, proceed with the ES port.
* Made it fast anyway: https://groups.google.com/d/msg/elasticsearch/OINfxL6hIK8/E5aSd1qA4tsJ. :-)

## 2014-05-21
* Adapted pyelasticsearch to use elasticsearch-py's transport layer.
* Found that the mem leak was due to wrapping the bulk-index in nosetests.
* Got docs loading at 10,833/s.
* Discovered ES's query planner isn't very smart. Tried to force it to run the wildcard query last with `post_filter` and a bunch of other tricks. That didn't work. Let's see if [anybody else has any ideas](https://groups.google.com/forum/#!topic/elasticsearch/OINfxL6hIK8).

## 2014-05-20
* Figured out query shapes for trigram-accelerated phrase matching, glob matching, regex searching.
* Determined we'll probably have to do our own highlighting app-side.
* Hit OOM errors indexing with elasticsearch-py. Spent some time optimizing pyelasticsearch's bulk indexing, which is several orders of magnitude slower, to see if it leaks RAM too.

## 2014-05-19
* Revised and merged [new anonymous function guidelines for JS](https://github.com/mozilla/webdev-bootcamp/pull/41).
* Filed a [bunch](https://bugzilla.mozilla.org/show_bug.cgi?id=1012772) [of](https://bugzilla.mozilla.org/show_bug.cgi?id=795764#c7) [bugs](https://bugzilla.mozilla.org/show_bug.cgi?id=996036) on the new in-content prefs.
* Loaded DXR-like docs into ES and started playing with query shapes and benching.

## 2014-05-16
* Knocked together a rough ES mapping for DXR data.

## 2014-05-15 (continued)
* Debated [our anonymous function guidelines for JS](https://github.com/mozilla/webdev-bootcamp/pull/41).

## Weekly Highlights
* Finished line-based searching. Got it passing all tests and brought up to date with master. Decided not to deploy it due to poor performance. We'll switch straight to ES, benching first to make sure it'll suit.
* Got clang plugin to emit proper line-based extents for warnings.
* Merged [peep support for GitHub archives](https://github.com/erikrose/peep/pull/38), so we can have secure installs of things that are from hash-pinned GitHub checkouts.
* Marcell is going to work on JS analysis.

## 2014-05-15
* Found more slow cases of structural queries. Tried various other possible query shapes. Concluded that [SQLite just can't handle line-based searching with a schema like this one](https://bugzilla.mozilla.org/show_bug.cgi?id=956849#c9). Let's go straight to ES and do benchmarking as the first thing.

## 2014-05-14
* Found a fast way to do structural queries (and intersections and exclusions of them).
* Started looking at how to get the relevant extents under this scheme.

## 2014-05-13
* Marcell's going to work on JS analysis.
* Found the missing index that was slowing down HTML building in line-by-line branch.
* Chased slow structural queries on line-by-line branch.

## 2014-05-12
* Fixed warnings test failures. This brings line-by-line up to date with master with no test failures.
* Did a test moz-central build to see what the difference in speed and DB size was.
* Merged [peep support for GitHub archives](https://github.com/erikrose/peep/pull/38), so we can have secure installs of things that are from hash-pinned GitHub checkouts.
* Homed in on what Marcell wants to work on. Sent some mails.

## 2014-05-09
* Line-by-line search is now passing all tests!
* Merged master into line-by-line. Chasing a warnings test failure, probably coming out of the clang plugin.

## Highlights
* Reviewed and merged [multi-region highlighting](https://github.com/mozilla/dxr/pull/267).
# [Designing Poetic APIs](http://pyvideo.org/video/2647/designing-poetic-apis) talk
* Worked on pip's requirements.txt 2.0 format. Surveyed some existing files. Sketched some possibilities.
* Discussed permalink strategy with jamon. He's going to try to get local permalinking working, and then we'll figure out what URL to park it at. We'll probably start with some explicit button to link to it, and maybe later we'll make *every* DXR URL contain a rev.
* Talk to phrawzty about DXR ES cluster needs. He'll give me a strawman. Also brought him up to speed on Shiva as a possible component to the rethought Socorro deployment process.
* Got line-based searching passing all tests but 5, which I think are all due to 1 bug in the clang plugin.

Turn the whole query system right-side-out.

* DXR's query machinery has been inside out from the moment it was born. Rather than looping through all existing filters and asking each to take its bite out of the query, we now loop over query terms and dispatch to each filter based on the filter name the parser detects. This enables us to write a UnionFilter without going crazy. So `filters` becomes a dict, the `param` moves into the dict key, filters deal with only a term at a time, and filter() returns one tuple rather than yielding several.
* Have QueryVisitor spit out a list of term dicts rather than nesting them all into a bigger dict by filter type.
* Break TrigramSearchFilter into 2 classes: one for text and one for regexes.
* Teach results() about join clauses.


## 2014-05-08
* Squash test failures.

## 2014-05-07
* Plugged DXR and outlined its roadmap on the Yammer thread about internal tooling.
* Got UnionFilters working with both single- and multi-table subfilters. Bent SQL to do things I never knew it could do.
* Line-based search no longer a joke: 119 of 139 tests passing.

## 2014-05-06
* Compensate for clang having 1-based column indices while trilite is 0-based.
* UnionFilters didn't work out like I thought they would. Came up with a different solution using independent subqueries.

## 2014-05-05
* Talk to phrawzty about DXR ES cluster needs. He'll give me a strawman. Also brought him up to speed on Shiva as a possible component to the rethought Socorro deployment process.
* Rewrote all DXR's filters to conform to the new filter machinery: line-based, shorter, probably faster, and an order of magnitude fewer queries.
* Debugged
 * Made LocalNamer a Formatter.
 * Convinced HTML builder that line breaks are in fact not in the DB anymore.

## 2014-05-02

Turn the whole query system right-side-out.

* DXR's query machinery has been inside out from the moment it was born. Rather than looping through all existing filters and asking each to take its bite out of the query, we now loop over query terms and dispatch to each filter based on the filter name the parser detects. This enables us to write a UnionFilter without going crazy. So `filters` becomes a dict, the `param` moves into the dict key, filters deal with only a term at a time, and filter() returns one tuple rather than yielding several.
* Have QueryVisitor spit out a list of term dicts rather than nesting them all into a bigger dict by filter type.
* Break TrigramSearchFilter into 2 classes: one for text and one for regexes.
* Teach results() about join clauses.

## 2014-05-01
* Added DXR to the [GetInvolved](https://wiki.mozilla.org/Webdev/GetInvolved) page.

## 2014-04-30
* Got a UnionFilter (for positive queries) to a should-work state.

## 2014-04-29
* Gave Schalk some ideas of things to work on.
* With jcranmer and jamon, designed permalink handling of VCS storages.

## 2014-04-28
* Worked on line-based search.

## 2014-04-25
* Helped mhoye get his DXR Vagrant box up. Shared folder failures galore. 4.3.10 is a bad Virtualbox release. Avoid it. Also, we need instructions in the DXR docs about how to set it up with a real repo. The tests are lousy examples because they have that extra ".in" step and don't involve a VCS checkout.
* Loaded line-based searching back into my head and tried to figure out UnionFilters with left joins: how to compose them out of ExistsFilters.

## 2014-04-21
* Discussed permalink strategy with jamon. He's going to try to get local permalinking working, and then we'll figure out what URL to park it at. We'll probably start with some explicit button to link to it, and maybe later we'll make *every* DXR URL contain a rev.

## 2014-04-17
* Designed pip's requirements.txt 2.0 format. Surveyed some existing files. Sketched some possibilities.
* Reviewed Jamon's initial proposal for DXR permalinks.
* Asked fubar if a releng helper would help with tree indexing.

## 2014-04-09
* Polished Poetic APIs.

## 2014-04-08
* Worked on Poetic APIs. Reworked intro. Rehearsed.

## 2014-04-07
* Worked on Poetic APIs talk for PyCon.
* Merged [flexbox-based search panel](https://github.com/mozilla/dxr/pull/271).
* Merged [highlighting fixes](https://github.com/mozilla/dxr/pull/274).

## 2014-04-04
* Reviewed GSOC proposal.
* Commented on [willkg's proposed method](https://github.com/erikrose/peep/issues/19) of doing tarball installs in peep.
* Made a suggestion to close [the pip-path-from-env-var peep issue](https://github.com/erikrose/peep/issues/33).

## 2014-04-03
* Reviewed and merged [multi-region highlighting](https://github.com/mozilla/dxr/pull/267).
* Reviewed warning icon restoration and flex width again.
* Worked on rewriting remaining structural filters for line-based search.

## Highlights

* [Improved speed of the dictionary iterator routine shims in `six` by 20%](https://bitbucket.org/gutworth/six/pull-request/31/select-the-implementations-of-dictionary/diff).
* Huge conference call with abbeyj and nrc about Rust, multi-language support, and future features and UI. We [resolved to land the Rust support ASAP](https://bugzilla.mozilla.org/show_bug.cgi?id=983472#c5), in the dirtiest way possible, turning DXR temporarily into a 2-headed monster which shows C++ filters for one instance and Rust ones for another: no multi-language-at-once support at the moment. Then I'll come along and rewrite everything for ES, and we'll do proper multilanguage support at that time.
* Reviewed [port of docs to Sphinx](https://github.com/mozilla/dxr/pull/260). [DXR docs are now on readthedocs.org.](http://dxr.readthedocs.org/)
* [Responded](https://bugzilla.mozilla.org/show_bug.cgi?id=983472#c4) to nrc's Rust plans.
* Cleaned up and merged the upgrade to Saucy, the upgrade to clang/LLVM 3.3, deploy-time building of the nunjucks templates, the removal of Puppet.
* Released peep 1.0, 1.0.1, and 1.0.2.
* Got official blessing to use peep for deploys. Let the Playdoh fixing begin.
* Lots of Rust plugin reviews
* Wrote the talk [Why The DXR Community Works](https://people.mozilla.com/~erose/Why%20the%20DXR%20Community%20Works.mov).
* Wrote the talk [DXR: Now 75% More Tolerable](https://speakerdeck.com/erikrose/dxr-now-75-percent-more-tolerable).
* Got the first successful line-based queries working! So far, so good.

## 2014-04-02
* Released peep 1.0.2.
* Got a sketch of ExistsLikeFilter done enough to represent the "function" filter's needs.

## 2014-04-01
* Reviewed and merged [a Vagrant fix](https://github.com/mozilla/dxr/pull/272).
* Merged [peep support for .tar.bz2 archives](https://github.com/erikrose/peep/pull/32).
* Finished reviewing [the Rust plugin](https://github.com/mozilla/dxr/pull/270) for now.
* Ran the Webdev Extravaganza.

## 2014-03-31
* Released peep 1.0.1. Peep is now used to deploy Socorro and DXR and will soon be used by gittip, webwewant.mo, and everything Playdoh-based.
* Prepared to run the new Rust DXR plugin over the Rust codebase on stage. We shut down the staging build job for now so the two don't collide while at the same format version.
* Reviewed [Rust support](https://github.com/mozilla/dxr/pull/270) some more.

## 2014-03-27
* Released peep 1.0.
* Merged [fix for highlighting around warnings](https://github.com/mozilla/dxr/pull/266).
* Started reviewing [Rust support](https://github.com/mozilla/dxr/pull/270).

## 2014-03-26
* Merged [wheel support](https://github.com/erikrose/peep/pull/27) for peep.

## 2014-03-25
* Got official blessing to use peep for deploys. Let the Playdoh fixing begin.
* Wrote the talk [Why The DXR Community Works](https://people.mozilla.com/~erose/Why%20the%20DXR%20Community%20Works.mov).

## 2014-03-23
* Wrote the talk [DXR: Now 75% More Tolerable](https://speakerdeck.com/erikrose/dxr-now-75-percent-more-tolerable).

## 2014-03-21
* Replied to [peep secreview](https://bugzilla.mozilla.org/show_bug.cgi?id=968385#c8) by opsec.

## 2014-03-20
* Reviewed [language pref patch](https://github.com/mozilla/dxr/pull/264), a temporary solution to multi-language support that will let us merge Rust support with minimal changes to DXR, so we don't have to redo those changes when ES lands.
* Welcomed Marcell to the IRC channel. Introduced him.
* Got query pipeline to a should-work state (rejiggered highlight_line() to take single-line content, rewrote the SQL in the trilite filter to be line-based). Began debugging.
* Got the first successful line-based queries working! So far, so good.

## 2014-03-19
* Headed off disaster on a dev-platform thread about permalinking.
* Reviewed and merged [double-slash fix](https://github.com/mozilla/dxr/pull/261/).
* [Delete a custom SQLite collation which no one was using.](https://github.com/mozilla/dxr/commit/9c1cf8ec101aad7b3ada7a08fa5bdf30e5d3f547)
* Review and merge [jumpPosition JS fix](https://github.com/mozilla/dxr/pull/262).
* Review and merge [fix for missing highlighted lines](https://github.com/mozilla/dxr/pull/263).
* Give abbeyj hints about why annotations aren't showing up.
* Got line-based query pipeline laid out, I think. Holy iterators, Batman.

## 2014-03-18
* [Improved speed of the dictionary iterator routine shims in `six` by 20%](https://bitbucket.org/gutworth/six/pull-request/31/select-the-implementations-of-dictionary/diff).
* Tracked down a DXR indexing failure to a bad link in the moz-central tree. Made DXR [tolerate bad symlinks](https://github.com/mozilla/dxr/commit/2a72a0dcb52a7cb6e65b7b28538551ba52da303f).
* Reviewed [double-slash fix](https://github.com/mozilla/dxr/pull/261).
* Huge conference call with abbeyj and nrc about Rust, multi-language support, and future features and UI. We [resolved to land the Rust support ASAP](https://bugzilla.mozilla.org/show_bug.cgi?id=983472#c5), in the dirtiest way possible, turning DXR temporarily into a 2-headed monster which shows C++ filters for one instance and Rust ones for another: no multi-language-at-once support at the moment. Then I'll come along and rewrite everything for ES, and we'll do proper multilanguage support at that time.

My wacky ideas that were validated as not-insane during the call:
* Having a generic id: kind of query. Hiding some of the less-used queries a bit. (https://wiki.mozilla.org/DXR_Query_Language_Refresh)
* Result mixing and interactive filtering (https://wiki.mozilla.org/DXR_Result_Mixing)
* Syntax-colored results with the ability to context-click (or something) refs directly therein. (We'll see how useful/annoying the refs are; we don't want them turning into a click minefield. We might limit it to just coloring.)
* We weren't able to come up with anything unrepresentable or unqueryable in ES, though ES doesn't magically remove the problem of having to come up with DB representations for each new language's stuff.
* We really want a cleaner, better documented plugin API.


## 2014-03-17
* Reviewed [port of docs to Sphinx](https://github.com/mozilla/dxr/pull/260). [DXR docs are now on readthedocs.org.](http://dxr.readthedocs.org/)
* [Responded](https://bugzilla.mozilla.org/show_bug.cgi?id=983472#c4) to nrc's Rust plans.
* Got a pipeline sketched out for turning our new one-SQL-query query engine's results into something useful.

## 2014-03-14
* Cleaned up and merged the upgrade to Saucy, the upgrade to clang/LLVM 3.3, deploy-time building of the nunjucks templates, the removal of Puppet.
* Troubleshot deployment with fubar. It was just that it was using the deploy script out of the deployed version, which didn't know to run `make templates`. Making one more commit fixed it. Need to finish Shiva.
* Responded to nrc's design proposal about multi-language querying: https://bugzilla.mozilla.org/show_bug.cgi?id=983472#c2.

## Weekly Highlights
* DB connection methods are unified (alberskib)
* There's one utility module instead of two.
* Rewrote full-text indexing and HTML building to use line-based indices.
* Reviewed and merged [fix for reloads on anchor clicks](https://github.com/mozilla/dxr/pull/253).
* Merged [multi-line selection](https://github.com/mozilla/dxr/pull/254).
* Wrote [Q2 goals](https://etherpad.mozilla.org/webeng-q22014).
* Came up with [lots of other concrete near-future features ES lets us do](https://wiki.mozilla.org/DXR_Storages#Elasticsearch).
* Rewriting query machinery to do line-based querying.

## 2014-03-12
* Merged [multi-line selection](https://github.com/mozilla/dxr/pull/254).
* Landed [DB connection method merging](https://github.com/mozilla/dxr/pull/248). Merged our 2 redundant utility modules and killed a dead logging routine.
* Wrote [Q2 goals](https://etherpad.mozilla.org/webeng-q22014).
* Came up with [lots of other concrete near-future features ES lets us do](https://wiki.mozilla.org/DXR_Storages#Elasticsearch).

## 2014-03-11
* Reviewed [multi-line selection](https://github.com/mozilla/dxr/pull/254) one more (last?) time.
* Designed line-based search queries.

## 2014-03-10
* Reviewed [DB connection method merging](https://github.com/mozilla/dxr/pull/248) again.
* Reviewed and merged [fix for reloads on anchor clicks](https://github.com/mozilla/dxr/pull/253).
* Reviewed [multi-line selection](https://github.com/mozilla/dxr/pull/254).

## 2014-03-07
* Rewrote full-text indexing and HTML building to use line-based indices. At a should-work state.
* Worked on rewriting full-text search to use line-based indices.

## 2014-03-06
* Worked on line-based search on SQLite.

## Weekly Highlights
* Released peep 0.9.1.
* Shopped for suitable ES index structures for line-based searching.
* Made a [backend storage pro/con matrix](https://wiki.mozilla.org/DXR_Storages#Pro.2FCon_Matrix). Looked at how clang indexer works and whether it would be hard to port to ES (no). Fought with sorting by file path in ES parent-child schema (space-intensive).
* Decided to first implement line-based searching on top of SQLite, since that unearths the fewest devils we don't know. After we ship that, we can circle back and pick up ES, after that's had more of a chance to bake in my head.

## 2014-03-05
* Reviewed SQLite connector merging again.
* Reviewed [line-highlighting PR](https://github.com/mozilla/dxr/pull/250/).
* Reviewed [overlapping operator overload ref patch](https://github.com/mozilla/dxr/pull/251).
* Made a [backend storage pro/con matrix](https://wiki.mozilla.org/DXR_Storages#Pro.2FCon_Matrix). Looked at how clang indexer works and whether it would be hard to port to ES (no). Fought with sorting by file path in ES parent-child schema (space-intensive).
* Decided to first implement line-based searching on top of SQLite, since that unearths the fewest devils we don't know. After we ship that, we can circle back and pick up ES, after that's had more of a chance to bake in my head. It's hard to estimate how long an ES port may take, so it'd be nice to ship something in the interrim. Brought the Storages page [up to date with the current state of my implementation](https://wiki.mozilla.org/DXR_Storages#Challenge:_Fast_Regex_Matching) of regex trigram extraction.

## 2014-03-04
* Talked about peep 0.9.1 at the Webdev Extravaganza.
* Looked for an ES index structure that let us do compound by-line searches that also filter by file attributes.
    **Parent-child** queries look good. I got a proof of concept query that filters both on attributes of parents and children and returns the interesting children.

## 2014-03-03
* Helped syst3mw0rm (new user) get his Vagrant box working.
* Advised jamon (new contrib) on the shift-to-select-multiple-lines bug.
* Looked for an ES index structure that let us do compound by-line searches that also filter by file attributes.
    **Nested docs** aren't great. We can do the queries we need, but we can't get the results we need: there's never any indication which children (lines) contributed to the parent's matching. They are thinking about this for the future, however: https://github.com/elasticsearch/elasticsearch/issues/3022. Also, highlighting doesn't work on inner objects, though it wouldn't be too much trouble to redo that app-side.

## 2014-02-28
* Reviewed [DB connection method consolidation](https://github.com/mozilla/dxr/pull/248).
* Reviewed and merged [some puppet tidying](https://github.com/mozilla/dxr/pull/249).
* Released peep 0.9.1.

## Weekly Highlights
### DXR and ES
* Added a [tentative roadmap](https://wiki.mozilla.org/DXR_Storages).
* Talked to the Lucene experts at ES. Came up with [a crazy way to use ES in DXR](https://wiki.mozilla.org/DXR_Storages). Made some pro/con lists of various storages.
* Floated ES to DXR contributors. Java is One More Darn Thing, but people seem pretty on board. (Removing trilite is One Less Darn Thing, so it balances out.)
* Put fubar on to figuring out where we can find an ES tenancy (ours or shared).
* Learned a frightening amount about Python's regex implementation.
* Started building regex trigram extractor so we can do fast regex searches on ES.
* After trying to make sense of the output of Python's internal regex parser, decided it would be less work (and, as a bonus, more future-proof) to write my own. Worked on that. Lucene takes slightly different regex syntax than the civilized world, so let's take the normal syntax and emit the Lucene one behind the scenes.
* Got custom regex parser working.
* Got basic regex string extraction working. Cleverness to come.

### Other DXR stuff
* Showed off DXR at the project meeting: new UI and comm-central indexing.
* Posted a brief sketch of possible [future search-result-mixing behavior](https://wiki.mozilla.org/DXR_Result_Mixing).
* Basically approved the approach on [SQLite connection method merging](https://bugzilla.mozilla.org/show_bug.cgi?id=941860#c4).
* Welcomed intern Marcell. Gave him some reading.
* Reviewed again and merged https://github.com/mozilla/dxr/pull/246 (tree ordering).
* [Fixed the JS querystring param-parsing regex](https://github.com/mozilla/dxr/commit/174dc7721c938f844f165e6b89befeb625407ae4).
* Fixed a [JS type error](https://github.com/mozilla/dxr/commit/ef18d8397d34ad43f9e42e30be0422dc665e99d5) that was causing the direct-search bubble to not appear for empty files.
* Fixed a prod config problem that was making comm-central the default tree.

## 2014-02-27
* Worked on basic trigram-extracting visitor.
* Got basic string extraction happening and boolean trees built.

## 2014-02-26
* Got custom regex parser working.
* Worked on basic trigram-extracting visitor.

## 2014-02-25
* Decided to go with the FREE trigram extraction method first, so we can get something working sooner. We can go full-on Cox later if needed.
* Fixed a prod config problem that was making comm-central the default tree.
* After trying to make sense of the output of Python's internal regex parser, decided it would be less work (and, as a bonus, more future-proof) to write my own. Worked on that. Lucene takes slightly different regex syntax than the civilized world, so let's take the normal syntax and emit the Lucene one behind the scenes.

## 2014-02-24
* DXR and ES
 * Added a [tentative roadmap](https://wiki.mozilla.org/DXR_Storages).
 * Floated the idea to DXR contributors. Java is One More Darn Thing, but people seem pretty on board. (No trilite is One Less Darn Thing, so it balances out.)
 * Put fubar on to figuring out where we can find an ES tenancy (ours or shared).
* Showed off DXR at the project meeting: new UI and comm-central indexing.
* Fixed a [JS type error](https://github.com/mozilla/dxr/commit/ef18d8397d34ad43f9e42e30be0422dc665e99d5) that was causing the direct-search bubble to not appear for empty files.
* [Fixed the JS querystring param-parsing regex](https://github.com/mozilla/dxr/commit/174dc7721c938f844f165e6b89befeb625407ae4).
* Reviewed again and merged https://github.com/mozilla/dxr/pull/246 (tree ordering).
* Started building regex trigram extractor so we can do fast regex searches on ES.

## 2014-02-21
* Learned a frightening amount about Python's regex implementation.
* Talked to the Lucene experts at ES. Came up with [a crazy way to use ES in DXR](https://wiki.mozilla.org/DXR_Storages). Made some pro/con lists of various storages.
* Welcomed Marcell. Gave him some reading.
* Basically approved the approach on [SQLite connection method merging](https://bugzilla.mozilla.org/show_bug.cgi?id=941860#c4).
* Reviewed [tree-sorting](https://github.com/mozilla/dxr/pull/246) again.

## 2014-02-20
* Made a backward-compatibility fix so we can deploy our XSS fix despite a failing comm-central build.
* Got Bruno Schneider started on some easy bugs.
* Chased [wrong/confusing callers: behavior](https://bugzilla.mozilla.org/show_bug.cgi?id=969748).
* Chased broken comm-central build. Turns out it will take care of itself; it's a bug upstream due to disagreeing c-c and m-c heads.
* Figured out what to do about [search result link behavior](https://bugzilla.mozilla.org/show_bug.cgi?id=965649#c2).
* Reviewed https://github.com/mozilla/dxr/pull/246#issuecomment-35667326 a bit more.
* Posted a brief sketch of possible [future search-result-mixing behavior](https://wiki.mozilla.org/DXR_Result_Mixing).
* Started first test implementation of line-based searching.

## Weekly Highlights
* Push UI branch into production! [Release announcement](https://blog.mozilla.org/webdev/2014/02/07/dxr-gets-a-huge-ui-refresh/)
* comm-central is now indexing! (fubar)
* Try to upgrade Vagrant box to Saucy for about 16 reasons, including nodejs support and packaged LLVM. Works great locally but fails on CI. Here be yaks.
* Lots of UI tweaks:
 * Single-line layout (Schalk)
 * Menu scrolling (Schalk)
 * Spinner during search requests
 * [Remove spurious padding around anchors in file views' code](https://bugzilla.mozilla.org/show_bug.cgi?id=969887).
 * [Keep code from jumping to the right when a line number is clicked](https://bugzilla.mozilla.org/show_bug.cgi?id=969884).
 * Do nav panel hiding (and showing) server-side, which means we no longer have to wait for the whole page to draw to see the nav. Speed up the open/close transitions as well. Remove some unnecessary code. This solves the big bug Taras was having where most of his nav pane was missing.
 * Make ARIA attrs actually update.
 * Reviewed and merged [case-sensitive context menu search](https://github.com/mozilla/dxr/pull/241).
 * Make alignment of line numbers and lines of code more elegant. It was really a mess, and it's amazing it worked at all. Tighten up line height in file views a little, too. Also, now you can copy and paste code out of file views without skipped lines creeping in.
 * Case-insensitive box now holds its state from page load to page load (somebody else)
 * [Made the no-results message more subtle.](https://bugzilla.mozilla.org/show_bug.cgi?id=965650)
 * [Finished implementing the bubble and moved error messages and all-results link to it.](https://bugzilla.mozilla.org/show_bug.cgi?id=972947)
 * [Autofocus the query field at the root of each tree (only).](https://github.com/mozilla/dxr/commit/b3a1cce5aa0f46e0f61602644c2153ab608e207e).
* Made our [new roadmap](https://wiki.mozilla.org/DXR_Roadmap). Crossed out finished items on https://wiki.mozilla.org/DXR_UI_Refresh.
* Accidentally came up with the beginnings of a UI plan for search-result-type mixing: smarter, wider behavior for free searches.
* Started exploring line-based searching.
* Fixed a big ol' XSS.

## 2014-02-19
* Fixed [a security bug](https://bugzilla.mozilla.org/show_bug.cgi?id=974626).
* [Held hands](https://github.com/mozilla/dxr/pull/246) with a new contrib.

## 2014-02-18
* [Replied](https://bugzilla.mozilla.org/show_bug.cgi?id=969873) [to](https://bugzilla.mozilla.org/show_bug.cgi?id=973588) [several](https://bugzilla.mozilla.org/show_bug.cgi?id=972430) [bugs](https://bugzilla.mozilla.org/show_bug.cgi?id=941860).
* [Autofocus the query field at the root of each tree (only).](https://github.com/mozilla/dxr/commit/b3a1cce5aa0f46e0f61602644c2153ab608e207e).
* [Remove a bunch of unused Jinja blocks and markup from the templates.](https://github.com/mozilla/dxr/commit/https://github.com/mozilla/dxr/commit/6fe4ea3ca312d2d10177a6dc4eaf9dcbe031bc9d)
* Horror of horrors: trilite is a virtual table, with its schema hard-coded. I can't just add a "line" column.

## 2014-02-14
* We decided to index comm-central as if building Thunderbird, not SeaMonkey. The overlap is huge—only 16 files not intersecting—and Thunderbird gets more use and more development.
* [Moved the indirect-results link to the bubble](https://bugzilla.mozilla.org/show_bug.cgi?id=970489) so it isn't immediately hidden by the jump to the found anchor.
* [Finished implementing the bubble and moved error messages to it.](https://bugzilla.mozilla.org/show_bug.cgi?id=972947)
* Started exploring line-based searching.
* Accidentally came up with the beginnings of a UI plan for search-result-type mixing: smarter, wider behavior for free searches.
* [Made the no-results message more subtle.](https://bugzilla.mozilla.org/show_bug.cgi?id=965650)

## 2014-02-13
* Polished and merged patch to [preserve value of Case-sensitive checkbox](https://bugzilla.mozilla.org/show_bug.cgi?id=961840).
* Tried to repro a nav panel scrolling bug. Nope.
* Made the [error bubble](https://people.mozilla.org/~erose/error-bubble.png) in CSS.
* comm-central is partially (just seamonkey) indexed on stage. (fubar)

## 2014-02-12
* Fixed [file size misreporting](https://bugzilla.mozilla.org/show_bug.cgi?id=965773) in directory listings.
* [Pin the nav pane](https://github.com/mozilla/dxr/commit/060d377bb5382481a3f2abdfcb9a0b652e9944ec). Yay, CSS calc.
* Interviewed an intern.
* Reviewed [patch](https://github.com/mozilla/dxr/pull/243) saving the value of the case-sensitive checkbox from page load to page load.

## 2014-02-11
* It looks like my work on the nav pane yesterday accidentally fixed [the nav pane](https://bugzilla.mozilla.org/show_bug.cgi?id=965659). Told Taras.
* Reviewed patch saving the value of the case-sensitive checkbox from page load to page load.
* Fix bug wherein nav panel couldn't be fully collapsed.
* Now you can copy and paste code out of file views without skipped lines creeping in.
* Make alignment of line numbers and lines of code more elegant. It was really a mess, and it's amazing it worked at all. Tighten up line height in file views a little, too.
* Chased [nav pane missing links](https://bugzilla.mozilla.org/show_bug.cgi?id=965659).
* Made the [DXR roadmap](https://wiki.mozilla.org/DXR_Roadmap).
* [Responded to Reed](https://groups.google.com/d/msg/mozilla.dev.platform/_c4LkMm_CLQ/p1ggJdxHbf8J).
* Don't let long query text get hidden behind the Filters menu or the spinner.

## 2014-02-10
* Crossed out finished items on https://wiki.mozilla.org/DXR_UI_Refresh, in preparation for making new roadmap.
* Talked to fubar about Switch Tree menu and keeping serial builds for now.
* Reviewed and merged [plugins-from-env-var patch](https://github.com/mozilla/dxr/pull/240).
* Reviewed and merged [case-sensitive context menu search](https://github.com/mozilla/dxr/pull/241).
* [Stop wrapping search-result lines](https://bugzilla.mozilla.org/show_bug.cgi?id=968368).
* Do nav panel hiding (and showing) server-side, which means we no longer have to wait for the whole page to draw to see the nav. Speed up the open/close transitions as well. Remove some unnecessary code.
* Make ARIA attrs actually update.

## 2014-02-08
* Added a spinner to indicate when a search request is in progress.
* Keep the Filters menu from falling out of the query field when the window is narrower than 320px.
* Merge filters.html with layout.html. That's the only place it's used.
* Noticed at 2am that the root page of DXR was redirecting to a 404 due to a bad config file. Burrowed into the server and fixed that.
* [Remove spurious padding around anchors in file views' code](https://bugzilla.mozilla.org/show_bug.cgi?id=969887).
* [Keep code from jumping to the right when a line number is clicked](https://bugzilla.mozilla.org/show_bug.cgi?id=969884).

## 2014-02-07
* Wrote [a release announcement for the DXR UI branch](https://blog.mozilla.org/webdev/2014/02/07/dxr-gets-a-huge-ui-refresh/)!
* Tagged a bunch of bugs "easy" to handle the influx of new contribs after the big release.

## 2014-02-06
* Merged [Lonnen's Vagrant compatibility patch](https://github.com/mozilla/dxr/pull/237).
* Approved Schalk's [single-line-layout patch](https://github.com/mozilla/dxr/pull/235).
* Approved Schalk's menu-scrolling patch.
* Chased Vagrant/Saucy misbehavior all over the map. Finally gave up, checked the compiled nunjucks templates into source control, and pushed that. So we'll need to remember to recompile manually after changing HTML for awhile, and we'll need to install npm, the node modules, and run `grunt precompile` on the host machine, because the guest is too old. Onward we go, right through the crash barriers!
* Push UI branch into production!

## Weekly Highlights
* Interviews galore
* Reviewed a dozen things
* Made the Filters menu, documented all the filters
* Start using peep for deployment.
* Released [peep 0.9](https://pypi.python.org/pypi/peep/).
* Fixed many UI bugs.
* Researched how to repeatably install Node dependencies. Found [lockdown](https://github.com/mozilla/npm-lockdown), which the Identity team wrote. Set it up on the VM.
* Redid most of our VM and CI infra so we can deploy this npm stuff.
* Designed [a place to put error messages](https://people.mozilla.org/~erose/error-bubble.png) and a spinner.

## 2014-02-05
* Reviewed [first-line-checkbox](https://github.com/mozilla/dxr/pull/235) patch.
* Designed [a place to put error messages](https://people.mozilla.org/~erose/error-bubble.png) and a spinner.
* Beat the tar out of https://github.com/mozilla/dxr/pull/234 cum https://github.com/mozilla/dxr/pull/236. Shaved a dozen yaks:
 * Nunjucks does sync calls if you don't compile your templates, causing us to lose keystrokes in the query field.
 * The template compiler needs Grunt to run it.
 * Grunt is 32MB of npm packages and needs to be fetched securely at deploy time, so we need npm-lockdown.
 * Grunt needs a newer node than is available on our Vagrant box's OS.
 * A newer OS on the Vagrant box no longer works with the LLVM we've been downloading.
 * Puppet freezes when doing `vagrant up` in the new OS.
 * So now we have...
    * Template compilation at deploy time
    * npm support in the makefile and deploy script
    * npm-lockdown to authenticate the npm downloads
    * Saucy on the Vagrant VM, complete with stock LLVM and clang packages
    * LLVM and clang 3.3 (up from 3.2)
    * Use of peep rather than pip on the VM
    * Simple, shell-script-based provisioning on the VM instead of a Puppet setup 3 times as long

## 2014-02-04
* Researched how to repeatably install Node dependencies. Found [lockdown](https://github.com/mozilla/npm-lockdown), which the Identity team wrote.
* Start using peep for deployment.
* [Remove Python 2.6 setup](https://bugzilla.mozilla.org/show_bug.cgi?id=829854) from the Vagrant box, mostly just as an arbitrary commit to test the new peep-based deployment.
* Released [peep 0.9](https://pypi.python.org/pypi/peep/).
* Fixed [bug wherein copied paths were full of extraneous spaces](https://bugzilla.mozilla.org/show_bug.cgi?id=965522).
* Filed a few more [UI](https://bugzilla.mozilla.org/show_bug.cgi?id=968020) [nits](https://bugzilla.mozilla.org/show_bug.cgi?id=968017) and did ticket gardening.

## 2014-02-03
* Reviewed, patched, and merged nrc's [URL-updating-as-you-type patch](https://github.com/mozilla/dxr/pull/232). That fixes 2 old bugs. Woohoo!
* [Finished Filters menu](https://github.com/mozilla/dxr/commit/c3d53bfeefec007430ad9d41d756f7471ce8c029). Figured out what all the filters do and write one-liner docs for the menu.
* [Restyled the menus](https://github.com/mozilla/dxr/commit/3bb968a887668a350b9390f303a1fc2770dc55ba).
* [Reordered the filters for easier use](https://github.com/mozilla/dxr/commit/13374184bed9bd4a60a5c5a7d00328d1af987c4f).
* Turned off autocomplete in the search field. It was obscuring search-as-you-type results.
* Gave the case-sensitivity checkbox an accesskey.

## 2014-01-31
* Reviewed the [URL-update-on-search pull](https://github.com/mozilla/dxr/pull/232), finding an infinite load loop.
* Re-reviewed [anchor-scrolling-into-view patch](https://github.com/mozilla/dxr/pull/233).
* Reviewed other things.
* Got the Filters menu generating dynamically. Next, writing a one-liner doc for each filter.
* The Filters menu shouldn't have checkmarks. Removed them.

## 2014-01-30
* Reviewed [anchor-showing](https://github.com/mozilla/dxr/pull/233).
* 2 intern interviews
* Submitted OSCON tutorial proposal with Laura.

## Weekly Highlights
* New [DXR blog article](https://blog.mozilla.org/webdev/2014/01/16/dxr-gets-more-correct-less-case-sensitive/).
* Preparing to take UI branch live:
 * Added description to config and Switch Tree menu. Request-time trees key is now dict-like.
 * Restore context menus in search results. (Schalk)
 * [Made entire rows of folder-contents tables clickable](https://github.com/erikrose/dxr/commit/a440db92fc7ce865a58df9e647d82522316d130f) so hover highlight isn't misleading. That was harder than it looks.
 * Diagnosed and filed stage instance build failure. Fubar also increased the frequency of the builds to every 6 hours.
 * Made many, many [UX polishings](https://github.com/mozilla/dxr/pull/231), far beyond that link. Redid color scheme. Condensed code. 
 * Tons of ticket gardening. [Many](https://bugzilla.mozilla.org/show_bug.cgi?id=965522) [UI](https://bugzilla.mozilla.org/show_bug.cgi?id=965665) [nits](https://bugzilla.mozilla.org/show_bug.cgi?id=965652) [filed](https://bugzilla.mozilla.org/show_bug.cgi?id=965650).

## 2014-01-29
* Tons of ticket gardening. [Many](https://bugzilla.mozilla.org/show_bug.cgi?id=965522) [UI](https://bugzilla.mozilla.org/show_bug.cgi?id=965665) [nits](https://bugzilla.mozilla.org/show_bug.cgi?id=965652) [filed](https://bugzilla.mozilla.org/show_bug.cgi?id=965650).
* Did QA on the UI branch. Found some [blockers](https://bugzilla.mozilla.org/show_bug.cgi?id=965659).
* Much UI polish. Such usabilty. Wow.
* Reviewed https://github.com/mozilla/dxr/pull/229 again again. Got it merged.
* Seth Fowler wants to contribute. He's rewriting our indexing pipeline to use a local socket instead of blowing out GB of CSVs. That will let us build our SQL DB in parallel with running clang, saving indexing time. He also has incremental builds working in his own indexing project.
* Warned fubar that more trees are coming within a week.

## 2014-01-28
* Fixed index controller to tolerate new dict-like tree config.
* Review https://github.com/mozilla/dxr/pull/229 again.

## 2014-01-27
* Review [history-pushing for search-as-you-type](https://github.com/mozilla/dxr/pull/232). Suggested a dwell delay.
* Landed [my UX polishings](https://github.com/mozilla/dxr/pull/231) and made some more.
* Diagnosed and filed stage instance build failure. Stage should be working again in 2 hours. Fubar also increased the frequency of the builds to every 6 hours.
* Merged 2 redundant multi-tree test fixtures.
* Fixed the MANIFEST to compensate for my moving the templates around. That should fix another stage instance-build failure.

## 2014-01-24
* [Made entire rows of folder-contents tables clickable](https://github.com/erikrose/dxr/commit/a440db92fc7ce865a58df9e647d82522316d130f) so hover highlight isn't misleading. That was harder than it looks.

## 2014-01-23
* Worked on OSCON proposal with Laura.
* Reviewed [a django-tidings fix for Django 1.5](https://github.com/erikrose/django-tidings/pull/18).
* Reviewed [results contextual menu PR](https://github.com/mozilla/dxr/pull/229).
* Polished and filed [a PR for my first round of UX polish](https://github.com/mozilla/dxr/pull/231).

## 2014-01-20 through 2014-01-22
* DashCon. Learned some D3. Redesigned visualization of arewestableyet.com. Invented re-leveling stream graphs with Mythmon.

## 2014-01-17
* Did a surprise interview.
* Added description to Switch Tree menu.
* Pinned all the npm dependencies.

## 2014-01-16
* Gave Laura my old ES preso files so we can jam on them later.
* Wrote [a DXR blog article](https://blog.mozilla.org/webdev/2014/01/16/dxr-gets-more-correct-less-case-sensitive/).

## Weekly Highlights
* Figured out what to do with npm modules. They're 21MB, so I'd rather not check them into the tree; that would triple its size. Figured out how to install them from a repo reasonably repeatably in production.
* Factored out 5 repeats of the Switch Tree menu markup. Unify client- and server-side template folders. Removed the last vestiges of custom-template support, simplifying config system.
* Supported nrc's work on Rust analysis.
* Reviewed and merged:
 * Infinite scrolling
 * Distinguishing between identically named functions in different anonymous namespaces
 * Fix for a NameError when a plugin is erroneously both enabled and disabled

## 2014-01-15
* Reviewed [direct-result-link patch](https://github.com/mozilla/dxr/pull/227).
* Remediated bad merge of grunt patch.
* Reviewed [Socorro patch to no longer limit to 10 results in auto emails](https://github.com/mozilla/socorro/pull/1796).
* [Fix](https://github.com/mozilla/dxr/commit/58b797706447489dc2b17cad0da7ac4fd8dba30f) the indexing run I broke.
* [Destroy one last repetition of the Switch Tree markup.](https://github.com/mozilla/dxr/pull/228) Unify client- and server-side templates. Remove the last vestiges of custom-template support.

## 2014-01-14
* Another 2 rounds of review for [infinite scrolling](https://github.com/mozilla/dxr/pull/224). Merged!
* [Stop repeating the markup for the Switch Tree menu 4 times.](https://github.com/mozilla/dxr/commit/fa2a81a10cde03d9fb9332967ad6960ee2257464)
* Merge [fix for a NameError when a plugin is erroneously both enabled and disabled](https://github.com/mozilla/dxr/pull/225).
* Noted bugs in the UI branch about [direct results](https://bugzilla.mozilla.org/show_bug.cgi?id=959858) and [state squirreling](https://bugzilla.mozilla.org/show_bug.cgi?id=959756).

## 2014-01-13
* Cleaned up after 10.9 update over the weekend. Upgraded Vagrant and Virtualbox, and that seemed to do it.
* Reviewed [infinite scrolling](https://github.com/mozilla/dxr/pull/224).
* Reviewed [patch to distinguish between anonymous namespaces in different files](https://github.com/mozilla/dxr/pull/223).
* Helped nrc chase down a trilite error message while working on his Rust integration.

## 2014-01-10
* Factored repeated Switch Tree menu out of file and folder listings. Removed an unused copy from layout.html.
* Tweaked a little JS.

## 2014-01-09
* Planned a way to verifiably install a repeatable set of node modules in production. (There's this lousy "scripts" directive that allows for arbitrary code execution at install time: https://npmjs.org/doc/misc/npm-scripts.html. So mere post-installation hash validation won't work. However, npm caches all downloaded packages in ~/.npm, so we're actually vulnerable to malicious package sources only the first time we fetch them. From then on, everything just comes off the local disk, and nothing even hits the network. It may be good enough.)
* Requested npm be installed on the DXR admin node.
* Made a few CSS and DRY tweaks.

## Highlights Since 2013-12-06
### DXR ###
* Launched [DXR case-insensitive searching](https://bugzilla.mozilla.org/show_bug.cgi?id=813524)!
* Results now show in alphabetical order by path rather than in random order.
* Lots of UI-branch progress:
 * top-of-tree link (schalk)
 * within-file nav panel (schalk)
 * lots of cosmetics (schalk)
 * [Rewrote result-fetch polling](https://github.com/mozilla/dxr/commit/36b5413aecaacc0e212debe7c7a5432b644a499b).
 * Restoration of the context menu (schalk)
 * Restoration of line highlighting (schalk)
* Merged [fix for span-inside-anchor context menus](https://github.com/mozilla/dxr/pull/211).
* Support non-utf-8 encodings of source files. (abbeyj)
* Expose values of constants in a mouseover. (abbeyj)
* Merged [JS preprocessor syntax coloring](https://github.com/mozilla/dxr/pull/195).
* Filed [bug to upgrade Vagrant on Jenkins](https://bugzilla.mozilla.org/show_bug.cgi?id=951824), which has made our test runs much more reliable.
* Implemented `parallel` controller for multi-tree switching.
* Introduce `override` and `overridden` queries. (abbeyj)
* Implemented an actual parser for queries. Design doc: https://wiki.mozilla.org/DXR_Query_Language_Refresh. Consequently refactored a lot of the filter machinery.
* Reduced and filed [a trilite infinite-looping bug](https://github.com/jonasfj/trilite/issues/6). Then Jonas fixed it.
* [Chased](https://bugzilla.mozilla.org/show_bug.cgi?id=953359#c1) the DXR-not-deploying bug a bit. Now it's fixed, thanks to fubar.
* We are [on a user-pleasing path]((https://bugzilla.mozilla.org/show_bug.cgi?id=956849#c2)) with our line-based query plans.
* Support the just-released LLVM 3.4. (abbeyj)
* Merged [nick's line-number direct-search shortcut](https://github.com/mozilla/dxr/pull/197).
* Came up with an expedient solution to [macro multiple-entry bug](https://bugzilla.mozilla.org/show_bug.cgi?id=956855).

### Socorro and Shove ###
* Reviewed the humongous [Socorro ES auto-emailer rewrite](https://github.com/mozilla/socorro/pull/1727).
* Reviewed the [Shove heartbeat receiver](https://github.com/mozilla/captain/pull/21/files) and the [Captain heartbeater](https://github.com/mozilla/captain/pull/21).
* Gave Lonnen feedback on [Socorro build process changes](https://github.com/mozilla/socorro/pull/1773).

## 2014-01-08
* Merged [nick's line-number direct-search shortcut](https://github.com/mozilla/dxr/pull/197).
* Merged fix for showing Switch Tree menu when only one tree.
* Gave Lonnen feedback on [Socorro build process changes](https://github.com/mozilla/socorro/pull/1773).
* Came up with an expedient solution to [macro multiple-entry bug](https://bugzilla.mozilla.org/show_bug.cgi?id=956855).

## 2014-01-07
* Filed [a regression about context menus on search result paths](https://bugzilla.mozilla.org/show_bug.cgi?id=957168).
* Updated the Webdev Extravaganza corner of the wiki for 2014. Scheduled the next meeting for next Tuesday.
* Replied to replies on https://github.com/mozilla/socorro/pull/1727. That concludes the review.
* Review [filter menu alignment](https://github.com/mozilla/dxr/pull/219).
* Talked with nrc a lot. Reviewed [his line-number pull](https://github.com/mozilla/dxr/pull/197) and talked about how to support new direct-search behaviors in the future without making all searches slower and slower due to added queries.
* Reviewed abbeyj's patch adding support for LLVM 3.4, released today.

## 2014-01-06
* [Chased](https://bugzilla.mozilla.org/show_bug.cgi?id=953359#c1) the DXR-not-deploying bug a bit.
* Replied to Ehsan, who made me feel good by confirming [our roadmap is in the right direction](https://bugzilla.mozilla.org/show_bug.cgi?id=956849#c2).

## 2014-01-03
* Merged master into ui again, to pick up abbeyj's overrides filters.
* Registered for Canadian border crossing for PyCon.
* Correspondeded with jonasaf about trilite bug fixes.

## 2014-01-02
* Finished DXR's new query parser and consequent minor refactoring of the filter machinery.
* Reduced and filed [a trilite infinite-looping bug](https://github.com/jonasfj/trilite/issues/6).
* Reformat and move the query language refresh design doc to https://wiki.mozilla.org/DXR_Query_Language_Refresh.
* Closed [several](https://bugzilla.mozilla.org/show_bug.cgi?id=749558) [old](https://bugzilla.mozilla.org/show_bug.cgi?id=882302) [bugs](https://bugzilla.mozilla.org/show_bug.cgi?id=708588).

## 2013-12-19
* Reviewed abbeyj's [overridden methods patch](https://github.com/mozilla/dxr/pull/215).
* Worked on new query parser.
* Interviewed an internship candidate and wrote up evaluation.

## 2013-12-18
* Reviewed the [Shove heartbeat receiver](https://github.com/mozilla/captain/pull/21/files) and the [Captain heartbeater](https://github.com/mozilla/captain/pull/21).
* Reviewed [line-highlighting](https://github.com/mozilla/dxr/pull/214).
* Merged [fix for span-inside-anchor context menus](https://github.com/mozilla/dxr/pull/211).
* Reviewed [fix for syntax highlighting, line spacing, search bar pinning, and line wrapping](https://github.com/mozilla/dxr/pull/216).
* Filed [bug to upgrade Vagrant on Jenkins](https://bugzilla.mozilla.org/show_bug.cgi?id=951824), which should make our test runs more reliable.
* Implemented `parallel` requests for multi-tree switching.

## 2013-12-17
* Book PyCon hotel.
* Reviewed Schalk's tree-selector patch. Helped him find the correct template vars to use.
* Reviewed and merged jonasac's patch to make the DXR VM install nose.
* Reviewed the horrific https://github.com/mozilla/socorro/pull/1727.

## 2013-12-16
* Registered for PyCon 2014.
* Put up a multi-tree DXR instance for Schalk to test against.
* Reviewed and merged [JS preprocessor syntax coloring](https://github.com/mozilla/dxr/pull/195).
* Merged [patch to not return 404s at the roots of trees](https://github.com/mozilla/dxr/pull/209).
* Reviewed [patch to fix context menu](https://github.com/mozilla/dxr/pull/211).

## 2013-12-13
* Unscrew the ui branch in git. Help Schalk merge pull 208.
* Okayed abbey to merge constant-hovering and new dxr-serve options.
* [Rewrote result-fetch polling on the ui branch](https://github.com/mozilla/dxr/commit/36b5413aecaacc0e212debe7c7a5432b644a499b).
* [Merged master onto ui](https://github.com/mozilla/dxr/commit/0fce332158e0a6847a7dcf40bd4e5c0734b7542e), mostly for case insensitivity. Had to rewrite case-agnosticism JS for jQuery etc., but it came out so sparkly clean.

## 2013-12-12
* Reviewed:
 * [encoding patch](https://github.com/mozilla/dxr/pull/165)
 * [constant-hinting patch](https://github.com/mozilla/dxr/pull/167)
 * [dev-server options patch](https://github.com/mozilla/dxr/pull/207)
 * [enormous UI clean-up patch](https://github.com/mozilla/dxr/pull/208)
 * [redirect patch](https://github.com/mozilla/dxr/pull/209)
* Fixed a simple potential DOS attack.

## 2013-12-11
* With fubar, get trilite *really* updated, and put case-insensitive version of DXR live.
* Meetings, phone screen, more meetings

## 2013-12-10
* With fubar, chased down nondeployment of case-insensitivity this morning to a build script bug. He's fixing and re-running. He's also working on parallel tree-building.
* Unpacked new FxOS phone. Flashed 1.2 nightly.
* Reviewed Schalk patches:
 * [top-of-tree link](https://github.com/mozilla/dxr/pull/194)
 * [JSON parse error](https://github.com/mozilla/dxr/pull/203)
 * [nav pane](https://github.com/mozilla/dxr/pull/205)
 * [non-AJAX search results cosmetics](https://github.com/mozilla/dxr/pull/203)
* Talked over various new UI things with nrc. He likes the latest wireframes, which is good, because that's what we're doing. ;-) We also discussed some future crazy ideas: Balloon Help-style bubbles that surface function defs, stack frame navigators, etc.
* Oriented jonasac on bug 937710.
* Merged nrc's [alphabetical results patch](https://github.com/mozilla/dxr/pull/196).

## 2013-12-09
* Did scale tests of trilite case insensitivity. No user-obvious speed hit on my laptop. Built-in benching doesn't consistently say it's faster or slower. The built-in benching is likely crap. But it feels fine from the front end.
* Chased apparent trilite crashes. Nope, just an re2 done under debug that wouldn't match up with trilite built with `make release`. `cd trilite && make dist-clean && make release`
* Did front-end work for case insensitivity.
* Launched [DXR case-insensitive searching](https://bugzilla.mozilla.org/show_bug.cgi?id=813524)!

## 2013-12-06
* Implemented [trilite case-insensitive matching](https://github.com/jonasfj/trilite/pull/5)! To do: bench it on something huge.
* Reviewed a Schalk style patch.



## Weekly Highlights
* Started work on case-insensitive free-text matching.
* Prompted by thoughts on URL structure, further simplified new DXR UI in a [4th(?) round of wireframes](https://wiki.mozilla.org/DXR_UI_Refresh#Initial_Page).
 * Solved the [tree selector ambiguity problem](https://bugzilla.mozilla.org/show_bug.cgi?id=936492), which should clear up the confusion that came out in user testing. To avoid implementing it twice, Schalk and I decided to make the tree selector part of the UI refit.
 * Made the Advanced Search page unnecessary, saving a fair bit of back-end work. All filters, complete with documentation, will now be available from a drop-down, without leaving the page or sacrificing the text-based query syntax.
* Added some helpful config file options for debugging the build pipeline. (Nick)
* No more generation of a root-level index.html
* Reviewed the world. Lots of little, new features. Lots of traffic on the UI branch.
 * We now redirect from the URL root to the root of the default tree. No more 404 in place of the splash screen. (Schalk)
 * No longer consider uninitialized struct or class members to be var refs, which should clear up some error during build and make search a tad more accurate. (abbeyj)
 * Fixed an off-by-one in annotation position. (abbeyj)
 * Rearranged the UI-branch page to conform to new wireframes. (Schalk)
* Acted the part of Git Guru.

## 2013-12-04
* Reviewed Schalk's big [context menu patch](https://github.com/mozilla/dxr/pull/190).
* Merged new [skip_stages and disable_workers options](https://github.com/mozilla/dxr/pull/190).
* Reviewed [uninitialized reference patch](https://github.com/mozilla/dxr/pull/189), which might eliminate our overlapping-region warnings during build.
* Reviewed [breadcrumb polish](https://github.com/mozilla/dxr/pull/191).

## 2013-12-03
* Reviewed Schalk's scroll-hover perf boost.
* Reviewed skip_stages and disable_workers flag patch.
* Reviewed annotations off-by-one patch.
* Helped abbeyj navigate git to push his first patch as a committer.
* Found out trilite doesn't support case insensitivity. Planned and schemed how to add it, with jonasf.

## 2013-11-28
* Reviewed Schalk's [layout tweaks](https://github.com/mozilla/dxr/pull/185).

## 2013-11-26
* Passed multi-tree UI stuff off to Schalk, who had an especial itch for it.

## 2013-11-25
* Schalk and I both like the new wireframes, so that's the direction we're going.
* Reviewed Schalk's [redirect-from-root patch](https://github.com/mozilla/dxr/pull/183).
* Stopped generating now-unused root-level index.html.
* Worked on multi-tree menu. Gave up on Select2, which won't right-align the menu despite the source code looking like it tries. We don't really want a select anyway. We just want some hidden links.

## 2013-11-22
* Gave URL structure some more thought. This led to a new generation of wireframes which solves the [tree selector ambiguity problem](https://bugzilla.mozilla.org/show_bug.cgi?id=936492), makes the advanced search page unnecessary (thereby solving one URL question and obviating the need for some future back-end work), and binds the search scope and the browse view together more tightly (which people always seem to expect).

## Weekly Highlights
* Abbeyj joins us as a committer, with authority to merge clear-win patches.
* [DXR blog article](https://blog.mozilla.org/webdev/2013/11/14/one-c-tokenizer-too-many-a-dxr-story/).
* Lex .h files as C++ so occurrences of "class" and such get colored.
* No more "l" in line-number anchors: no more mistaking it as a "1"
* Perforce support
* Highlighting of all occurrences of a symbol when you pull up the context menu on one
* Customizability of the bug-mention-recognition regex
* [Linkifying the arguments of macros](https://github.com/mozilla/dxr/pull/162)
* A favicon, so users can find DXR when in a pinned tab
* Lots of work on the UI branch. It's up on [staging](http://dxr.allizom.org/), and we're to the point where I've filed the cosmetics bugs.

## 2013-11-21
* Got Advanced Search re-layout merged in.
* Worked on getting tree selector to work on ui branch. Started reconsidering URLs.

## 2013-11-20
* Reviewed [advanced search layout fix](https://github.com/mozilla/dxr/pull/182) quite a bit. Looked at the state of layout in modern CSS: icky. Picked one of the available (bad) alternatives.
* Chased multi-tree UI bugs.
* [Added a favicon](https://bugzilla.mozilla.org/show_bug.cgi?id=940711) to DXR so users can identify pinned tabs.

## 2013-11-19
* Reviewed Schalk's first merge from master out to the ui branch. Now he knows how to do flying-fish merges.
* Reviewed [a slash fix](https://github.com/mozilla/dxr/pull/181).
* Filed [a JSON parsing bug](https://bugzilla.mozilla.org/show_bug.cgi?id=940406).
* Gave abbeyj commit and the authority to merge clear-win, deploy-ready patches.

## 2013-11-18
* Holy Moco meetings, Batman.
* Represented Socorro at the Crashkill meeting.
* Finished review of https://github.com/mozilla/dxr/pull/162 and asked for a clarification about schema changes.
* Merged [patch to linkify the arguments of macros](https://github.com/mozilla/dxr/pull/162).
* Allow customization of the bug-mention-recognition regex.

## 2013-11-15
* Merged Perforce support.
* Merged thing that highlights all occurrences of a symbol when you pull up the context menu on one.
* Make Vagrant throw one fewer warning on CI.

## 2013-11-14
* Filed about 9 look-and-smell bugs for Schalk.
* Finished writing [blog article](https://blog.mozilla.org/webdev/2013/11/14/one-c-tokenizer-too-many-a-dxr-story/) about getting rid of the C++ tokenizer.

## 2013-11-13
* Wrote DXR blog article.
* Put forth [some ideas](https://bugzilla.mozilla.org/show_bug.cgi?id=938169#c11) about creating auto-maintained documentation of about:conf prefs.

## 2013-11-12
* Reviewed Schalk's live-search PR again. Merged.
* Made sure nrc and espressive are aware of each other; nrc is also doing some front-end work.
* Filed a couple more easy bugs.
* Helped nrc, a new contrib, get set up with Bugzilla.

## 2013-11-11
* Released [django-tidings 0.4](https://pypi.python.org/pypi/django-tidings/), with support for South and Django 1.4 and 1.5.
* Set nrc to reviewing https://github.com/mozilla/dxr/pull/147, which he cares about.
* Fix a few missed "l" occurrences.
* Update to a trilite which fixes an error message's spelling. Discover [deployment process doesn't get new trilites](https://bugzilla.mozilla.org/show_bug.cgi?id=937222).
* Merged a new contrib's fix: remove the easily misreadable "l" from line-number anchors.
* Review Schalk's removal of autofocusing from the search field.
* Review Schalk's live search JS.

## 2013-11-08
* Figured out [why DXR stage doesn't act right](https://bugzilla.mozilla.org/show_bug.cgi?id=924508#c5).
* Merged master into ui branch to pick up format-sensitive deployment script.
* Told ui branch to look for a "ui-0" instance so it'll pick up the ui-branch templates.
* Lex .h files as C++ so occurrences of "class" and such get colored.

## 2013-11-07
* Filed remaining UI tickets for Q4. See the blockers on https://bugzilla.mozilla.org/show_bug.cgi?id=860271.
* Gardened DXR pull requests.
 * Restore Python 2.6 support.
 * Close an old pull about Windows line endings, which are addressed in my big htmlification rewrite.

## Highlights Since 9/27
* Complete rewrite of DXR's source code HTML generation
 * Noticed that DXR was emitting interleaved (non-balanced) tags. A lot. Like 3 </a> without corresponding openers. It was amazing anything was rendering useably. It was certainly throwing off highlighting and clickability of anchors, like in many include directives.
 * Existing implementation was one monolithic function with a whole lot of local state and zero test coverage.
 * Designed algorithm for new, correct translation of interleaved source code regions to balanced HTML. Found a way to do the region interleaving without building a tree to find region intersections. O(n log n) for now. Might be able to move to O(n) if plugins yielded regions in order.
 * New implementation balances tags correctly, supports line-spanning tags (which, it turns out, plugins do presently emit), and decouples plugins from each other—they no longer need to care about what other plugins they're being used with.
 * Windows line endings are now supported.
* Start planning for [support of source code in non-UTF-8 encodings](https://bugzilla.mozilla.org/show_bug.cgi?id=937874).
* Revised UI is coming along.
  * Advanced Search is going to be on a separate page, a la Google, to be translated into a textual query language upon form submission.
  * Posted [first whack at a real query language](https://github.com/erikrose/dxr/blob/query-parser/docs/queries.rst).
* Took some django-tidings patches to integrate South migrations.
* Chased HTML-building bug that's blocking index updates. Narrowed it down to the C++ tokenizer, which existed only to find includes and dated from the pre-clang days. Implemented indexer and htmlifier for C++-side inclusion finding. Lets us find all the non-generated includes we couldn't before, excepting a few macro corner cases.
* Troubleshot a freezing htmlification, which turned out to be an old Pygments. Updated DXR to Pygments 1.6.
* Added support for deployment of schema-revising changes in DXR: updated deployment script to hold for a suitable instance build.
* Ran an Innovation Fair booth at the Summit, yielded many fine ideas from the community. Thanks, all, for your support and brainpower! Added refactored, ranked feedback and the beginnings of Q4 plans and priorities to [the DXR UI Refresh page](https://wiki.mozilla.org/DXR_UI_Refresh#Plans_And_Priorities). Bubbled up top goals.

## 2013-11-06
* Fixed balancing of certain line-spanning tags. We now (spot-checking) emit balanced tags for the whole moz-central codebase.
* Landed the enormous tag-balancing branch. Tomorrow's index should yield actual balanced tags in the markup. Imagine that! An upcoming JS tweak will make them click better as well.

## 2013-11-05
* Got region resolver running over the whole mozilla-central codebase. It doesn't crash. It does misbalance a few tags.

## 2013-11-01
* Tracked down JS bug preventing proper anchor context menus on refs.

## 2013-10-31
* Spent the day with a pencil and paper, chasing corner cases around. Rejiggered region interleaver to use slice indexing. Made HTMLification of line-spanning tags work, by letting Line tags be a casualty of the tag-balancing process and tolerating their misplacement in the HTML builder.
* Began stitching the new interleaver back into the old system.
* Wrote new annotation handling.

## 2013-10-30
* Got the first end-to-end (plugins-to-HTML) test of the region interleaver working.
* Tried to break it.

## 2013-10-29
* Got rid of empty tags pairs.

## 2013-10-28
* Crashkill meeting
* Wrote tests for excising overlapping refs, tolerating overlapping regions, and balancing tags.
* Worked on warding off empty tag pairs in DXR HTML output.

## 2013-10-24
* Coded new interleaved-region algo.
* Had a conversation in #static about trilite and char encodings. Due to the lucky nature of UTF-8, where any >127 byte I were to search for could not, once encoded into UTF-8, possibly match starting on a non-0th octet of a multibyte sequence (because those all have the high-order bit set), we're safe from false positives as long as we...
  * UTF-8 encode all search queries
  * Store only UTF-8 in trilite indices (so we might have to transcode sometimes)
  * Ah, but the extents that come out the index mean bytes rather than chars. So either we have to change that (and teach trilite how to count UTF-8 chars) or do the mapping after the fact.
  * There's also the fun of clang, which emits its offsets in bytes rather than chars (I think).

## 2013-10-23
* Found a way to do the region interleaving without building a tree. Could do O(n) if plugins yielded regions in order.
* Designed algorithm for new, correct translation of interleaved source code regions to HTML.
* Wrote reply about True Cloud use cases.

## 2013-10-22
* Shopped for [interval tree](http://pythonhosted.org/Banyan/) implementations.
* Designed algorithm for new, correct translation of interleaved source code regions to HTML.
* More Schalk/UI interaction. Decided to go with a separate page for Advanced Search.

## 2013-10-21
* Chased a (longstanding?) DXR bug that's causing it to emit interleaved tags.
* Talked with Schalk about UI refit.

## 2013-10-18
* Wrote up 8K of "true cloud" use cases.
* Took some django-tidings patches to integrate South migrations.
* Fixed a small uninitialized-read bug in the clang inclusion handler.

## 2013-10-17
* Talked over Advanced Search ideas with Schalk. Sent him my mockups.
* Implemented indexer and htmlifier for C++-side inclusion finding.
* Troubleshot a freezing htmlification, which turned out to be an old Pygments. Updated DXR to Pygments 1.6.
* Flush logs more often so we can track down bugs in htmlifiers more easily in the future.
* Figured out what was wrong with VirtualBox: it's a combination of NFS and, apparently, 10.8.5. Removed NFS from DXR's Vagrantfile so others don't suffer my fate.
* Pushed the big fix for the broken build. We'll see if it works tomorrow morning like it did for me locally. [It did.]

## 2013-10-16
* With fubar, figured out deployment of schema-revising changes in DXR, so we can deploy the tokenizer fix and merge some other PRs. Updated deployment script to hold for a suitable instance build.
* Finished implementing C++-side inclusion finding, which lets us find all the non-generated includes we couldn't before, excepting a few macro corner cases.

## 2013-10-15
* Solved the slow-file-writes problem on Vagrant box. I don't what started it, but what finished it was moving the huge moz-central checkout out of the dxr checkout. Apparently, building dependency_links.txt descends the whole dir tree of the cwd. I don't know what precipitated the slowness in the first place, since the checkout wasn't there at first.
* Got a failing test case for the tokenizer bug.
* Worked on reimplementing inclusion processing inside the clang plugin rather than as a series of guesses (and a separate, slow tokenization pass) after the fact.

## 2013-10-14
* Wrote up a summary of the new UI requirements for Schalk.
* Chased tokenizer bug. Mostly yak-shaved, trying to get tests to pass in Vagrant box after upgrading to 10.8.5.

## 2013-10-11
* Interviewed an internship candidate.
* Chased HTML-building bug that's blocking index updates. Narrowed it down to the C++ tokenizer. Why do we have one of those of our own? Improved HTML worker error reporting so it doesn't take so long to reduce these in the future.

## 2013-10-10
* Fielded mails and comments about DXR, updating the blog post and the DXR_UI_Refresh wiki page.
* Chased HTML-building bug that's blocking index updates.
* Talked to Ria.

## 2013-10-09
* Requested access to dxr.allizom so I can troubleshoot the ui branch deployment problem.
* Decided on [first-priority goals for DXR](https://wiki.mozilla.org/DXR_UI_Refresh#Top_of_the_Heap).
* Posted [first whack at a real query language](https://github.com/erikrose/dxr/blob/query-parser/docs/queries.rst).

## 2013-10-08
* Filed [bug about stage being wrong](https://bugzilla.mozilla.org/show_bug.cgi?id=924508).
* Added refactored, ranked feedback and the beginnings of Q4 plans and priorities to [the DXR UI Refresh page](https://wiki.mozilla.org/DXR_UI_Refresh#Plans_And_Priorities).
* Tried to repro [the moz-central building bug](https://bugzilla.mozilla.org/show_bug.cgi?id=924631) locally.

2013-10-07
----------

* Started design-by-doc for DXR's revised query syntax.
* Prioritized the ≈50 requests from dev-platform and Innovation Fair attendees.

2013-10-05
----------
* [Prepare](https://wiki.mozilla.org/Summit2013/Fair/SurvivalGuide) Summit Fair session on DXR.
* Had a DXR design session with rhelmer, espressive, and jonasf. Categorized and de-duped the feedback from dev-platform and figured out, in broad strokes, a UI that will support it.

2013-10-02
----------
* Make DXR deployment script take a `branch` param so we can deploy the ui branch on stage. Make Jenkins build the ui branch.
* Posted to dev-platform for more DXR Q4 priority feedback. Finally started getting some feedback! Replied to a bunch of it and start accumulating it in the Q4 goals etherpad.

2013-10-01
----------
* Responded to Twitter and blog feedback about DXR Q4 goals. Worked feedback into [Q4 goals](https://etherpad.mozilla.org/webeng-q42013).
* Ran Webdev Extravaganza.
* Reviewed a DXR patch to handle file encodings other than UTF-8.

2013-09-30
----------
* Reviewed [Brandon's patch to make the priority queue work with Rabbit](https://github.com/mozilla/socorro/pull/1550/) some more.
* [Blogged](https://blog.mozilla.org/webdev/2013/09/30/dxr-gets-faster-hardware-vcs-integration-and-snazzier-indexing/) about this quarter's DXR accomplishments. Solicited DXR Q4 focuses from users on Planet Projects, and [cross-posted to dev-static-analysis](https://groups.google.com/forum/#!topic/mozilla.dev.static-analysis/7ChSC6OYgDw) and [the MozillaTech Reddit](http://www.reddit.com/r/MozillaTech/). Pinged Taras so he could further publicize.

2013-09-27
----------

* Reviewed [Brandon's patch to make the priority queue work with Rabbit](https://github.com/mozilla/socorro/pull/1550/).
* Merge hiding the context menu after a user chooses something in DXR.

Weekly Highlights
-----------------
### DXR
* DXR in prod now has hg blame/log/diff/raw links.
* New DXR prod boxes are in production! Continuous deployment is still continuously deploying.
* Fixed [DXR blame link onclick bug](https://bugzilla.mozilla.org/show_bug.cgi?id=920131).
* Merged the beginnings of the UI refit into mozilla/ui. fubar and I will get it deployed to stage on Monday so users can start complaining early. ;-)
* Merged [standardization of extent handling](https://github.com/mozilla/dxr/pull/160).
* Merged [decent JS syntax highlighting](https://bugzilla.mozilla.org/show_bug.cgi?id=758631) into DXR.
* Reviewed [several](https://github.com/mozilla/dxr/pull/156/) [other](https://github.com/mozilla/dxr/pull/155) syntax highlighting PRs. Support for JS build-time macros and Rust syntax is to come.

### Deployment Tools
* Gave peep support for installing into non-empty virtualenvs and released [peep 0.8](https://pypi.python.org/pypi/peep/). Socorro builds go 3 minutes faster.
* Designed shiva's bootstrapping algorithm. Validated its revision()/download()/install() factoring. Determined we can get away with only one format version number: the on-disk format emitted from download(). Implemented much of it.
* Noticed Socorro's web app isn't testing against the libs it's shipping with. Filed [a bug to use peep](https://bugzilla.mozilla.org/show_bug.cgi?id=921064).

2013-09-26
----------
* Reviewed MXR [patch about URL and HTML escaping](https://bugzilla.mozilla.org/show_bug.cgi?id=904464).
* Noticed Socorro's web app isn't testing against the libs it's shipping with. Filed [a bug to use peep](https://bugzilla.mozilla.org/show_bug.cgi?id=921064).
* Merged [standardization of extent handling](https://github.com/mozilla/dxr/pull/160).
* Reviewed [a quick fix](https://github.com/mozilla/dxr/pull/161) for negated-word searches and started a discussion about file-based vs. line-based searching. Decided to go ahead with line-based whenever we revise the back end datastore.
* Outlined steps toward basic JS analysis.

2013-09-25
----------

* Chased [peep offline installs](https://github.com/erikrose/peep/issues/14) a little.
* Released [peep 0.8](https://pypi.python.org/pypi/peep/).
* Merged [decent JS syntax highlighting](https://bugzilla.mozilla.org/show_bug.cgi?id=758631) into DXR.
* Reviewed https://github.com/mozilla/dxr/pull/156/ and https://github.com/mozilla/dxr/pull/155, about syntax highlighting.
* Merged the beginnings of the UI refit into mozilla/ui.
* Implemented much of Shiva's bootstrapping, now factored to be understandable.

2013-09-24
----------

* Designed shiva's bootstrapping algorithm. Validated its revision()/download()/install() factoring. Determined we can get away with only one format version number: the on-disk format emitted from download().
* Fixed [DXR blame link onclick bug](https://bugzilla.mozilla.org/show_bug.cgi?id=920131).
* Gave peep [support for installing into non-empty virtualenvs](https://github.com/erikrose/peep/commit/f8f9220ac7a6ac4ada6e42e6b04796a0f5cf1ee0). This should make Socorro builds many minutes faster.

2013-09-23
----------

* DXR in prod now has hg blame/log/diff/raw links.
* Put together Socorro notes for Crashkill meeting and sat there.
* Vetted the new production DXR boxes. Modify Headers plugin ftw.

Weekly Highlights
-----------------

### DXR
* [DXR's stage site](http://dxr.allizom.org/) is now running on new hardware, using indexes built on our dedicated build box, not on the releng build farm. This will enable us to add many more trees in the future.
* Schalk's initial UI PR is in revision.
* Determine, with Schalk, [which browsers we will support](https://bugzilla.mozilla.org/show_bug.cgi?id=917908) in the DXR UI refresh: latest of each major browser.
* DXR now [linkifies much more template stuff](https://github.com/mozilla/dxr/pull/157): references to class templates, template params, and base classes of class templates when the base class is also a template and dependent on the type params of the derived class template.
* Merge jcranmer's new [omniglot plugin](https://github.com/mozilla/dxr/pull/150), which adds blame and log links to DXR. We don't yet have it turned on in production.

### Other
* Release [peep](https://pypi.python.org/pypi/peep/) 0.6, which makes package vetting a little easier. And 0.7, which adds several practical tweaks for projects which bootstrap their trust chains by checking a tarball of peep into their source trees, like Socorro.
* Submit 2 PyCon talk proposals and 2 lightning talks.


2013-09-20
----------
* Gave more [releng feedback](https://bugzilla.mozilla.org/show_bug.cgi?id=794506). Turns out we're both building [shiva](https://github.com/erikrose/shiva/)-like bootstrapping systems simultaneously.
* Merged jcranmer's new [omniglot plugin](https://github.com/mozilla/dxr/pull/150), which adds blame and log links to DXR.

2013-09-19
----------
* Finished omniglot review.
* Rendered [some feedback](https://bugzilla.mozilla.org/show_bug.cgi?id=794506#c20) on integrating mach with virtualenv.
* Reviewed and merged [linkification of some template stuff](https://github.com/mozilla/dxr/pull/157): references to class templates, template params, and base classes of class templates when the base class is also a template and dependent on the type params of the derived class template.

2013-09-18
----------
* Determined [which browsers we will support](https://bugzilla.mozilla.org/show_bug.cgi?id=917908) in the DXR UI refresh, with Schalk.
* DXR reviews: omniglot
* Back-and-forth with fubar, getting DXR new stage and prod nodes up and public

2013-09-17
----------
* Finished reviewing Schalk's initial UI PR for DXR.

2013-09-16
----------
* Set fubar loose on deploying the DXR WSGI app to the new webheads. NFS throughput looks good.
* Reviewed Schalk's initial UI PR.

2013-09-15
----------
* Put in 3 more PyCon talk proposals.

2013-09-14
----------
* Put in a PyCon talk proposal.

2013-09-13
----------
* Release [peep](https://pypi.python.org/pypi/peep/) 0.6, which makes package vetting a little easier.
* Er, and 0.7, which adds several practical tweaks for projects which bootstrap their trust chains by checking a tarball of peep into their source trees, like Socorro.

Weekly Highlights
-----------------

### DXR
* IT has webheads just about up. We've been benching local IO vs. NFS for indices. About to make a decision and then work on deployment.
* Reviews: omniglot, Schalk's big UI update
* Help Schalk get realistically sized dev environment set up.

### Peep
* Talk to solarce and freddyb about peep. Filed [a ticket](https://github.com/erikrose/peep/issues/15) about getting it approved as conforming to Mozilla deployment policy.
* [Plan for the future of merging peep into pip](https://github.com/pypa/pip/issues/1175#issuecomment-23952305).
* Add provision for multiple known-good hashes per requirement to peep, and release peep 0.5. Upgrade Socorro to solve spuriously failing builds, triggered by mock and a recent PyPI DB migration.
* Add a ``peep hash`` command to make manual verification feasible.

### Socorro
* Review [Adrian's socorro PR about a new service using elasticutils](https://github.com/mozilla/socorro/pull/1432/files).
* Set up a local crash-stats env.
* Chase down [the no-results bug](https://bugzilla.mozilla.org/show_bug.cgi?id=915209).

### Other
* Submit Summit sessions on DXR and peep.
* Suggest [how to get psutil and other compiled packages onto Windows boxes for moz-central](https://bugzilla.mozilla.org/show_bug.cgi?id=899599#c7).
* Release [blessings 1.5.1](https://pypi.python.org/pypi/blessings/).

2013-09-12
----------

* Figure out Q4 goals.
* Figure out what to do about https://bugzilla.mozilla.org/show_bug.cgi?id=915209.

2013-09-11
----------

* Finish `peep hash`.
* [Tighten peep dependencies](https://github.com/erikrose/peep/issues/18) to avoid a crasher with pips < 1.2.
* Submit Summit sessions on DXR and peep.
* Build out a local Socorro env toward chasing [bug 915209](https://bugzilla.mozilla.org/show_bug.cgi?id=915209).

2013-09-10
----------
* [Upgrade Socorro to peep 0.5](https://github.com/mozilla/socorro/commit/5980190f3dfd2760dc85c32d740640f9c5d03dd7), and add an additional hash for the mock package, which fixes our intermittent build error.
* Work on `peep hash` subcommand so people other than me can manually vet packages. Kept running into this while fixing Socorro.

2013-09-09
----------

* Add provision for multiple known-good hashes per requirement to peep, and release peep 0.5. This will solve Socorro's spuriously failing builds, triggered by mock and a recent PyPI DB migration.

2013-09-06
----------

* [Planned for the future of merging peep into pip](https://github.com/pypa/pip/issues/1175#issuecomment-23952305).
* [Tried to get](https://github.com/rhec/pyelasticsearch/pull/123#issuecomment-23944001) ES.com to open up a bit about their new Python lib.
* Finished review of [Adrian's socorro PR](https://github.com/mozilla/socorro/pull/1432/files).

2013-09-05
----------

* Helped Schalk get a more realistic DXR dev environment set up.
* Reviewed [Adrian's socorro PR about a new service using elasticutils](https://github.com/mozilla/socorro/pull/1432/files).

2013-09-04
----------

* Suggested [how to get psutil onto Windows boxes for moz-central](https://bugzilla.mozilla.org/show_bug.cgi?id=899599#c7).
* [Suggested a better way](https://bugzilla.mozilla.org/show_bug.cgi?id=882988#c11) to run benchmarks on the new DXR IO subsystems.
* Found the Jenkins Timestamper plugin. We've [asked](https://bugzilla.mozilla.org/show_bug.cgi?id=912572) for it to be installed. This will let us home in on the causes of future slow builds.

2013-08-30
----------

* Rethought pyelasticsearch's handling of "_all".
* Expensed things
* Had a good conversation with solarce and freddyb about peep. Filed [a ticket](https://github.com/erikrose/peep/issues/15) about getting it approved as conforming to Mozilla deployment policy.
* Released [blessings 1.5.1](https://pypi.python.org/pypi/blessings/).

Weekly Highlights
-----------------

* Released peep 0.3 so it works on Windows and peep 0.4 so Socorro can use it. (sqlalemchy-citext has a weird version number.) Helped rhelmer fit it to Socorro.
* Did some Captain Shove design and reviews.
* Got Schalk started on DXR UI work.
* Triaged pyelasticsearch PRs. Merged a couple of small ones. Chased a pyelasticsearch bug Adrian ran into where he couldn't search all indices simultaneously.
* With Adrian, designed a new Socorro ES schema for raw+processed dumps.
* Figured out Shiva's shape and started coding up both its deployment framework and its command-line tool.
* Continued review of omniglot DXR patch, which will give us blame, log, and other VCS support.

2013-08-29
----------

* Released [peep](https://pypi.python.org/pypi/peep/) 0.4, which should be sufficient for Socorro's needs.
* Supported rhelmer and peterbe as we reviewed and merged in peep.
* In Blessings, [parametrizing a capability no longer crashes when there is no tty](https://github.com/erikrose/blessings/pull/31).

2013-08-28
----------

* Finished [minor rewrite of peep](https://github.com/erikrose/peep/pull/13) to support non-PEP-386-compliant version numbers, which makes it work for Socorro.
* Talked to mkelly about whether to do queue-per-project or queue-per-shover on Captain Shove. [Notes](https://etherpad.mozilla.org/VhQW3Xdvo9)
* Reviewed another iteration of https://github.com/mozilla/captain/pull/10 (Captain command sender).

2013-08-27
----------

* Essentially rewrote peep, changing the way it handles downloads and commandline parsing, all so it can extract weirdly formatted version numbers from weirdly maintained packages.
* Reviewed https://github.com/mozilla/captain/pull/10.
* Bought a chair.

2013-08-26
----------

* Responded to user feedback about [DXR wireframes](https://wiki.mozilla.org/DXR_UI_Refresh).
* Confirmed access to HBase cluster.
* Dug out from under email from the work week.

2013-08-22
----------

* Released peep 0.3.

2013-08-21
----------

* Confirmed my fix made peep work on Windows.
* Triaged pyelasticsearch PRs. Merged a couple of small ones.
* The hash output in peep now includes the actual version numbers of packages,
  so you can just paste it straight into your requirements.txt.
* Helped rhelmer switch Socorro's deployment to peep.
* Don't indent the hash output so you don't have to dedent when pasting into reqs.txt.

2013-08-20
----------

* https://pypi.python.org/pypi/configobj/ is great! It's the ConfigParser rewrite I was going to do. Now I don't have to!
* Reviewed https://github.com/mozilla/shove/pull/3/files.
* [Switched to a console_scripts entrypoint in peep](https://github.com/erikrose/peep/issues/8), which should make it Windows-compatible.
* With Adrian, designed a new Socorro ES schema for raw+processed dumps.

2013-08-19
----------

* Chased a pyelasticsearch bug Adrian ran into where he couldn't search all indices simultaneously.
* Meetingsmeetingsmeetings

2013-08-18
----------

* Started coding up Shiva's deployment framework and the command-line tool.

2013-08-16
----------

* Reorganized Shiva code. Got commandline tool stubbed out. Eggified.

2013-08-15
----------

* 1:1
* More reviewing of omniglot patch
* Captain Shove meeting
* Figured out [Shiva's shape](https://github.com/erikrose/shiva/issues/1#issuecomment-22725248).

Weekly Highlights
-----------------

* [DXR no longer has a day of downtime when its index fails to build](https://bugzilla.mozilla.org/show_bug.cgi?id=886463).
* Started Shiva The Deployer to factor our common deployment script functionality and make deployment more robust.
* Finished [https://wiki.mozilla.org/DXR_UI_Refresh](DXR wireframes).
* Got Schalk started on the new DXR UI. First, we're going to rip out the useless splash page. We'll have to figure out where to put the browsing interface. Will it be hard to do what the wireframes say initially? Then we'll implement basic search. We'll create a `ui` branch and deploy all this on stage and see how people like it.


2013-08-14
----------

* Began reviewing omniglot: VCS integration for DXR.
* Began design of Shiva The Deployer's shape. Determined that [Shiva itself cannot be the top-level entrypoint into deployment](https://github.com/erikrose/shiva/issues/1#issuecomment-22663747).
* Noticed http://collabedit.com/jbt8n, which is an Etherpad-alike with syntax highlighting.

2013-08-13
----------

* Got Schalk started on the new DXR UI. First, we're going to rip out the useless splash page. We'll have to figure out where to put the browsing interface. Will it be hard to do what the wireframes say initially? Then we'll implement basic search. We'll create a `ui` branch and deploy all this on stage and see how people like it.
* Research talk on [dynamic analysis of JS](https://air.mozilla.org/test-and-cure-your-javascript-blues-with-jalangi/)
* Started Shiva The Deployer as a separate project. Added issues. Inducted rhelmer into my insanity.
* [DXR will no longer deploy broken builds](https://bugzilla.mozilla.org/show_bug.cgi?id=886463).
* Wrote a [justification of Captain Shove](https://wiki.mozilla.org/Websites/Captain_Shove#Justification), because I was having doubts myself.

2013-08-12
----------

* solarce persuaded me [https://github.com/mozilla/captain/issues/4#issuecomment-22528497](back to my original) position on Shove.
* Participated in the Compensation discussion.
* [Revised dxr.sh patch](https://bugzilla.mozilla.org/show_bug.cgi?id=886463) to exit with status 2 so the TBPL tree turns red instead of orange.
* Discussed Captain Shove's need for a custom Shove with solarce.
* Chewed through another 100 old emails. 169 to go!
* Asked jcranmer to ping catlee or rails to review the dxr.sh patch that should keep DXR's index from getting corrupted on failed builds.
* Made [https://bugzilla.mozilla.org/show_bug.cgi?id=705745](an old bug) go away.

2013-08-09
----------

* Polished up rev. 2 wireframes and [https://wiki.mozilla.org/DXR_UI_Refresh](published them) for feedback.
* Solicited feedback from the usual suspects on IRC and from dev-static-analysis@.
* Tried to find a "panacea" advanced search which doesn't necessitate fancy parsing.
* Rendered feedback on willkg for Ricky.

2013-08-08
----------

* Solved the last few problems in the rev. 2 DXR UI mockups.
* Churned through 100 more old emails.
* Talked with Lars about the state of RabbitMQ in Socorro. Discussed the future of reprocessing.

2013-08-07
----------

* Theorized about a cause for some [`derived` searches not working](https://bugzilla.mozilla.org/show_bug.cgi?id=885977).
* Churned through 100 old emails.
* Gave rhelmer a crash course on my in-vitro deployment IoC framework.
* Considered SaltStack for part of Captain Shove.
* Registered for Summit
* [My Fifth Elephant keynote](https://hasgeek.tv/fifthelephant/2013-2/631-what-happens-when-firefox-crashes) is up!
* Made sure today's DXR instance deployment worked properly.
* Posted a patch to the shell script around dxr-build so failed builds don't [end up in a deploy](https://bugzilla.mozilla.org/show_bug.cgi?id=886463).


2013-08-06
----------

* Reviewed [MXR malware-hosting](https://bugzilla.mozilla.org/show_bug.cgi?id=628033>) fix. Fubar is merging and deploying it.
* Ran the WebDev Extravaganza.
    * peep makes your downloads trustworthy,
        * so we can use PyPI (and its new CDN, which makes it reasonably reliable).
        * You don't have to trust authors.
        * So it's like a "pip freeze" with teeth.
* Chased [spurious DXR build publishing](https://bugzilla.mozilla.org/show_bug.cgi?id=886463) that happened despite a build failure.
* Invited non-employees to WebDev Extravaganza.

2013-08-05
----------

* Make GH status repo.
* Sent out invite to WebDev Extravaganza. Put pyelasticsearch 0.6 release, django-nose co-maintainer solicitation, and discussion of the future of crypto-verified repeatable Python deployments on the agenda.
* First round of simplified DXR UI refresh wireframes

DXR stuff between 2013-06-13 and 2013-08-05
-------------------------------------------

* Reviewed search-by-extension-correctly DXR patch.
* Got prod and stage updating moz-central nightly from the build farm!
* Merged clang 3.3 support.
* Merged support for searching namespaces and namespace aliases.
* Merge my 500-DOS patch.
* Fix up and merge patch to treat tentative C definitions as declarations, so we can find the C declarations we're expecting.