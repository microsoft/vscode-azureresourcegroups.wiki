Guide for updating a client extension to be compatible with the Azure Resources API V2.

Extension must be using the latest version of the utils package.

- [ ] Update utils package
- [ ] Replace `registerCommand` uses with `registerCommandWithTreeNodeUnwrapping`
- [ ] Resolvers must be registered with an `AzExtResourceType` ID
      The `id` argument when calling `registerApplicationResourceResolver` must be an `AzExtResourceType`.
- [ ] Add V2 contributions to package.json
- [ ] Commands should show on `azureResourceGroupsV2` view instead of `azureResourceGroups` view
- [ ] Change commands attached to `azureResourceTypeGroup` tree items to use `AzExtResourceType` contexts [Example](https://github.com/microsoft/vscode-azurefunctions/compare/main...alex/api-v2-compat#diff-7ae45ad102eab3b6d7e7896acd08c427a9b25b346470d7bc6507b6481575d519L383-R390)

[Use Azure Functions as an example](https://github.com/microsoft/vscode-azurefunctions/compare/main...alex/api-v2-compat)
