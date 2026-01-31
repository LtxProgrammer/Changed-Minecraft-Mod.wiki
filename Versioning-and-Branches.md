# Overview
This page aims to define what constitutes as a version, and the organization of the repo's branches.

# Mod Versions
_After the release of 0.15.0:_
Future version names of the mod will behave as followed:

`<major>.<minor>.<patch>`

**Major**: indicates when the mod has all features to be complete. Will be `0` for a while.

**Minor**: indicates what release of content is present in the mod. Will never increment for bugfixes.

**Patch**: indicates what bugfix/hotfix patch. Will never increment for content updates. Resets to zero when next content update is out.

_Before the release of 0.15.0:_
Past version names of the mod have the following:

`<major>.<minor>.<evenMoreMinor><patchLetter>`

# Repository Branches
The default branch of this repo will be named after and targeting the latest tracked Minecraft version, followed by "-rel" to indicate release. Another similarly named branch, but followed by "-dev", will be the primary development branch for that Minecraft version.

Hotfixes will be committed to the release branch, merged with the development branch, then backported to other tracked Minecraft versions (dev & rel).
New content will be committed to the development branch, then backported to other tracked Minecraft versions.

Upon the decision to release the new content, the development branch will be merged into the release branch, then backported to other tracked Minecraft versions.

## Feature Branches
If content intended for a future version other than the next is to be worked on, it will need its own branch. (i.e. `0.14.1` is released, `0.15.0` is next; content for `0.16.0` should have a branch called `0.16-features`).

Feature branches will be merged then deleted when its previous version is released. Because of this, contributors should not create long-term pull requests targeting feature branches but rather smaller pieces as they're worked on.

Long-term pull requests targeting the current development branch will be fine, as that branch will not be deleted.

## Targeted Minecraft Versions
The following is a list of Minecraft versions currently tracked in development:
* 1.18.2 - Forge 40.2.4
* 1.20.1 - Forge 47.4.0