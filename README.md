# ROOB

**Flood awareness and community safety alerts**

![Status](https://img.shields.io/badge/status-concept-orange)
![Documentation](https://img.shields.io/badge/type-documentation_only-blue)
![License](https://img.shields.io/badge/license-TBD-lightgrey)

> **Project Status: Concept / Documentation Only**  
> ROOB is a documented project idea. The application, database, APIs, and user interface have not been implemented.

## Overview

ROOB is a proposed flood-awareness platform that presents verified alerts, community observations, and practical safety information. The concept emphasizes clear severity, reliable sourcing, and prompt access to instructions.

## Real-World Problem

Flood information can be fragmented across agencies and social media. Unclear or outdated information may cause confusion, while conflicting reports can make it difficult for residents to decide when and how to act.

## Proposed Solution

ROOB would organize location-based warnings and community reports with visible timestamps and source labels. A future implementation could support role-based publishing and moderation while making official sources distinguishable from unverified observations.

## Target Users

| User group | Primary need |
|---|---|
| Residents | Timely, understandable local flood information |
| Community responders | Coordinate observations and safety notices |
| Emergency administrators | Publish and manage official alerts |
| Local organizations | Share preparedness guidance |

## Main Objectives

- Present clear flood status information.
- Reduce confusion caused by duplicate or outdated reports.
- Improve community preparedness.
- Support responsible reporting and alert review.

## Planned Features

- Location-based alert feed
- Alert severity and status levels
- Official and community report classifications
- Timestamp and source visibility
- Safety guidance and preparation checklists
- Community observations with moderation
- Alert subscriptions
- Emergency response resource directory

## User Roles

- **Guest:** View public alerts and safety guidance.
- **Resident:** Subscribe and submit community observations.
- **Responder:** Verify reports and publish operational updates.
- **Administrator:** Manage alert sources, categories, and system users.

## Proposed Technology Stack

| Area | Proposed tools |
|---|---|
| Frontend | React, Vite, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB with Mongoose |
| Authentication | JWT and role-based authorization |
| Notifications | Configurable push, SMS, or email provider |
| Maps | Map provider selected during implementation |

## Proposed System Architecture

The proposed system separates public alert delivery, report verification, notification rules, source administration, and the database. Integrations with official alert providers would require separate provider credentials and validation.

```text
Residents | Responders | Admins
              |
         React Web App
              |
           REST API
              |
 Alerts | Reports | Subscriptions
              |
            MongoDB
```

## Future Development Roadmap

1. Define alert severity and source-verification standards.
2. Design accessible alert and safety screens.
3. Implement alerts, reports, and subscriptions.
4. Add moderation and role-based publishing.
5. Integrate approved external sources when available.
6. Conduct accuracy, usability, and safety testing.

## Security and Privacy Considerations

- Clearly label official and community sources
- Never present unverified reports as guaranteed facts
- Encrypt sensitive account and subscription data
- Restrict alert publication to authorized roles
- Provide opt-in notifications and unsubscribe controls
- Protect location data and minimize retention

## Potential Impact

ROOB could improve access to understandable flood information and community observations. It must not be presented as a replacement for emergency authorities or official evacuation instructions.

## Contribution Guidelines

- Do not add fake data or claims of official integration.
- Document alert severity definitions and sources.
- Include tests for alert ordering and publication permissions.
- Avoid collecting sensitive location histories.
- Never commit credentials or notification tokens.

## License

The future project license is to be determined.
