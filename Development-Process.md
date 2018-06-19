This is my plan for the developnment process for t_games. I feel it is kind of pompous to give it a name, but this document will be easier to read if I do so. Therefore, I call it _Quality-Emphasis Development_ (QED).

The main idea of QED is the **Mandoshawan Principle**: "_Time not important. Only quality important._" The t_games project is an open-source project and an entertainment package. We don't need timeboxing, schedules, and metrics to report to the management we don't have. But we (I) want to produce a quality product. Just because it's only a text interface doesn't mean it can't be a really good text interface.

## Principles

The principles of QED are as follows:

**Incremental**: Work is done by feature. Each feature is taken fully through the development process as it's own release. This can result in a rapid release cycle, but _that is not the point_. If the features are taking a long time to complete, that will slow the release schedule, and that is perfectly fine. The point is to give each feature the attention necessary to do it well. Note that if a feature has no visible effect for the user (like code refactoring or updating GitHub documentation), it gets merged into master, but does not get a release.

**Plan by Feature**: Each phase will have a set of features for it determined at the beginning.

**Features are Pulled**: Features are pulled by developers to work on as programming time becomes available. 

**Blackboxed**: Features are produced in a black box, which is to say that the development process for the feature is up to the developer working on it. Features go into the box, and ready to test code comes out of it. What goes on inside the box is willfully unknown. Two exceptions are a _pass response_ (the developer does not feel they can complete the feature) or _chop request_ (stating that the feature is too large or complicated, and needs to be split into a base and sub-features, with recommendations and reasoning). While code coming out of the blackbox is not expected to be fully tested, it is expected to work in at least the most basic case, and be a fair attempt at passing the qualitybox.

**Qualityboxed**: Features are not released until the four inspections of the qualitybox are completed: user testing (see the [[Testing Guide]]), interface review (does it meet the [[Interface Guide]]), code review (does it meet the [[Style Guide]]), and documentation check (see the [[Documentation Checklist]]). Note that if at all possible, the qualityboxing should not be done by the blackboxer. Typically the user testing and interface review should be first, as changes made to the code there could affect the code review and the documentation check.

**Forest vs. Trees**: Phases alternate between forest phases and tree phases. Tree phases work on features that are relatively independent of each other. Examples could include individual games, new general commands, and so on. Forest phases focus on changes that could affect the whole system, such as changes to the support code or the underlying interface. After every tree phase there should be a review of problems faced and desires found in developing the trees (or from users). Those become the features of the forest phase. After each forest phase the list of request features should be reviewed to select which ones will be available for pulling in the next tree phase. There may occasionally be a special phase that does not fall into the forest/tree paradigm. However, special phases each need a review to determine how to avoid them in the future. 

**Boxboard**: Each phase will have a boxboard, showing for each feature the parts of the blackbox and the quality box that are in progress, completed, or not started. It will also have a column of features waiting to be pulled, and one for dependent features (which cannot be pulled until other features are complete). The boxboard tells us where we are.

**Feature Groups**: Features may be grouped together, typically in the case of a chop request. There is no release until all of the features in the feature group are completed. Note that not all of the features in a chop request will necessarily be in the resulting feature request. Some of them may be deemed unneccesary for the release.

**Adaptive Integration**: Since the features are being developed independently, how they integrate together needs to be flexible.

## GitHub Implementation

The phase's boxboard is done as a project. Forest phases will be named like forests, and tree phases will be named like Ents. The boxboard on on GitHub is a bit condensed. The columns/boxes are Features (planned), Blackbox (in development), Codebox (User Testing and Interface Review), Docbox (Code and Documentation Reviews), and Deployed (merged into master).

Each feature has a root issue which is tracked on the boxboard/project. Features may have sub-issues to organize out specific problems being worked on for that issue. This helps organize the information about the issue. Any sub-issue should a have #N link back to the parent/root issue in the primary comment describing the issue. Sub-issues can have sub-issues of their own, each level referring back to its parent issue. All sub-issues below a root issue should have a milestone with the same name as the project of the root issue.

Each feature gets its own dev branch off of master for the development, and then a qual branch off of the dev branch. All testing is done in the qual branch, all fixing done based on testing are done in the dev branch. The dev branch is repeatedly merged back into the qual branch until the feature passes the qualitybox. Then the quality branch is merged into the master branch. Note that automated tests such as unit tests may be written in the qual branch.

The Dodona project contains issues that have been identified but are being held for later phases. It is named after the oracle of the Whispering Oak of Dodona.

## Acknowledgements

QED was built based on Feature Driven Development and the Kanban methodology.