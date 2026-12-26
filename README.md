# OllinOne Community Source

The Community Source: a list of App Packages the OllinOne Shop draws from.

Any App Author may publish here. Packages are gated by the automated App Package checks (the `ollinone-package-check` tool in the OllinOne repo) but are not reviewed by OllinOne, so the Shop marks them as unreviewed.

Every App must work in a browser on any screen: a phone, a tablet, a monitor, or a TV with a computer plugged into it. The automated checks cannot test this, so nothing here enforces it, but an App that breaks the rule cannot be promoted to the [Official Source](https://github.com/arthursyberg/ollinone-official-source). The exact rule is under "Screens" in `docs/app-package.md` in the OllinOne repo.

## Layout

Every Hub clones this repository's default branch and lists one App Package per folder under `apps/`:

```
apps/<any folder name>/ollinone.yaml   the manifest
apps/<any folder name>/icon.png        the icon it names
apps/<any folder name>/screenshots/…   the screenshots it names
```

The manifest format is described in `docs/app-package.md` in the OllinOne repo. An App's `id` identifies it across versions and Sources: when an App is in both Sources, the Shop lists it once, as Official.
