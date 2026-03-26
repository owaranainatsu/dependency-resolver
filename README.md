# npm Dependency TGZ Downloader

A fully static single-page tool: enter an npm package name, choose an exact version, recursively resolve `dependencies`, list the root package and all resolvable `.tgz` download links, and support checkboxes, select-all, and bulk download.

## Files

- `index.html`

## Open Locally

Open `index.html` directly in a browser, or serve it with any static file server.

## Behavior Boundaries

- Only `dependencies` are traversed recursively.
- Dependency versions are resolved from current npm registry metadata, not from a historical lockfile tree.
- Common semver ranges, exact versions, and dist-tags are supported.
- Specs such as `git:`, `file:`, `link:`, `workspace:`, `npm:` aliases, direct tarball URLs, and GitHub shorthand are marked as unsupported.
- Bulk download depends on the browser allowing multiple file downloads; the first attempt may require manual permission.

## Corporate Network Note

The page itself can be hosted on `github.io`, but the feature still requires the browser to reach `https://registry.npmjs.org/` and the returned tarball URLs directly. If your corporate network allows `github.io` but blocks the npm registry, the page will show the request failure directly.
