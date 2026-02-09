**Overview**

Hotel Checkout Management is a serverless API for managing hotel rooms, bookings, and automated checkout. It supports role-based access, JWT authentication, and booking availability checks with DynamoDB-backed scheduling.

**Key Features**

* JWT-based auth with role-aware access control
* Room inventory and availability by category
* Booking creation and retrieval per user
* Automated checkout via scheduler which updates booking status and generates invoice
* Email invoice to guest upon checkout

**Tech Stack**

* API Gateway 
* Lambda (Python 3.13)
* DynamoDB (single-table design)
* EventBridge Scheduler
* SES
