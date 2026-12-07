# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Sek Thorn
- **Student ID:** e20220341
- **Learner Lab user name:** `voclabs/user5623385=SEK_THORN` (Account ID: `8882-1119-3674`)
- **Bucket name:** `my-bucket-888211193674`
- **Date completed:** 2026-12-07

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Three files were uploaded sequentially to the root of `my-bucket-888211193674` in `us-east-1`:

1. `diagram-e20220341.png`
2. `notes-e20220341.txt`
3. `photo-e20220341.png`

The `educative-lambda-function` automatically created the `png/` and `txt/` folders (key prefixes) and moved each uploaded file into its matching folder:

- `png/diagram-e20220341.png`
- `png/photo-e20220341.png`
- `txt/notes-e20220341.txt`

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. **Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.**
   1. **Amazon S3:** Stores the newly uploaded object (`PUT` / `s3:ObjectCreated:Put`) in `my-bucket-888211193674` and emits an S3 event notification matching the bucket's trigger configuration.
   2. **AWS IAM:** **Amazon S3** uses the Lambda function's resource-based policy permission to invoke `educative-lambda-function`, while **AWS Lambda** assumes the `LabRole` execution role to obtain temporary credentials.
   3. **AWS Lambda:** Spins up (or reuses) a Python 3.12 execution environment, passes the S3 bucket name and object key inside `event['Records'][0]['s3']`, copies the object to `<ext>/<filename>` via `s3.copy_object`, deletes the root object via `s3.delete_object`, lists all folders via `s3.list_objects_v2`, and writes `We have <n> <ext> file(s).` to standard output.
   4. **Amazon CloudWatch (CloudWatch Logs):** Using the logging permissions attached to `LabRole`, **AWS Lambda** sends the `INIT_START`, `START`, printed `We have ... file(s).` lines, `END`, and `REPORT` events to the `/aws/lambda/educative-lambda-function` log group.

2. **Why was the trigger limited to PUT events? What would happen with All object create events?**
   The Lambda handler moves each file by calling `s3.copy_object(...)` inside the **same** bucket (`my-bucket-888211193674`). S3 classifies a copy operation as an `s3:ObjectCreated:Copy` event rather than a `PUT` event. Limiting the trigger to **PUT** (`s3:ObjectCreated:Put`) ensures only genuine new uploads invoke the function. If **All object create events** (`s3:ObjectCreated:*`) were selected instead, every `copy_object` call made by Lambda would fire another S3 trigger notification, creating an infinite recursive loop of Lambda invocations.

3. **The function uses `LabRole`. Which two permissions does this role need for the function to work?**
   - **Amazon S3 permissions** (such as `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, and `s3:ListBucket` on the bucket/objects) so Lambda can read/copy uploaded objects into `<ext>/`, delete the original root objects, and list bucket contents to count files per folder.
   - **Amazon CloudWatch Logs permissions** (`logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents`) so Lambda can create log streams under `/aws/lambda/educative-lambda-function` and emit runtime and `print()` logs.

4. **You never started or stopped a server in this lab. Who runs your code, and what do you pay for?**
   **AWS (AWS Lambda)** manages, provisions, patches, and scales the underlying compute servers/containers automatically whenever an event arrives. Because Lambda is serverless, you pay only for the **number of invocations (requests)** and the **execution duration** (billed per millisecond according to configured memory, such as 128 MB) while code is actively running — zero charge when idle.

---

## Clean up

- [x] Lambda function deleted (`educative-lambda-function` and `/aws/lambda/educative-lambda-function` log group deleted).
- [x] S3 bucket emptied and deleted (`my-bucket-888211193674` emptied and deleted).
