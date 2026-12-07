# Face Recognition Attendance: Professor Dashboard

A cloud-backed web dashboard for **face-recognition-based classroom attendance**. Professors sign in, upload class photos to AWS, manage the student roster, and review attendance records produced by the face-matching pipeline, each with a match-similarity score and a link to the source photo.

Built with **Next.js 14**, **TypeScript** and **Tailwind CSS**, backed by **Amazon S3** and **Amazon DynamoDB**.

![Next.js](https://img.shields.io/badge/Next.js-14-black) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6) ![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20DynamoDB-ff9900) ![Tailwind](https://img.shields.io/badge/Tailwind%20CSS-4-38bdf8)

---

## Features

- **Dashboard overview:** total students, students present today and absent today, computed live from DynamoDB.
- **Upload attendance:** pick a class photo and upload it straight to S3 through a short-lived **pre-signed URL**, so images never pass through the server and AWS credentials stay server-side.
- **Attendance records:** table of recognised students with date, time, **similarity score** and a link to the original photo in S3. Records can be added manually or deleted.
- **Student management:** add, update and delete students (ID, name, email, department, reference photo).
- **Responsive UI** built from shadcn/ui and Radix primitives.

## Architecture

```
┌──────────────┐  1. request upload URL   ┌─────────────────────┐
│  Next.js UI  │ ───────────────────────► │ /api/upload-url      │
│ (Professor)  │ ◄─────────────────────── │ (S3 pre-signed PUT)  │
└──────┬───────┘  2. pre-signed URL       └─────────────────────┘
       │ 3. PUT photo
       ▼
┌──────────────┐   4. face matching   ┌─────────────────────────┐
│  Amazon S3   │ ───────────────────► │ AWS-side recognition    │
│ uploads/<img>│    (AWS pipeline)    │ pipeline                │
└──────────────┘                      └────────────┬────────────┘
                                                   │ 5. write results
┌──────────────┐  6. read / write      ┌───────────▼─────────────┐
│ Next.js API  │ ◄───────────────────► │ DynamoDB                │
│ routes       │                       │  • students             │
└──────────────┘                       │  • attendance           │
                                       └─────────────────────────┘
```

<!-- Confirm and name the AWS services used for steps 4-5 (for example Rekognition and Lambda) if you want to state them explicitly. -->

This repository contains the **web application** (steps 1–3 and 6). The face-matching pipeline that populates the attendance table runs on the AWS side and is not part of this repo.

### Data model

**Students table** (`DYNAMO_STUDENTS_TABLE`), partition key `student_id`

| Field | Description |
|---|---|
| `student_id` | Unique student ID |
| `name`, `email`, `department` | Student details |
| `photo_name` | Reference photo object name in S3 |

**Attendance table** (`DYNAMO_ATTENDANCE_TABLE`), partition key `face_id`

| Field | Description |
|---|---|
| `face_id` | Unique record ID (auto-generated for manual entries) |
| `Name` | Recognised student name |
| `Date`, `Time` | When attendance was recorded |
| `Similarity` | Match confidence (%) |
| `PhotoName` | Source photo under `uploads/` in S3 |

### API routes

| Route | Methods | Purpose |
|---|---|---|
| `/api/upload-url` | GET | Returns a pre-signed S3 `PUT` URL (valid 1 hour) for `uploads/<fileName>` |
| `/api/students` | GET, POST, DELETE | List, add/update and remove students |
| `/api/attendance` | GET, POST, DELETE | List, manually add and remove attendance records |
| `/api/dashboard` | GET | Total, present-today and absent-today counts |

### Pages

| Path | Page |
|---|---|
| `/` | Sign-in |
| `/dashboard` | Overview |
| `/dashboard/upload` | Upload attendance photo |
| `/dashboard/records` | Attendance records |
| `/dashboard/students` | Manage students |

## Tech stack

- **Frontend:** Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, shadcn/ui, Radix UI, Lucide icons
- **Backend:** Next.js API routes
- **AWS:** S3 (photo storage, pre-signed uploads), DynamoDB (students and attendance), AWS SDK v3

## Getting started

### Prerequisites

- Node.js 18+
- An AWS account with an **S3 bucket** (with a CORS rule allowing `PUT` from your app origin) and two **DynamoDB tables** as described above
- An IAM user or role with permission to `s3:PutObject` and DynamoDB `Scan`, `PutItem` and `DeleteItem` on those resources

### Installation

```bash
git clone https://github.com/Indraneel-Pothuri/aws-face-recognition-attendance.git
cd aws-face-recognition-attendance
npm install
```

### Environment variables

Create a `.env.local` file in the project root:

```env
AWS_REGION=ap-south-1
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key

S3_BUCKET_NAME=your-bucket-name
DYNAMO_STUDENTS_TABLE=your-students-table
DYNAMO_ATTENDANCE_TABLE=your-attendance-table

# Used by the browser to display photos
NEXT_PUBLIC_S3_BUCKET=your-bucket-name
NEXT_PUBLIC_AWS_REGION=ap-south-1
```

`.env*` files are git-ignored. Never commit credentials.

### Run

```bash
npm run dev      # http://localhost:3000
npm run build && npm start
```

## Project structure

```
├── app/
│   ├── page.tsx                  # Sign-in page
│   ├── dashboard/                # Overview, upload, records, students pages
│   └── api/                      # upload-url, students, attendance, dashboard routes
├── components/
│   ├── login-form.tsx
│   ├── dashboard-layout.tsx      # Sidebar navigation
│   ├── dashboard-overview.tsx
│   ├── S3Uploader.tsx            # Pre-signed URL upload
│   ├── attendance-records.tsx
│   ├── manage-students.tsx
│   └── ui/                       # shadcn/ui components
├── hooks/  lib/  styles/  public/
└── package.json
```

## Known limitations

This is a demo / academic project and is not production-ready as is:

- **Sign-in is a UI mock.** It accepts any non-empty email and password and stores the display name in `localStorage`; there is no real authentication or session handling.
- **API routes are unauthenticated** and use broad `Scan` operations, so they should be protected (for example with Amazon Cognito or NextAuth) before real use.
- `components/upload-attendance.tsx` (drag-and-drop and webcam capture) currently simulates the upload; the working upload flow is `S3Uploader.tsx`.
- Attendance photo links in the records table point at a hard-coded bucket name and region; change them to use the environment variables.
- Face matching itself is handled outside this repository.

## Future improvements

- Real authentication and role-based access
- Wire webcam capture into the S3 upload flow
- Per-student and per-course attendance reports and CSV export
- Infrastructure-as-code (CloudFormation / CDK) for the AWS resources

## Author

**Indraneel Pothuri** ([@Indraneel-Pothuri](https://github.com/Indraneel-Pothuri))
