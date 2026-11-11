Building needs Xcode 15 or later. Run these commands from `swift/`.

## Development builds

```bash
swift build
swift test
swift run NumidentViewer
```

## Local app build

```bash
./build-app.sh
```

This writes a universal `dist/NUMIDENT Viewer.app` and `dist/numident-cli`, signed ad-hoc. `SIGN_IDENTITY` and `NOTARY_PROFILE` make it sign with a certificate and notarize instead; `swift/README.md` has the steps.

## The icon

`Resources/AppIcon.svg` is the source, and `Resources/AppIcon.icns` is generated and committed. To regenerate it, which needs `rsvg-convert`:

```bash
./make-icon.sh
```

## Publishing a release

Releases are built from the Xcode project.

1. **Set the version:** update `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in the project. `build-app.sh` has its own `VERSION`, so keep it in step.
2. **Commit and push** everything going into the release.
3. **Archive and notarize:** in `NUMIDENT Viewer.xcodeproj`, choose **Product → Archive**, then **Distribute App → Direct Distribution**. Xcode signs with Developer ID, submits to Apple and staples the ticket. Export the app to `swift/`, where it's ignored by git.
4. **Verify it:**

   ```bash
   spctl --assess --type execute --verbose=2 "NUMIDENT Viewer.app"
   xcrun stapler validate "NUMIDENT Viewer.app"
   ```

   The first should report `source=Notarized Developer ID`.
5. **Make the DMG,** replacing `X.Y.Z`:

   ```bash
   mkdir stage
   ditto "NUMIDENT Viewer.app" "stage/NUMIDENT Viewer.app"
   ln -s /Applications stage/Applications
   hdiutil create -volname "NUMIDENT Viewer" -srcfolder stage -format UDZO NUMIDENT-Viewer-X.Y.Z.dmg
   ```

6. **Publish,** with notes covering the requirements, install steps and the DMG's SHA-256:

   ```bash
   gh release create vX.Y.Z NUMIDENT-Viewer-X.Y.Z.dmg --title "NUMIDENT Viewer X.Y.Z" --notes-file notes.md
   ```

7. **Check the download:** compare the downloaded DMG's SHA-256 with your local copy, then install it and open it once.

## Things to know

- **The DMG is unsigned.** Only the app inside is signed and notarized.
- **The certificate holder's name is public.** It's visible in the signature of any build.
- **Launch signed builds with `open` or Finder.** Running the inner executable directly has been seen to exit at once. The cause isn't known.
- **The Xcode project lists files explicitly.** A new file in `Sources/NumidentViewer` or `Sources/NumidentCore` must also be added to its target.
- **Version 1.0.0 shows as `1.0 (1)`.** The About panel reads the bundle's version numbers, which were `1.0` and `1`.

## Repository security

Dependabot checks GitHub Actions, the Go module and the Swift package weekly, using `.github/dependabot.yml`. Dependabot alerts and security updates, secret scanning with push protection, and private vulnerability reporting are enabled in the repository's settings. CodeQL runs from `.github/workflows/codeql.yml` on pushes, pull requests and weekly. It uses a workflow because GitHub's default setup skips Swift. A newer push cancels a scan still running on the same branch, and changes to Markdown files alone don't start one.

The app and repository need no secrets. Notarization runs locally in Xcode.
