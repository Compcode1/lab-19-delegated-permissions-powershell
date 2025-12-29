LAB 19 — DELEGATED PERMISSIONS: CUSTOM API VIA MICROSOFT GRAPH POWERSHELL  
(NARRATIVE + SIMPLIFYDEEP + CONNECTIONDEEP)

PURPOSE OF THIS LAB  
This lab proves, at a directory-object level, how delegated permissions between two applications are created, stored, and enforced in Microsoft Entra ID (Identity Directory) using Microsoft Graph PowerShell.  
This lab deliberately does NOT rely on a successful runtime sign-in. Instead, it focuses on **authorization state**, which is exactly how SC-300 exam questions are framed.

This lab is the PowerShell counterpart to Lab 18 (UI-based Custom API + Interactive Client).

────────────────────────────────────────────────────────
NARRATIVE (REAL-WORLD STORY)
────────────────────────────────────────────────────────

• A company builds an internal API (“Custom API”) that exposes business data.
• The API does not authenticate users itself.
• Microsoft Entra ID acts as the authorization broker.
• A separate interactive client application (“Interactive Client”) is used by employees.
• Employees sign in to the client.
• The client needs permission to call the API *on behalf of the signed-in user*.
• An administrator pre-approves this relationship so users are not prompted.

Actors in this lab:
• User 4 → an employee
• lab18-interactive-client → interactive client app
• lab-18-custom-api → resource API
• Microsoft Entra ID → identity + authorization authority
• Microsoft Graph → configuration surface

────────────────────────────────────────────────────────
SIMPLIFYDEEP CORE RULES (MEMORIZE)
────────────────────────────────────────────────────────

• Client applications REQUEST delegated scopes
• Resource applications DEFINE delegated scopes
• Consent is NOT stored on users
• Consent is NOT stored on app registrations
• Consent IS stored as a directory object:
  → Oauth2PermissionGrant
• Delegated consent links:
  Client Service Principal ↔ Resource Service Principal
• PowerShell configures state; runtime execution is separate

────────────────────────────────────────────────────────
PHASE 1 — IDENTIFY THE RESOURCE APPLICATION (CUSTOM API)
────────────────────────────────────────────────────────

Goal:
Identify the application that owns the delegated scope.

PowerShell:
Get-MgApplication -Filter "displayName eq 'lab-18-custom-api'"

Captured:
• Application (Client) ID
• Application Object ID

Key understanding:
This object defines WHAT permissions exist, not WHO can use them.

────────────────────────────────────────────────────────
PHASE 2 — IDENTIFY THE RESOURCE SERVICE PRINCIPAL
────────────────────────────────────────────────────────

Goal:
Locate the tenant-local identity of the API.

PowerShell:
Get-MgServicePrincipal -Filter "appId eq '7632a06f-f748-444a-95a8-d08a73d1530b'"

Captured:
• Resource Service Principal Object ID

Key understanding:
Permissions are always granted TO service principals, never to app registrations.

────────────────────────────────────────────────────────
PHASE 3 — IDENTIFY THE DELEGATED SCOPE ON THE RESOURCE
────────────────────────────────────────────────────────

Goal:
Confirm the delegated scope exists and is named correctly.

PowerShell:
(Get-MgApplication -ApplicationId '9bfd2d7a-ea2e-4e01-b806-a46e557b9c5f').Api.Oauth2PermissionScopes

Result:
• Scope Value: access_as_user
• Meaning: client may access the API on behalf of the signed-in user

Key understanding:
Delegated scopes live on the resource application definition.

────────────────────────────────────────────────────────
PHASE 4 — IDENTIFY THE CLIENT APPLICATION
────────────────────────────────────────────────────────

Goal:
Identify the application that will request access.

PowerShell:
Get-MgApplication -Filter "displayName eq 'lab18-interactive-client'"

Captured:
• Client Application (Client) ID
• Client Application Object ID

Key understanding:
This object declares intent only. It does not receive consent.

────────────────────────────────────────────────────────
PHASE 5 — IDENTIFY THE CLIENT SERVICE PRINCIPAL
────────────────────────────────────────────────────────

