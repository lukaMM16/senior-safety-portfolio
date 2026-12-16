# Senior Safety

An Android application that helps families look after older relatives who live on their own. One side of the app runs on the older person's phone and is designed to need almost no interaction. The other side gives family members status, alerts and history.

I am developing it for a client with Flutter, native Android (Kotlin and Java) and Firebase.

> **The source code is private.** This is a commercial client project, so this repository contains documentation only. It describes the architecture, the main engineering problems and my role, without source code, credentials or user data.

| The older person's screen | A call for help, as the family sees it | All linked people |
|---|---|---|
| <img src="screenshots/senior-home.png" width="240" alt="Screen with two large buttons: I am OK and I need help"> | <img src="screenshots/sos-takeover.png" width="240" alt="Red screen of a person who needs help, with a button to take over the check"> | <img src="screenshots/family-overview.png" width="240" alt="List of three linked people with their status and who has taken over an SOS"> |

<sub>All people, times and values in the screenshots are invented.</sub>

**Contents:** [Problem](#the-problem) · [Features](#key-features) · [Stack](#technology-stack) · [Architecture](#system-architecture) · [Backend](#firebase-backend) · [Security](#authentication-and-security) · [Notifications](#push-notifications) · [Background work](#background-services-on-android) · [Challenges](#technical-challenges) · [Testing](#testing-and-troubleshooting) · [My role](#my-role) · [Screenshots](#screenshots) · [Status](#development-status)

## The problem

A family wants to know that an older parent is fine today, and to find out quickly when they are not. An app that expects the older person to open it, read a screen and respond does not work for someone who rarely uses a smartphone.

That shaped the main requirement: after a one-time setup, the older person should not have to open the app. The phone rings once a day, shows two large buttons ("I am fine" and "I need help"), and everything else happens in the background. The family configures the schedule remotely and sees the result.

## Key features

**For the older person**

- SOS request and "I am fine" confirmation
- Daily reminder that rings like an alarm clock and can be answered from the locked screen
- Step counting in the background, after consent
- Location sharing with an SOS and in the background, after consent
- No password: the device gets its own anonymous account

**For family members**

- Email and password account, linked to a senior with a one-time invitation code
- Push notifications for SOS, daily confirmation, missed confirmation and low battery
- Taking over an SOS request, so the others can see who is responding
- Remote setup of the reminder time and weekdays
- Activity history by date, including individual walks
- Map with the last shared location and a short live-tracking mode

The interface and notifications are available in seven languages: Croatian, English, German, Italian, Slovenian, Serbian and Polish.

Not every part is equally mature. See [Development status](#development-status) for what has been confirmed on real devices and what has not.

## Technology stack

| Area | Technologies |
|---|---|
| Mobile app | Flutter, Dart |
| Native Android | Kotlin, Java, foreground services, AlarmManager, broadcast receivers, sensor APIs, platform channels |
| Background jobs | WorkManager, Firebase Cloud Messaging data messages |
| Backend | Cloud Functions for Firebase (2nd gen), Node.js |
| Data | Cloud Firestore, Firestore Security Rules |
| Identity | Firebase Authentication (email/password and anonymous) |
| Maps | flutter_map with OpenStreetMap |
| Tooling | Firebase CLI and Emulator Suite, ESLint, adb, Git |

The app targets Android only.

## System architecture

The same application serves both roles. The Flutter layer contains the interface and most client logic. Work that must continue without a visible screen is written natively for Android.

```mermaid
flowchart TB
    subgraph S["Senior's phone"]
        direction TB
        SUI["Flutter UI"]
        SNA["Native Android layer<br/>reminder, steps, location"]
        SUI <-->|platform channels| SNA
    end

    subgraph M["Family member's phone"]
        MUI["Flutter UI"]
    end

    subgraph F["Firebase"]
        direction TB
        DB[("Cloud Firestore<br/>protected by Security Rules")]
        FN["Cloud Functions"]
        FCM["Cloud Messaging"]
        DB <-->|triggers and results| FN
        FN --> FCM
    end

    S <-->|"status, SOS, walks, location"| DB
    M <-->|"live status, history, schedule"| DB
    FCM -->|reminder schedule| S
    FCM -->|alerts| M
```

Both phones sign in through Firebase Authentication. Operations that change access or consent are callable functions, not direct database writes.

Design decisions that shaped the system:

- **Clients write facts, the server decides who to alert.** A phone records that an SOS was raised. Cloud Functions work out the recipients, language and retries.
- **Offline is a normal state.** Finished walks wait on the phone until the server confirms them, and using the same document ID for the same walk makes repeated uploads harmless.
- **Native code only where Flutter cannot do the job:** alarms, the lock-screen reminder, sensors and foreground services.

## Firebase backend

The backend has 12 callable functions, 5 Firestore triggers and 2 scheduled functions.

| Type | Responsibility |
|---|---|
| Callable functions | Creating the senior's profile, invitations, linking and unlinking family members, consent, privacy requests, live-location sessions |
| Firestore triggers | Reacting to SOS requests, confirmations, battery changes and schedule changes |
| Scheduled functions | Detecting missed confirmations and recovering undelivered notifications, every 5 minutes |

**Data model.** Data is grouped per senior, which keeps access rules and queries local to one family:

```mermaid
erDiagram
    SENIOR ||--o{ FAMILY_MEMBER : "is followed by (max 3)"
    SENIOR ||--o{ HELP_REQUEST : raises
    SENIOR ||--o{ ACTIVITY : "has history of"
    SENIOR ||--o{ WALK : records
    SENIOR ||--o| REMINDER_SCHEDULE : has
    SENIOR ||--o| LOCATION : "shares with consent"
    FAMILY_MEMBER |o--o{ HELP_REQUEST : "takes over"
```

Delivery jobs, invitations, rate limits and device registrations are kept in separate server-only collections that no client can read or write.

## Authentication and security

- **Two account types.** Family members sign in with email and password. The senior's phone uses an anonymous account, because a login screen would be a barrier for that user.
- **Deny by default.** Firestore Security Rules reject everything that is not explicitly allowed. They check the caller's role and family membership, as well as which fields may change, value ranges and server timestamps.
- **Sensitive changes go through the server.** Linking, invitations and consent are handled by callable functions inside transactions, so a modified client cannot add itself to a family.
- **Invitation codes** are randomly generated, expire, work once and are stored only as a hash. Attempts are rate limited per account and per IP address.
- **Race-free SOS takeover.** The rules accept a takeover only if the request is still open and the matching history entry is written in the same transaction. Two people cannot both claim the same request.
- **Consent is versioned.** Location is stored only while a valid consent exists. On the server, withdrawing consent deletes the stored background position, and a new consent does not bring old positions back.

## Push notifications

A push notification that fails silently is the worst failure this app can have, so alerts are not sent directly from a trigger. Each one is first saved as a delivery job.

```mermaid
sequenceDiagram
    participant S as Senior's phone
    participant DB as Firestore
    participant F as Cloud Functions
    participant C as Cloud Messaging
    participant M as Family phones

    S->>DB: Create help request
    DB-->>F: Document trigger
    F->>DB: Create delivery job (deterministic ID)
    F->>DB: Reserve job with a time-limited lease
    F->>C: Send to every family device
    C-->>M: Alert in the recipient's language
    F->>DB: Save the result per device
    opt Some devices were not reached
        F->>DB: Schedule retry with increasing delay
        Note over F,DB: Retried until accepted, expired or no longer needed
    end
    M->>DB: Take over the request
    DB-->>M: Other members see who is responding
```

- A deterministic job ID means that a repeated trigger event does not create a second alert.
- The lease prevents two function instances from sending the same job at once, and expires if an instance crashes.
- Retries go only to devices that have not accepted the message. Invalid device tokens are removed.
- A job is cancelled when it stops being relevant, for example when someone has already taken over the SOS.

Acceptance by Cloud Messaging is not proof that a phone displayed the alert, and a crash between sending and saving can cause a duplicate. The system favours a possible duplicate over a lost alert.

## Background services on Android

| Task | Mechanism | Notes |
|---|---|---|
| Daily reminder | Exact alarm, full-screen notification, broadcast receivers | Rings for one minute, repeats after 10 and 20 minutes without an answer |
| Schedule sync | High-priority data message handled by a native receiver | Updates the alarm even when the app process is not running |
| Step counting | Foreground service with the hardware step sensor | Groups steps into walks, uploads once per finished walk |
| Location | Foreground service with fused location | Low frequency by default, high frequency only during a live session |
| Battery | WorkManager periodic task | Writes only meaningful changes |

The reminder flow involves both phones and the server:

```mermaid
sequenceDiagram
    participant M as Family phone
    participant B as Firebase
    participant S as Senior's phone

    M->>B: Set reminder time and weekdays
    B->>S: Data message with the new schedule
    S->>S: Set exact alarm
    Note over S: At the set time the phone rings,<br/>even when locked
    alt Senior answers
        S->>B: "I am fine" or "I need help"
        B->>M: Notification
    else No answer within 30 minutes
        B->>B: Scheduled check finds no confirmation
        B->>M: Missed confirmation alert
    end
```

The missed-confirmation check runs on the server and does not depend on the senior's phone, so it also covers a phone that is switched off.

## Technical challenges

### The answer that waited for the phone to be unlocked

**Problem.** "I need help" pressed on the lock-screen reminder could reach the family only after the phone was unlocked.

**Cause.** The answer was handed to the Flutter part of the app. System logs showed that it arrived when the app was already in memory, but not when Android had to start a new instance behind a secure lock screen. Flutter does not draw frames while its screen is not visible, so the code waiting for the first frame never ran.

**Solution.** The native layer now writes the answer to Firestore itself and shows the senior whether it was sent. I confirmed on a locked phone that both answers arrive without unlocking.

### The reminder that disappeared overnight

**Problem.** The reminder worked on the day it was set, then did not ring on the following days.

**Cause.** The phone had not been restarted and the app had not been stopped by the system. The state on the device and the Android alarm history showed that the app itself had cancelled the alarm: leaving the senior's screen with the Back button also cleared the reminder.

**Solution.** Navigation no longer affects the reminder. The app also detects when the system has dropped an alarm and sets it again, and keeps a short local journal of reminder events so that a similar problem can be diagnosed from evidence. The reminder then rang the next day without the app being opened.

### Deadlines in local time

A server in UTC has to decide whether someone missed a confirmation "by 09:00 local time". That includes deadlines just before midnight and the two days a year when the clock changes. Each deadline is resolved to an exact moment for that calendar day, and one record per senior and date prevents repeated alerts. A queue ordered by the next due time means that the scheduled job reads only the seniors who are due, not all of them.

### Counting steps without losing or repeating them

Android can stop a background process at any time, and the hardware step counter resets when the phone restarts. The service stores the raw counter value together with the device's boot count, so it can work out which steps are new after an interruption. Steps are dated by the time they were taken, not when the sensor delivered them, and a walk ends after a two-minute pause. The walk-splitting logic does not depend on Android, so it can be checked separately.

### Live location without constant GPS use

Continuous GPS would drain the senior's battery. A family member opening the live map creates a short session that expires unless it is renewed. The senior's phone confirms the remaining time with the server and measures it with a monotonic clock, so a wrong system time cannot extend tracking. When the session ends, the phone returns to infrequent updates.

### Keeping battery use and cloud costs low

- Battery level is uploaded on a change of at least five points, a charger change or when it crosses the low-battery threshold.
- Outside a live session, location is uploaded at most every 10 minutes, or every 30 minutes when the phone has not moved.
- A walk is one document, regardless of its length.

These rules reduce the number of writes by design. I have not yet measured their effect on battery life in a controlled comparison.

## Testing and troubleshooting

- **Security rules tests** run against the local Firestore emulator. They cover reminder permissions, step records, and SOS location with consent, including access attempts by an unrelated user.
- **Unit and widget tests** cover the battery upload policy with its threshold and time edge cases, the warning shown when notifications are off, and how SOS and missed-confirmation states are presented to the family.
- **Static checks:** Dart analyzer for the app. ESLint must pass before Cloud Functions can be deployed.
- **Testing on physical phones** from two manufacturers: locked screen, terminated app process, reinstallation, and communication between the senior's and family member's phones.
- **Diagnosis with adb:** system logs, alarm history, app state on the device and the app's own reminder journal.

There is no CI pipeline yet, Cloud Functions do not have automated tests, and most of the interface is checked by hand. Those are the next steps I would take to improve quality.

## My role

I am the only developer on the project. I am responsible for:

- turning client requirements into working features and agreeing on changes
- the mobile app, native Android components and Firebase backend
- the data model, security rules and consent handling
- deploying Cloud Functions and security rules
- testing on physical devices, finding the cause of defects and confirming fixes

I use AI coding assistants for implementation, code review and debugging. I decide what gets built, review and approve changes, deploy them, and verify the behaviour on real devices.

### Skills this project demonstrates

| Area | Where it shows |
|---|---|
| Mobile development | Flutter app with two roles, native Android services and platform channels |
| Backend and cloud | Event-driven Cloud Functions, scheduled jobs, deployment with the Firebase CLI |
| Architecture | Split between client, native layer and server, with a delivery queue for alerts |
| Database design | Per-family document model, transactions, repeat-safe writes |
| Authentication and authorization | Two account types, role-based security rules, invitation flow |
| Service integration | Authentication, Firestore, Cloud Messaging, device sensors, location services, maps |
| Background processing | Alarms, foreground services, WorkManager, broadcast receivers |
| Security and privacy | Deny-by-default access, hashed invitations, rate limiting, versioned consent |
| Performance | Upload policies and time-limited live tracking |
| Testing and troubleshooting | Emulator tests, unit tests, device testing, diagnosis from system logs |

## Screenshots

The images on this page were rendered from the app's own screens in English, using invented people and data. No real user data is shown.

| A person who is fine | Remote reminder setup | Activity history |
|---|---|---|
| <img src="screenshots/person-okay.png" width="240" alt="Green screen of a person who is OK, with location time, battery, history and reminder"> | <img src="screenshots/reminder-schedule.png" width="240" alt="Reminder settings with large hour and minute controls and weekday selection"> | <img src="screenshots/activity-history.png" width="240" alt="History of one day with walks, the daily confirmation and an SOS that a family member took over"> |

## Development status

In active development. The app is not published on Google Play. Status as of December 2026:

| Status | Scope |
|---|---|
| **Confirmed on physical devices** | SOS and confirmation alerts, missed-confirmation alert, reminder ringing on a locked phone and on the following day, answers from the locked screen, remote schedule changes while the app process is not running, walks in the family's history, an SOS sent without an internet connection and delivered after the phone reconnects, warning a family member whose notifications are off |
| **Implemented, testing in progress** | Accuracy of step counting for very short walks and after interruptions, reminder answers without an internet connection, long-term background location and battery monitoring |
| **In progress or planned** | In-app settings for the senior to manage consent and contacts, background location recovery after a phone restart, more frequent retries through Cloud Tasks, automated backend tests and CI, Google Play release |

## About this repository

The application, its source code and its design belong to a private commercial project. This documentation is published for portfolio purposes only and does not grant any right to reuse them.

I am happy to discuss the architecture and technical decisions in an interview, within the limits of client confidentiality.

**Luka Mikac**
