# IAM and Least Privilege

## Project overview
This project demonstrates AWS IAM permissions for a small team and one
serverless application. It follows the Principle of Least Privilege: each
role receives only the permissions needed for its assigned work.

## Assumptions and placeholders
These policies are examples for a Lambda application in `ap-south-1`.
Before using them in AWS, replace:
- `123456789012` with your 12-digit AWS account ID.
- `my-app` with your Lambda function name.
- `my-app-table` with your DynamoDB table name.
- `my-app-bucket` with your globally unique S3 bucket name.

The CloudWatch log group `/aws/lambda/my-app` must exist before the
application role writes log streams. Create it during deployment or add
a separately scoped `logs:CreateLogGroup` permission if your deployment
design requires the function to create it.

## Roles and permissions

### 1. Developer role
Policy: `policies/developer-policy.json`

Can read the named Lambda function's configuration and inspect its
CloudWatch log streams/events.

Deliberately cannot:
- update, invoke, or delete the Lambda function;
- read or modify application database records;
- upload or delete S3 objects;
- create or change IAM users, roles, or policies.

### 2. Application runtime role
Policy: `policies/application-policy.json`

Used by the application code at runtime. It can get, create, and update
items in one DynamoDB table; read and write objects under the `app-data/`
prefix in one S3 bucket; and write to the application's CloudWatch log
streams.

Deliberately cannot:
- delete DynamoDB items or tables;
- delete S3 objects or buckets;
- access objects outside the `app-data/` prefix;
- read CloudWatch logs;
- manage IAM or other AWS services.

### 3. Operations role
Policy: `policies/operations-policy.json`

Can invoke the named Lambda function and inspect its CloudWatch logs for
basic operational checks.

Deliberately cannot:
- change function code or configuration;
- delete or create application resources;
- read or modify DynamoDB records;
- upload, change, or delete S3 objects;
- administer IAM.

## Least-privilege decisions
- Every `Allow` statement names specific API actions; no `Action: "*"` is used.
- Resource ARNs are scoped to the named function, table, bucket prefix,
  and log group/streams rather than granting account-wide access.
- The S3 bucket-list permission is constrained to the `app-data/` prefix.
- Human roles (Developer and Operations) are separate from the application
  runtime role so application credentials are not used for human access.

## Validation notes
Review the policies against the actual resource names and AWS service
authorization requirements before attaching them. Some AWS list/describe
actions do not support resource-level permissions in every API; if AWS
requires `"Resource": "*"`, keep that permission in a separate statement
and add supported condition keys to restrict it where possible. Do not
broaden the other statements to compensate.

These are permission policies, not role trust policies. Each IAM role also
needs an appropriate trust relationship (for example, Lambda as the trusted
principal for the application runtime role).

## Files
- `policies/developer-policy.json`
- `policies/application-policy.json`
- `policies/operations-policy.json`
- `README.md`
