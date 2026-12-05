# incaseoffirebreakglass.github.io

This repository publishes the hosted Break Glass web client at
**https://incaseoffirebreakglass.github.io/**.

It holds no copy of the page. The **Publish the hosted page** workflow checks out a release tag of
[InCaseOfFireBreakGlass/breakglass](https://github.com/InCaseOfFireBreakGlass/breakglass), builds the web
client from it, checks every file against the `web-SHA256SUMS` published with that release, and deploys
only if they all match.

To publish a release: **Actions ▸ Publish the hosted page ▸ Run workflow**, optionally naming the tag. Or
`gh workflow run publish.yml -R InCaseOfFireBreakGlass/incaseoffirebreakglass.github.io -f tag=vX.Y.Z`.

To check the live page yourself, compare https://incaseoffirebreakglass.github.io/SHA256SUMS with the
release's `web-SHA256SUMS`.

Break Glass is licensed under the GPL, version 3 or later.
