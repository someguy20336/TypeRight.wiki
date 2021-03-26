Make sure to do this for every release:

- [ ] Up Nuspec package version (if applicable)
- [ ] Verify `ConfigOptions` has the appropriate tag (doesn't necessarily need to be upped with every version)
- [ ] Up Vsix extension version (if applicable)
- [ ] Up Assembly version for all strong named assemblies in `TypeRightVersion.targets`
- [ ] Write up release notes, update documentation
- [ ] Publish NuGet package, if applicable (github action maybe?)
- [ ] Publish Vsix, if applicable