# Fix Wiki Push When Page Unchanged

This PR addresses an issue where the wiki page update process would fail if there were no changes made to the generated wiki page. 

## Purpose

The main purpose of this PR is to enhance the reliability of the wiki update process by ensuring it doesn't fail when no changes are made to the wiki page. 

## Key Changes

The key change in this PR is in the `scripts/update-wiki-from-pr.ps1` file. 

## Usage Instructions

No specific usage instructions are needed as this change is part of the automated wiki update process. 

Please note, during testing, the command `apt-get install -y powershell` may fail with the message `Unable to locate package powershell`. This is a known issue and does not impact the changes made in this PR.
