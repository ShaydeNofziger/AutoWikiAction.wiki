# Update README with usage instructions

This pull request expands the project description in the README and provides step-by-step instructions for using the action in other repositories.

## Purpose

The main purpose of this PR is to make the project more accessible and easier to use by providing clear instructions. This will help users understand the project better and use it more effectively.

## Key Changes

- Expanded the project description in the README.
- Added step-by-step instructions for using the action in other repositories.

## Usage Instructions

To use the action in other repositories, follow these steps:

1. Navigate to the repository where you want to use the action.
2. Click on the 'Actions' tab.
3. Click on 'New workflow'.
4. In the 'Set up a workflow yourself' section, click on 'Set up a workflow yourself'.
5. In the editor, paste the following code:

```yaml
name: My Workflow

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2

    - name: Run action
      uses: my-org/my-repo@v1
```

6. Replace `my-org/my-repo@v1` with the path to the action you want to use.
7. Click on 'Start commit'.
8. Enter a commit message and click on 'Commit new file'.

## Testing

To test the changes, run the following commands:

- `git status --short`
- `git show -1 --stat`

These commands will show the status of your git repository and the changes made in the last commit, respectively.
