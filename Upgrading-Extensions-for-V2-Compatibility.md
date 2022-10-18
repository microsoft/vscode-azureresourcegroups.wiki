## Context

Client extensions will undergo two updates related to the V2 API.

1. Updates needed to make client extension compatible with V2 API, without actually consuming the V2 API.
2. Full upgrade and migration to the V2 API. Lots of code changes will be required for this step.

This is a guide for part 1 of the upgrade.

## Migrating

Make these changes and raise a PR against the api-v2 branch (create the api-v2 branch if it doesn't exist). 

### Prerequisites

- [ ] Update utils package
    
Currently, the latest utils package is https://github.com/microsoft/vscode-azuretools/pull/1229

### Code changes

- [ ] Replace `registerCommand` uses with `registerCommandWithTreeNodeUnwrapping` for commands that can be invoked from the tree.
- [ ] Resolvers must be registered with an `AzExtResourceType` ID
    - [ ] The `id` argument when calling `registerApplicationResourceResolver` must be an `AzExtResourceType`.

### Extension manifest updates
- [ ] Add V2 contributions to package.json

```
    "contributes": {
        "x-azResourcesV2": {
            "application": {
                "branches": [
                    {
                        "type": "FunctionApp" // must match ID used to register the resolver
                    }
                ]
            },
            // needed if extension contributes workspace views
            "workspace": {
                "branches": [
                    {
                        "type": "func" // must match ID used to register the workspace resource provider
                    }
                ],
                "resources": [
                    {
                        "type": "func" // must match ID used to register the workspace resource provider
                    }
                ]
            }
        },
```

- [ ] Commands should be attached to the new views, `azureResourceGroupsV2` view instead of `azureResourceGroups` view and `azureWorkspaceV2` instead of `azureWorkspace`
- [ ] Change commands attached to `azureResourceTypeGroup` tree items to use `AzExtResourceType` contexts [Example](https://github.com/microsoft/vscode-azurefunctions/compare/main...alex/api-v2-compat#diff-7ae45ad102eab3b6d7e7896acd08c427a9b25b346470d7bc6507b6481575d519L383-R390)

[Use Azure Functions as an example](https://github.com/microsoft/vscode-azurefunctions/compare/main...alex/api-v2-compat)

## Testing

Run the extension alongside Resource Groups, specifically the changes in this PR https://github.com/microsoft/vscode-azureresourcegroups/pull/358.

In Resource Groups repo:
1. Checkout the `bmw/philliphoff-resource-api-compatshim` branch.
2. Install the local utils build from https://github.com/microsoft/vscode-azuretools/pull/1229
3. Run `npm run compile`

In client extension:
1. Run and Debug the "Launch Extension + Host" configuration. You can create it if it doesn't exist. [Example](https://github.com/microsoft/vscode-azurefunctions/blob/1d2514971b53806b9352844eadfc350cf31d4a56/.vscode/launch.json#L23)

You should see the V2 views, use these for testing!

<img width="163" alt="image" src="https://user-images.githubusercontent.com/12476526/195711896-05ea5e55-d7b5-44ba-8eb4-956e1947be44.png">
