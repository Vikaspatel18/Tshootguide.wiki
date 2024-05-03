### Ticket : Restoring Deleted Helpdesk Account in Active Directory

#### Context:

The helpdesk account has been accidentally deleted from Active Directory, causing significant disruption as this account is used for elevated tasks.

#### Tools Used:

- Active Directory Users and Computers
- Active Directory Administrative Center

#### Resolution Techniques:

1. **Restoring the Deleted Account**: Use Active Directory Recycle Bin to restore deleted accounts.
2. **Re-enabling the Account**: Ensure the account is active and capable of performing required functions.

#### Detailed Steps:

1. Confirm the deletion and impact with the IT director.
2. Open Active Directory Administrative Center.
3. Enable Recycle Bin if not already enabled (this is a one-time action and must be done before deletion occurs).
4. Navigate to "Deleted Objects" and locate the deleted helpdesk account.
5. Restore the account.
6. Verify the account is functioning by checking permissions and roles.
7. Document the action taken and close the ticket.
