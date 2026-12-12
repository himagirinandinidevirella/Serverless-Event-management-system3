# Serverless-Event-management-system
A cloud-native platform for creating, publishing and managing events without running any servers. Organizers create events and track registrations. Attendees browse events, register and receive email confirmations. Every backend action runs as an on-demand function, so the system scales automatically and you pay only for what you use.

Features
Secure sign-up and login with role-based access (organizer and attendee)
Create, edit, cancel and list events with capacity limits
One-click registration with duplicate and overbooking protection
Automatic confirmation and reminder emails
Direct-to-S3 image uploads for event banners
Organizer dashboard with attendee lists and registration counts
Zero server maintenance and pay-per-use pricing
Architecture
DynamoDB Streams
Web app React on S3 + CloudFront
API Gateway
Cognito JWT authorizer
Event service Lambda
Registration service Lambda
Upload URL Lambda
DynamoDB Events
DynamoDB Registrations
S3 bucket Banners
Notifier Lambda
SES / SNS
Tech stack
Layer	Service
Frontend	React (or plain HTML/JS), hosted on S3 and CloudFront
Authentication	Amazon Cognito (user pool with organizers and attendees groups)
API	Amazon API Gateway (REST)
Compute	AWS Lambda (Node.js 20 or Python 3.12)
Database	Amazon DynamoDB (on-demand capacity)
Storage	Amazon S3
Notifications	Amazon SES (email), Amazon SNS (SMS and push)
Infrastructure as code	AWS SAM (or Serverless Framework)
How a registration works
The attendee taps Register and the app sends POST /events/{id}/register with a Cognito token.
API Gateway verifies the JWT before any code runs.
The registration Lambda loads the event and checks that seats remain.
A DynamoDB conditional write saves the registration only if the user isn't already registered and capacity isn't exceeded.
DynamoDB Streams triggers the Notifier Lambda, which sends the confirmation email through SES.
Data model
erDiagram
    EVENTS ||--o{ REGISTRATIONS : has
    EVENTS {
        string eventId PK
        string title
        string description
        string location
        string startTime
        number capacity
        number registeredCount
        string organizerId
        string bannerKey
        string status
    }
    REGISTRATIONS {
        string eventId PK
        string userId SK
        string email
        string registeredAt
        string status
    }

Access patterns

Need	Query
List upcoming events	GSI on status + startTime
Get one event	eventId
Attendees of an event	Query Registrations by eventId
Events a user joined	GSI on userId
API endpoints
Method	Path	Access	Description
GET	/events	Public	List upcoming events
GET	/events/{id}	Public	Get event details
POST	/events	Organizer	Create an event
PUT	/events/{id}	Organizer	Update an event
DELETE	/events/{id}	Organizer	Cancel an event
POST	/events/{id}/register	Attendee	Register for an event
DELETE	/events/{id}/register	Attendee	Cancel a registration
GET	/events/{id}/attendees	Organizer	List registered attendees
GET	/events/upload-url	Organizer	Get a presigned S3 upload URL
Project structure
Serverless-Event-management-system/
├── backend/
│   ├── functions/
│   │   ├── events/          # create, update, delete, list
│   │   ├── registrations/   # register, cancel, list attendees
│   │   ├── notifier/        # stream-triggered email sender
│   │   └── upload-url/      # presigned S3 URL generator
│   └── template.yaml        # SAM template (all AWS resources)
├── frontend/
│   ├── src/
│   └── package.json
└── README.md
Getting started
Prerequisites
An AWS account and the AWS CLI configured (aws configure)
AWS SAM CLI
Node.js 20+
A verified sender email address in Amazon SES
Deploy the backend
bash
git clone https://github.com/<your-username>/Serverless-Event-management-system.git
cd Serverless-Event-management-system/backend

sam build
sam deploy --guided

Note the ApiUrl, UserPoolId and UserPoolClientId values printed at the end.

Run the frontend
bash
cd ../frontend
cp .env.example .env     # add ApiUrl, UserPoolId, UserPoolClientId
npm install
npm start
Host the frontend
bash
npm run build
aws s3 sync build/ s3://<your-frontend-bucket> --delete
Environment variables
Variable	Used by	Description
EVENTS_TABLE	Lambda	DynamoDB events table name
REGISTRATIONS_TABLE	Lambda	DynamoDB registrations table name
BANNER_BUCKET	Lambda	S3 bucket for event images
SENDER_EMAIL	Notifier	Verified SES sender address
REACT_APP_API_URL	Frontend	API Gateway base URL
REACT_APP_USER_POOL_ID	Frontend	Cognito user pool ID
REACT_APP_CLIENT_ID	Frontend	Cognito app client ID
Security
All write endpoints require a valid Cognito JWT
Organizer-only routes check the cognito:groups claim inside Lambda
IAM roles follow least privilege, one role per function
S3 uploads use short-lived presigned URLs, so buckets stay private
Input is validated before any database write
Cost

Every component bills per request, so a small event site typically costs a few cents per month and nothing while idle. Check the AWS Free Tier for current limits.

Roadmap
[ ] QR-code tickets and check-in
[ ] Payments with Stripe
[ ] Waitlist when an event is full
[ ] Calendar (.ics) invites
[ ] Event analytics dashboard
Contributing
Fork the repository
Create a branch: git checkout -b feature/your-feature
Commit your changes and open a pull request
License

Released under the MIT License.
