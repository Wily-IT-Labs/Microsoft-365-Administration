# Lab 01 — Microsoft 365 Tenant Setup & Administration

## Overview

This hands-on lab establishes a Microsoft 365 Business Premium trial tenant for WilyTech, a simulated enterprise environment. The lab focuses on initial cloud administration, subscription validation, role-based access control (RBAC), and service monitoring using the Microsoft 365 admin center.

## Environment

| Component | Configuration |
|---|---|
| Organization | WilyTech (simulated enterprise) |
| Subscription | Microsoft 365 Business Premium trial |
| License inventory | 25 total; 1 assigned; 24 available at time of review |
| Identity and endpoint services | Microsoft Entra ID P1 and Microsoft Intune Plan 1 |
| Domain | Microsoft-provided onmicrosoft.com domain; healthy |
| Administration | Browser-based Microsoft 365 admin center |

## Objectives and implementation

### 1. Tenant and subscription validation

Accessed the admin center, verified the active Business Premium trial and reviewed the license inventory.

![Admin Center Dashboard](screenshots/01-Admin-Center-Dashboard.png)

![Business Premium Subscription](screenshots/02-Business-Premium-Subscription.png)

![License Inventory](screenshots/03-License-Inventory.png)

### 2. Service plan verification

Reviewed the assigned license service plans and confirmed that Entra ID P1 and Intune Plan 1 were enabled.

![Entra ID and Intune](screenshots/04-Entra-ID-and-Intune.png)

### 3. Domain verification

Verified that the default Microsoft-provided domain was marked Healthy. No custom domain was purchased or configured.

![Default Domain Health](screenshots/05-Default-Domain-Health.png)

### 4. Help desk configuration

Configured organization help desk information and confirmed the Saved notification. End-user visibility was not tested.

![Help Desk Configuration](screenshots/06-Help-Desk-Configuration.png)

### 5. Administrative roles and RBAC

Reviewed role categories, the Global Administrator role description and its permissions. Applied the principle of least privilege conceptually; no administrative role changes were made.

![Role Assignments](screenshots/12-Role-Assignments.png)

![Global Administrator Role](screenshots/13-Global-Administrator-Role.png)

![Global Administrator Permissions](screenshots/07-Global-Administrator-Permissions.png)

### 6. Service health monitoring

Reviewed active advisories and investigated issue MO1557494, which reported degraded organization-information visibility across Exchange Online, Microsoft 365 and Teams. A support technician should correlate symptoms, document the issue ID and monitor updates before attempting unnecessary endpoint remediation.

![Service Health Overview](screenshots/08-Service-Health-Overview.png)

![Service Health Issue Details](screenshots/09-Service-Health-Issue-Details.png)

### 7. Message Center and change awareness

Reviewed announcement MC1575980 concerning Current Channel updates for Microsoft 365 Apps, with gradual rollout beginning December 1, 2026. The notice indicated no action was required for clients configured to update automatically from the Office CDN; manually managed deployments require separate planning.

![Message Center Overview](screenshots/10-Message-Center-Overview.png)

![Message Center Update Details](screenshots/11-Message-Center-Update-Details.png)

## Results

- Established access to the Microsoft 365 administration environment.
- Verified subscription status, license availability, included identity and endpoint services, and domain health.
- Saved help desk configuration and reviewed administrative permissions.
- Practiced service incident investigation and change notification review.

## Skills demonstrated

Microsoft 365 administration, subscription and license inventory review, RBAC fundamentals, service health monitoring, incident triage, and change awareness.

## Scope and privacy

This is a training tenant, not a production deployment. User provisioning, role assignment testing, endpoint enrollment, and hybrid identity integration are outside this lab's scope. Screenshots are selected from the actual lab and sensitive account identifiers are obscured. No passwords or payment details are included.

## Next lab

Lab 02 — User and License Management.
