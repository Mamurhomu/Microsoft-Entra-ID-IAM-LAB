# Microsoft Entra ID — Enterprise IAM Lab

**Author:** Mamurhomu Adugbo | MAMUSEC Security Operations  
**Lab date:** December 16, 2026  
**Status:** Phase 1 complete; Conditional Access enforcement pending.

## Overview

Hands-on identity and access management (IAM) practice in a dedicated Microsoft Entra lab tenant. The project demonstrates delegated administration, least privilege, MFA validation, identity log analysis and safe Conditional Access deployment.

## Environment

- Microsoft Entra ID, upgraded from Free to a P2 trial
- 13 lab identities and departmental security groups at baseline
- Microsoft Authenticator, Entra audit logs, Entra sign-in logs
- Separate administrator, Help Desk and Finance test accounts

## 1. Privileged access baseline

Reviewed existing users, groups and Global Administrator assignments. Confirmed MFA requirements were satisfied in an administrator sign-in and identified Security Defaults as the applied authentication policy. Reviewed existing MFA token claims, rather than assuming that every sign-in prompts for a new challenge.

## 2. Group-based RBAC and delegated administration

Created an assigned-membership, role-assignable security group named `RBAC-Helpdesk-Administrator` and assigned the built-in Helpdesk Administrator directory role to that group. Added the Help Desk test identity as a member.

```mermaid
flowchart TD
    R[Helpdesk Administrator directory role] --> G[Role-assignable security group]
    G --> U[Help Desk test identity]
    U --> A[Standard Finance test account: password reset permitted]
    U --> B[Global Administrator: password reset denied]
```

| Authorization test | Observed result |
|---|---|
| Password reset capability for a standard Finance test account | Allowed |
| Password reset attempt against a Global Administrator | Denied |

These tests demonstrated positive and negative authorization validation and the principle of least privilege. The administrative password-reset event's actor and target were not independently verified in the audit logs during this session.

## 3. Identity security monitoring

Reviewed user-management audit events, self-service password changes, security-information registration and authentication-method updates. Distinguished user-initiated activity from service-initiated directory changes.

Investigated interactive sign-ins, authentication requirements, MFA claims, browser and device context, application/resource information and policy evaluation. An event's success status alone does not establish that the activity was authorized.

## 4. Conditional Access — report-only pilot

| Setting | Configuration |
|---|---|
| Policy | CA-001-Require-MFA-Finance |
| Target identity | Finance test account |
| Target resources | All resources |
| Grant | Require multifactor authentication |
| State | Report-only |

Used the What If simulator to test policy applicability.

| Test identity | Observed simulation result |
|---|---|
| Finance | Policy applies |
| Help Desk | No applicable Finance policy |

The client-app scope requires final review. Actual custom-policy evaluation and live enforcement have not yet been validated.

## 5. Troubleshooting and root cause

**Symptom:** Attempting to enable the Conditional Access policy returned an error indicating Security Defaults must be disabled first.

**Root cause:** Security Defaults remained enabled in the tenant.

**Decision:** Retain the baseline security controls rather than disable protection prematurely. Prepare and validate replacement policies and emergency access before the migration.

## Next phase

- Verify licensing for all covered identities.
- Establish and test dedicated emergency access arrangements.
- Review the pilot's user, resource and client-app scope.
- Stage baseline MFA and legacy-authentication blocking policies.
- Plan a controlled cutover from Security Defaults with no unnecessary protection gap.
- Validate actual policy decisions using interactive sign-in logs.
- Explore Privileged Identity Management and access reviews.

## Portfolio skills demonstrated

Microsoft Entra administration · IAM · RBAC · delegated access · least privilege · MFA · identity security monitoring · Conditional Access simulation · security change management · troubleshooting.

## Evidence handling

This public-facing case study intentionally omits raw screenshots, credentials, account email addresses, tenant and object IDs, session identifiers, public IP addresses, billing details and other potentially sensitive information. Any future evidence should be reviewed and permanently redacted before publication.
