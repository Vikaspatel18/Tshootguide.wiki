# Creating a Shared Mailbox in Microsoft Exchange

## Context

HR has requested the setup of a new shared mailbox for departmental communication and document sharing. This mailbox will facilitate easier collaboration and ensure that all relevant communications are accessible to designated department members.

## Tools Used

- Microsoft Exchange Admin Center
- PowerShell (optional for advanced configurations)

## Resolution Techniques

1. **Creating the Mailbox in Exchange**: Setup the new shared mailbox through the admin center, ensuring it has the necessary permissions for intended users.
2. **Configuring Access Rights**: Carefully assign 'send-as' or 'full-access' permissions to the appropriate personnel.
3. **Testing Mailbox Functionality**: Confirm that all assigned users can access and utilize the mailbox effectively, ensuring there are no issues with sending or receiving messages.

## Detailed Steps

1. Log in to the Microsoft Exchange Admin Center.
2. Navigate to 'Recipients', then 'Shared', and click '+ Add' to create a new shared mailbox.
3. Enter the required information for the new mailbox:
   - Display Name: `DepartmentName Communications`
   - Email Address: `department@company.com`
4. Configure mailbox delegation:
   - Add users who need 'Full Access' and 'Send As' permissions.
   - Ensure each user is correctly listed and permissions are accurately set.
5. Save the changes.
6. Instruct users on how to access and use the shared mailbox:
   - Provide documentation or quick reference guides if necessary.
7. Test the mailbox functionality to confirm everything is working as expected:
   - Send a test email from the shared mailbox to confirm 'send-as' functionality.
   - Check that all users can access and see the mailbox in their email clients.

## Conclusion

After completing these steps, the shared mailbox should be fully operational. It is important to monitor the mailbox usage initially to ensure there are no unexpected issues and that all users are comfortable with the new setup.
