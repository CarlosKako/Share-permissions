<p align="center">
<img width="804" height="504" alt="image" src="https://github.com/user-attachments/assets/2b822757-9b25-4908-badf-29937ba65194" />

</p>

<h1>Exploring File Share Permissions</h1>
This tutorial, we created and shared folders with different permission levels, tested user access, and then used a security group to control access to a Finance share.<br />


<h2>Preparing the Environment</h2>

Log into DC-1 using your domain administrator account. On Client-1, sign in as a standard domain user (not an admin).


<h2>Configuration Steps</h2>

<p>
<img width="1082" height="484" alt="image" src="https://github.com/user-attachments/assets/93d946a7-11af-467a-a332-801873e226f1" />

</p>
<p>
Setting up shared folders
On DC-1:

Inside the C:\ drive, create four folders:

Share_Read

Share_Write

Admins_Only

Finance

Share each folder and configure these permissions:

Share_Read → grant Domain Users read-only access.

Share_Write → grant Domain Users modify rights.

Admins_Only → restrict access to Domain Admins only.

Leave Finance untouched for now.
</p>
<br />

<p>
<img width="1921" height="1035" alt="image" src="https://github.com/user-attachments/assets/38a06adf-3d06-494e-846d-1121f25bcece" />

</p>
<p>
From Client-1:

Open Run (Win + R) and enter \\dc-1.

Try to open each shared folder:

You should only be able to view items in Share_Read.

In Share_Write, you should be able to add or delete files.

Admins_Only should deny entry completely.

Take note of how permissions differ based on the setup.
</p>
<br />

<p>
<img width="1124" height="633" alt="image" src="https://github.com/user-attachments/assets/5e423edd-3afa-443b-a638-516eefc8f72b" />

</p>
<p>
Testing Finance folder permissions

On Client-1, try accessing the Finance folder as the standard user → you’ll get access denied.

Add that same user into the Finance_Team group on DC-1.

After the user logs off and back on to Client-1, try again → this time the user should have full access to the Finance share.
</p>
<br />
</p>
<br />

<p>
<img width="1921" height="1041" alt="image" src="https://github.com/user-attachments/assets/dcf8a2a9-49fe-41fa-a386-6d7d2ed61201" />

</p>
<p>
✅ End result: You’ve now confirmed how share permissions work at the user level, and how group membership can be used to grant or restrict access in a domain environment.
