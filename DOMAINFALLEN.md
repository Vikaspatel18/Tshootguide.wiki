### Ticket : Computer has fallen off the domain

### Context:

The user "Jimmy" is unable to log into his computer because the trust relationship between his workstation and the primary domain has failed.

### Tools Used:

- Local admin access on the workstation
- Active Directory Users and Computers on the server

### Resolution Techniques:

1. **Diagnosing the Trust Issue**: Verify if the computer is still recognized in the domain by checking Active Directory.
2. **Rejoining the Domain**: Log into the workstation as a local administrator to remove and then re-add the computer to the domain.

### Detailed Steps:

1. Verify user complaint and attempt to log in to confirm the issue.
2. Access the server's Active Directory and check if the computer account exists or is disabled.
3. Log into the affected computer using a local administrator account.
4. Remove the computer from the domain and add it to a workgroup, then restart.
5. Re-add the computer to the domain and restart again.
6. Test user login to confirm the resolution.
7. Document the process and close the ticket.
