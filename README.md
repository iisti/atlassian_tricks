# Atlassian tricks

A collecting of instructions for Atlassian products.

## Check users Atlassian ID

### Jira

1. Hover on the username of an Atlassian user. A menu should pop up. 
2. Select `View profile`
3. Now check ID from the URL
  * Format 1: `https://domain.atlassian.net/jira/people/xxxxyyyyzzzzwwww12345678`
    * ID: `xxxxyyyyzzzzwwww12345678`
  * Format 2: `https://home.atlassian.com/o/12345678-0000-1111-2222-xxxxxxxxxx/people/123456:zzzzzzzz-1111-2222-3333-asdf12345678?cloudId=xxxxxxxx-1111-5555-asdf-123456781234`
    * ID: `123456:zzzzzzzz-1111-2222-3333-asdf12345678?`

## How to assign tickets from one user to another

1. Search with JQL. Change the user ID. The user ID can be checked as stated above.
    * `assignee = xxxxyyyyzzzzwwww12345678 AND status not in (Done, Closed)`
1. Select three horizontal dots on right up and click `Bulk change all x issue(s)`
1. Select the issues.
1. Edit Issues
1. Check `Change Assignee` and set desired assignee.
