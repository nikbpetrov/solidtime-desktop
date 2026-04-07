git push origin main customizations/latest customizations/stable --force

# Linux
To build linux with version/tag:
```bash
git checkout customizations/stable && \
npm version $(git describe --tags --abbrev=0 | sed 's/^v//') --no-git-tag-version --allow-same-version && \
npx electron-vite build && \
npx electron-builder --linux --publish never && \
git checkout -- package.json package-lock.json
```

The version is the nearest upstream tag, so `customizations/latest` gets the same version as stable, or a beta one, until upstream tags again. Add `deb` after `--linux` to build only the .deb. Everything in the working tree that `electron-builder.yml` does not exclude goes into the package, so build from a clean tree.

Then install the dpkg:
```bash
sudo dpkg -i dist/solidtime-amd64.deb
```

To find out the version of a package:
```bash
dpkg-deb -I dist/solidtime-amd64.deb | grep Version
```

# Mac

1) run the build(manual) job.
2) Download the .dmg from the GitHub Actions artifact
3) `xattr -cr ~/Downloads/solidtime-arm64.dmg` (remove quarantine)
4) Open the `.dmg`, drag `solidtime.app` to Applications (replace existing)
5) If it still complains, also run `xattr -cr /Applications/solidtime.app`
