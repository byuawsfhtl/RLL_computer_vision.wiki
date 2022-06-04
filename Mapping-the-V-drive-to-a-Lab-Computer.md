# File explorer method

When the V drive doesn't show up on a lab computer, add it by opening a file explorer, going to "This PC." Go to the Computer tab and select "Map Network Drive." Select V from the dropdown menu and enter the following path:

\\\DFS1\FHSS\NAS(V)

Once it is mapped, if you do not have access, email Dr. Price to grant you permission to access it.

***

# Command line method

Type the following command into a command prompt: `net use V: \\DFS1\FHSS\NAS(V)`