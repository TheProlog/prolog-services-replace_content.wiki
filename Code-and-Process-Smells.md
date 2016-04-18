This was originally a comment on [Issue #5](https://github.com/TheProlog/prolog-services-replace_content/issues/5). The comment has since been deleted.

----

Here's the other part of why this code stinks to high heaven, at least as of Commit 110cef4:

1. We have *multiple* round trips between HTML-or-Markdown to Markdown to HTML ensuring that both the original content, then the modified content, are valid. We haven't figured out a way to reduce that, and we're not sure that it's even feasible. That's not the big thing, anyway;
2. Validation feels haphazard. It's done at the top level (the main [`Prolog::Services::ReplaceContent`](https://github.com/TheProlog/prolog-services-replace_content/blob/110cef4/lib/prolog/services/replace_content.rb) class, and it's largely responsible for that class' "ask, don't tell" procedural feel.

So what could we do differently?

1. The top-level class should simply be a coordinating shell around `Converter` and other classes that do the actual work; we're "breaking SRP" by having it both "do real work" (e.g., validation, parsing) and coordinating (by handing off to `Converter` and `ContentSplitter` and using them to do pieces of what this class then glues together).
2. We started out with naming support classes using very generic names (`Converter`? *Really?*) that have since grown to do more than one thing at the same time; that needs a good rethink when not in a blinding rush to Get It Done Yesterday;
3. If we're going to do true "red/green/refactor" TDD (and this [Ian Cooper presentation](https://vimeo.com/68375232) was a *much-*needed kick in the pants in that regard), we're going to have to tolerate higher scores on our analysis tools (RuboCop, Reek, Flay, and Flog) than we heretofore have been willing to. A method flogged at 40 in a feature branch isn't the end of the world as long as that gets down to something "reasonable" (currently seen as under about 7) by the time it gets merged into `master`.
4. We're handicapped in that regard by the way we've heretofore used PRs on GitHub. Their [documentation](https://help.github.com/articles/creating-a-pull-request/) tends to encourage people to think of PRs as always using `master` as the base branch simply by using `master` as the base branch in every example, but the very fact that that page (and others) uses the term "base branch" as distinct from "master branch" should have clued us in to the idea that they're Not (Necessarily) The Same Thing.
5. PRs on GitHub are at least psychologically important because GitHub only tracks your "contribution history" based on commits made to open PRs or to the `master` branch of a repository. Were PRs limited to using `master` as the base branch, that would seriously constrain the feeling of shared community participation in working on non-trivial features, and that (fairly obviously) hasn't really happened. This again points to a misunderstanding, rather than an actual limitation.
6. On the other hand, we don't always want to clutter up our feature branches or, eventually, `master` with excess flail and "look at this crap" from these "sub-feature spikes" (for lack of a better term). So we'll try a new tactic where we open new PRs based on our current feature branch, but rather than merging each of these "child" PRs into the feature PR, we'll *close* them and `merge —squash` the combined resulting branch into the parent branch. We can't prevent further comments or commits on the closed PR/merged branch due to the basic architecture of `git`; any such commits, however, won't affect anything else unless they are explicitly merged or cherry-picked.
7. Whenever we notice code smells that aren't necessarily caught by static analysis, such as procedural or "ask, don't tell" code that violates SOLID, either fix it immediately or open an issue so that it gets fixed. If such issues are opened on a feature branch, either close them before merging to `master` or include a justification for delay in the issue.
8. Any such open issues will block a `v1.0` release from being tagged. Any such issues marked `wontfix`(or equivalent) must trigger creation of a `v1.1` milestone, with the issue(s) assigned to that milestone.
9. This should be the gist of a Wiki page and/or (series of?) blog post(s) so that the lessons outlive simply this one branch.

To summarise (aka **tl;dr**)

1. Aim for clean code in the "main feature branch" for a given feature, but accept hacked-together code that demonstrably progresses towards the completion of the feature, especially in focussed "sub-feature spikes" that have their own separate PRs (and are therefore ordinarily inspected by analysis tools).
2. SOLID is our very best, most loyal friend, and forgetting that, or deciding "we don't have time for that" *will* cause us not Maalox Moments, but Days if not Weeks.
3. Use more distributed thinking in how we approach managing classes and their containing artefacts, source code, particularly with regard to Git/GitHub interaction.
4. *Keep moving.* A day without progress is a day we can't afford. Step back and think "architecturally" during the "refactor" leg of a TDD mini-cycle, and again when preparing to merge one branch into its base branch. Building glittering castles on air filled with porcelain thrones is what *got us* into our current situation in general.
5. Anything else?