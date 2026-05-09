<p align="center">
<img width="804" height="504" alt="image" src="https://github.com/user-attachments/assets/2b822757-9b25-4908-badf-29937ba65194" />
</p>

<h1>Active Directory — File Share Permissions and Security Groups</h1>
This project demonstrates how to create shared network folders with different permission levels in a domain environment, test access from a client machine, and use Active Directory security groups to control access to a restricted folder.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines / Compute)
- Remote Desktop Protocol (RDP)
- Active Directory Domain Services (AD DS)
- Windows Server 2022
- NTFS and Share Permissions

<h2>Operating Systems Used</h2>

- Windows Server 2022 (DC-1)
- Windows 10 Pro (21H2) (Client-1)

<h2>High-Level Steps</h2>

1. Create shared folders with different permission levels on DC-1
2. Test folder access from Client-1 as a standard user
3. Create a Finance_Team security group in Active Directory
4. Restrict the Finance folder to Finance_Team members only
5. Add a user to Finance_Team and verify access is granted

---

<h2>Step 1 — Create Shared Folders on DC-1</h2>

<p>
<img width="1082" height="484" alt="image" src="https://github.com/user-attachments/assets/93d946a7-11af-467a-a332-801873e226f1" />
</p>
<p>
Logged into DC-1 as <strong>mydomain.com\jane_admin</strong>, I navigated to the C:\ drive and created four folders:

- <strong>Share_Read</strong>
- <strong>Share_Write</strong>
- <strong>Admins_Only</strong>
- <strong>Finance</strong>

I right-clicked each folder, went to <strong>Properties → Sharing → Advanced Sharing</strong>, and configured the following share permissions:

| Folder | Permission | Assigned To |
|---|---|---|
| Share_Read | Read | Domain Users |
| Share_Write | Read / Write | Domain Users |
| Admins_Only | Read / Write | Domain Admins |
| Finance | None yet | To be configured |

</p>
<br />

---

<h2>Step 2 — Test Access from Client-1 as a Standard User</h2>

<p>
<img width="1921" height="1035" alt="image" src="https://github.com/user-attachments/assets/38a06adf-3d06-494e-846d-1121f25bcece" />
</p>
<p>
I logged into Client-1 as a standard domain user (not an admin) and opened <strong>Run → \\dc-1</strong> to browse the network shares. I tested each folder:

| Folder | Result |
|---|---|
| Share_Read | Could open and view files — could not modify |
| Share_Write | Could open, create, and delete files |
| Admins_Only | Access denied — correct behavior |
| Finance | Access denied — no permissions configured yet |

This confirmed that share permissions are enforced correctly based on group membership.
</p>
<br />

---

<h2>Step 3 — Create a Finance_Team Security Group and Restrict the Finance Folder</h2>

<p>
<img width="1124" height="633" alt="image" src="https://github.com/user-attachments/assets/5e423edd-3afa-443b-a638-516eefc8f72b" />
</p>
<p>
Back on DC-1, I opened <strong>Active Directory Users and Computers</strong> and created a new Security Group named <strong>Finance_Team</strong>. I then went back to the <strong>Finance</strong> folder properties and assigned <strong>Finance_Team Read/Write</strong> share permissions. This means only users who are members of Finance_Team can access the Finance share.
</p>
<br />

---

<h2>Step 4 — Add User to Finance_Team and Verify Access</h2>

<p>
<img width="1921" height="1041" alt="image" src="https://github.com/user-attachments/assets/dcf8a2a9-49fe-41fa-a386-6d7d2ed61201" />
</p>
<p>
In ADUC, I located the standard user account being used on Client-1 and added it to the <strong>Finance_Team</strong> group. The user then logged off and back on to Client-1 so the new group membership would be recognized in their security token.

After logging back in, I navigated to <strong>\\dc-1</strong> again and opened the Finance folder — access was granted this time, confirming that security group membership successfully controls folder access.
</p>
<br />

---

<h2>Conclusion</h2>

This project demonstrated how NTFS and share permissions work together in a domain environment. Different folders were configured with different access levels, and a dedicated security group was used to manage access to a sensitive Finance share. This mirrors how IT administrators control file access in real enterprise environments — by assigning permissions to groups rather than individual users, making access management scalable and easy to maintain.
