# Server Core / Remote Administrator Tools
In this lab we used group policy to allow or deny privilege.

## Deliverable 5
1. Create a GPO in the domain, don't link it
2. Name the GPO
3. Click edit on the GPO
4. Go to drive maps and make a new mapped drive
5. Under Mapped Drive Properties do the following
* Action: Update
* Location: fs01-nathan\Sales
* Label as: SalesDrive
* Drive Letter: S
* Reconnect: Check this box
6. Click the common tab
* Add the security group Sales-Users
* Save and exit
7. Run the command gpupdate /force to update the group policy
8. Log into wks01 as Alice
9. Open file explorer and look for the S drive in the sales folder