🚧 WIP 🚧 

### I. Overview

### II. Conventions

The following are a list of recommended conventions to follow when onboarding new activities to the activity log. Having activities that contribute a consistent UI experience across extensions helps to preserve our unified experience for users in this shared space. Although these are loose guidelines, it is ultimately up to the adopting extension to choose the UI experience that best fits their needs.

##### 1. Creating Activity Child Tree Items
Todo:
```typescript
// Placeholder
{
  id: uuidv4(),  // Provide universally unique ID
  context: '',
  label: '' // Prefer present tense
}
```

##### 2. Starting Resources and the Verbose Flag
Azure extensions may contribute informational nodes indicating the command's starting resources up front.

![image](https://github.com/user-attachments/assets/93c4ece0-6437-4463-bbb8-cb17364ed6b0)

When the verbose flag setting is set, these informational nodes will be shown to the user.  By default, they will be hidden.  Filtering will be done based whether or not the `activityInfoContext` was added to the tree item's context value.

`Todo: Define/implement verbose flag and filtering logic.`

##### 3. Progress Reporting
Historically, progress reporting via the `AzureWizardExecuteStep` has been used to provide live description updates to the activity tree item. As activity children become the standard method for displaying this information, the necessity of updating live progress through the execute method's progress diminishes. Moving forward, the convention is to omit progress reporting unless there are specific reasons to do so.