Goal:
Locate the tenant-local identity of the client.

PowerShell:
Get-MgServicePrincipal -Filter "appId eq '70c49b11-e728-426b-ad7c-64c00826c851'"

Captured:
• Client Service Principal Object ID

Key understanding:
This is the object that is authorized to call the resource.

────────────────────────────────────────────────────────
PHASE 6 — CREATE THE DELEGATED CONSENT GRANT (CRITICAL)
────────────────────────────────────────────────────────

Goal:
Create admin-granted delegated consent for all users.

PowerShell:
New-MgOauth2PermissionGrant `
  -ClientId "98e65bd3-0729-45ac-b248-b37c2347051b" `
  -ConsentType "AllPrincipals" `
  -ResourceId "6d3fb3df-3ad9-4bfe-9aa1-339329974ef8" `
  -Scope "access_as_user"

What this creates:
• An Oauth2PermissionGrant directory object
• ConsentType = AllPrincipals (admin consent)
• No user-specific binding

Verification:
Get-MgOauth2PermissionGrant -Filter "clientId eq '98e65bd3-0729-45ac-b248-b37c2347051b'"

Key understanding:
This is the ONLY authoritative record of delegated consent.

────────────────────────────────────────────────────────
PHASE 7 — AUDIT LOG EVIDENCE (WHAT EXISTS)
────────────────────────────────────────────────────────

Sign-in Logs:
• NONE (expected)
• No user authenticated
• No token issued

Audit Logs:
• PRESENT
• Category: ApplicationManagement
• Activity: Add delegated permission grant
• Initiated by: administrator

Key understanding:
Delegated consent produces audit evidence, not authentication evidence.

────────────────────────────────────────────────────────
WHY USER 4 STILL CANNOT “SEE” OR LAUNCH THE APP
────────────────────────────────────────────────────────

Important distinction:
• Authorization state ≠ runtime execution

This lab:
• Configured identity + consent
• Did NOT perform OAuth authorization
• Did NOT issue tokens
• Did NOT create sign-in history

Result:
• User 4 does NOT see the app in My Apps
• This is correct and expected

Lab 10 appears because it HAS execution history.
Lab 18/19 do not because they do NOT.

────────────────────────────────────────────────────────
EXAM MAPPING (SC-300)
────────────────────────────────────────────────────────




Authoritative Facts Established by This Lab (SimplifyDeep)
Delegated consent is a directory object

Delegated consent is stored as an Oauth2PermissionGrant object in Microsoft Entra ID. It is not stored on the user, the client app registration, or the resource app registration.

Permission configuration ≠ authorization

Defining scopes and requesting permissions does not authorize access. Authorization occurs only when a delegated consent grant exists.

Service principals are the enforcement boundary

Delegated consent always links:

A client service principal

A resource service principal

Applications (definitions) are never authorized directly.

Admin-granted delegated consent is user-agnostic

When ConsentType = AllPrincipals, no user-specific consent record exists. Any user may later obtain a delegated token without being prompted.

Authorization state exists independently of sign-in

Delegated consent can be fully configured even if:

No user has signed in

No tokens have been issued

No sign-in logs exist

This state is enforced when runtime execution eventually occurs.

Audit logs reflect authorization changes, not usage

Creation of a delegated consent grant produces audit log entries, not sign-in logs. Sign-in logs only appear when authentication and token issuance occur.

Visibility is a runtime artifact

Application visibility (My Apps, tiles, recent activity) is created by execution, not by consent. Consent alone does not make an app appear.

One-sentence consolidation (exam-grade)

Delegated consent is the stored authorization decision that allows Entra ID to issue delegated tokens; without the Oauth2PermissionGrant object, delegated access does not exist, regardless of configured permissions.



────────────────────────────────────────────────────────
LAB 19 STATUS
────────────────────────────────────────────────────────

Completed successfully.

Identity configuration:
COMPLETE

Authorization state:
COMPLETE

Runtime execution:
INTENTIONALLY NOT PERFORMED

This lab establishes the **mental model required to correctly answer delegated-permission exam questions**, independent of UI behavior or application code.
