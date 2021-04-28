Make sure to do this for every release:

Tool:
- [ ] Up Nuspec package version
- [ ] Up Assembly version for all strong named assemblies in `TypeRightVersion.targets`
- [ ] Verify `ConfigOptions` has the appropriate tag (doesn't necessarily need to be upped with every version)
- [ ] Write up release notes, update documentation
  - [ ] tag name format = `tool/vX.X.X`
- [ ] Publish NuGet package, if applicable (github action maybe?)

Vsix:
- [ ] Up Vsix extension version
- [ ] Write up release notes, update documentation
  - [ ] tag name format = `tool/vX.X.X`
- [ ] Publish Vsix