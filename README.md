# Atlassian tricks

A collecting of instructions for Atlassian products.

## Check users Atlassian ID

### Jira
1. Hover on the username of an Atlassian user. A menu should pop up. 
2. Select `View profile`
3. Now check ID from the URL `https://domain.atlassian.net/jira/people/xxxxyyyyzzzzwwww12345678`
    * `xxxxyyyyzzzzwwww12345678` is the ID

## How to assign tickets from one user to another

1. Search with JQL. Change the user ID. The user ID can be checked as stated above.
    * `assignee = xxxxyyyyzzzzwwww12345678 AND status not in (Done, Closed)`
1. Select three horizontal dots on right up and click `Bulk change all x issue(s)`
1. Select the issues.
1. Edit Issues
1. Check `Change Assignee` and set desired assignee.
