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

## Targeted Minecraft Versions
The following is a list of Minecraft versions currently tracked in development:
* 1.18.2 - Forge 40.2.4