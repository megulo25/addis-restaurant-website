# Releasing the Addis Restaurant website

Merging into `main` does not publish anything. Live users get what is on the
`release` branch, and every release gets a version tag so it can be rolled back.

- `main`: finished work. Safe to merge into at any time.
- `release`: what live users see (www.addisrestaurantsd.com, published by GitHub Pages). It moves only when Megulo gives the go-ahead.
- `vX.Y.Z` tags: one per release. `v1.0.0` is commit `55a3d3e`, what was live on Dec 22, 2026.

GitHub Pages must publish from `release`: **Settings**, then **Pages**, then **Build and deployment**, **Branch: release / (root)**, **Save**.

## Release (only after Megulo's go-ahead)

```bash
git fetch origin --tags
git push origin origin/main:release        # refuses if release has commits main lacks
git tag -a v1.1.0 origin/main -m "v1.1.0"  # next version number
git push origin v1.1.0
```

## Roll back

GitHub Pages republishes from `release` a minute or two after it moves, so moving `release` back (below) is the rollback.

Move `release` back to the last good version so the next release starts from it:

```bash
git push --force origin v1.0.0^{commit}:refs/heads/release   # the good version
```

Then fix the problem on `main` and release a new version.
