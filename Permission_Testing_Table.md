# Permission Testing Table - Huntd

This table outlines the access permissions for different user roles within the Huntd application.

| Feature / Action | Guest (Logged Out) | Candidate (Authorized) | Recruiter (Authorized) |
| :--- | :--- | :--- | :--- |
| **Main Page** | | | |
| View Landing Page | ✅ Yes | ✅ Yes (Engineers view) | ✅ Yes (Recruiters view) |
| Sign Up / Sign In Form | ✅ Yes | ❌ No (Redirected/Banner) | ❌ No (Redirected) |
| **Candidates** | | | |
| View Candidates List | ✅ Yes | ✅ Yes | ✅ Yes |
| Use Filters (Role, Tech, etc.) | ❌ No (Prompt to Login) | ✅ Yes | ✅ Yes |
| View Candidate Card (Short Info) | ✅ Yes | ✅ Yes | ✅ Yes |
| View Full Candidate Profile | ❌ No | ✅ Yes | ✅ Yes |
| View Candidate Contacts | ❌ No | ❌ No (Own profile only) | ⚠️ Conditional (After Chat) |
| **Jobs & Companies** | | | |
| View Web3 Companies List | ✅ Yes | ✅ Yes | ✅ Yes |
| View Jobs List | ✅ Yes (Limited/Observer) | ✅ Yes | ✅ Yes |
| View Job Details | ⚠️ Limited | ✅ Yes | ✅ Yes |
| Apply for Job (1-Click) | ❌ No (Prompt to Login) | ✅ Yes | ❌ No |
| Post a Job | ❌ No | ❌ No | ✅ Yes |
| Import from ATS | ❌ No | ❌ No | ✅ Yes |
| **Communication** | | | |
| Initiate Chat | ❌ No | ❌ No | ✅ Yes |
| Reply to Chat | ❌ No | ✅ Yes | ✅ Yes |
| Archive Chat | N/A | ✅ Yes | ✅ Yes |
| **Profile** | | | |
| Edit Own Profile | N/A | ✅ Yes | ✅ Yes |
| Switch Role (Cand <-> Recr) | N/A | ✅ Yes | ✅ Yes |
| Connect Socials | N/A | ✅ Yes | ✅ Yes |

**Legend:**
*   ✅ **Yes**: User has full access to this feature.
*   ❌ **No**: User cannot access or see this feature.
*   ⚠️ **Conditional**: Access is restricted based on specific state (e.g., chat started).
