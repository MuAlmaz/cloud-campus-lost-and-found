# Campus Lost & Found Cloud Board (with Image Tagging)

## Problem Statement
Every day on campus, students misplace personal items such as university IDs, keys, chargers, and notebooks across lecture halls and cafeterias. Currently, lost-item reports are scattered across unorganized student chat groups or physical security desks, making it difficult for owners to locate their belongings before they are permanently lost.

## Proposed Cloud Idea
- **Cloud Object Storage (e.g., AWS S3 / Google Cloud Storage):** Students or campus security upload a quick photo of a found item alongside the building/room location and timestamp.
- **Cloud AI Image Tagging (e.g., Amazon Rekognition / Cloud Vision):** Automatically analyzes uploaded photos to generate searchable labels (e.g., "keys", "black backpack", "student ID", "water bottle") without manual typing.
- **Serverless Search & Notification:** Owners filter items by category, date, or campus building and receive an instant alert when a matching item is posted.
- **Automated Archiving:** Cloud lifecycle rules automatically archive claimed or older posts to keep the board clean and low-cost.

## Target Users
- Students who lose or find items on campus
- Campus security staff who receive and hand over found items
- Faculty who may lose or find items in classrooms and offices

## Key Benefits
- **Faster recovery:** AI tags (such as "keys" or "charger") make items easy to search and match with owners.
- **Centralized hub:** One cloud board replaces scattered chat groups and desk visits.
- **Low maintenance:** Cloud storage and AI tagging are managed services, so the campus needs little manual upkeep.
