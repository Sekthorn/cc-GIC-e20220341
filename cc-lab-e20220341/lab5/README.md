# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** Sek Thorn
- **Student ID:** e20220341
- **Learner Lab user name:** `voclabs/user5623385=SEK_THORN` (Account ID: `8882-1119-3674`)
- **Date completed:** 2026-12-07

---

## 1. Security Group Rules

`aws-database-options-security-group` (`sg-014459b5fdcc71e1f`) in default VPC `vpc-07b5185bcca7e97af` with inbound rules for SSH (`22`), Custom TCP (`8000`), and Custom TCP (`5173`) from `0.0.0.0/0`, and the default outbound rule (`1 Permission entry`).

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` (`i-0ca8cb0ac665bfde3`, Ubuntu 24.04 LTS `t2.micro`, 8 GiB `gp3`, public IP `100.27.218.84`) in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

Bucket `clab-imagestore-e20220341-2026` **Permissions** tab showing **Block all public access: Off** and the `s3:GetObject` bucket policy for `arn:aws:s3:::clab-imagestore-e20220341-2026/*`.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` (`db.t4g.small`, MySQL 8.4.11, 20 GiB `gp2`, database `educative_db`, security group `DatabaseSG` / `sg-0cbea2b08665adec7`) with status **Available** and endpoint `aws-dbo-sql.cviweqysiodn.us-east-1.rds.amazonaws.com` (port `3306`).

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

Aurora MySQL cluster `aws-dbo-aurora` (writer instance `aws-dbo-aurora-instance-1`, `db.t4g.medium`, database `educative_db`) with status **Available** and both endpoints visible:
- Writer: `aws-dbo-aurora.cluster-cviweqysiodn.us-east-1.rds.amazonaws.com`
- Reader: `aws-dbo-aurora.cluster-ro-cviweqysiodn.us-east-1.rds.amazonaws.com`

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

DynamoDB table `posts` with status **Active** and partition key `post_id (String)`.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

After creating `user_post` in RDS (`aws-dbo-sql`) and `users` in Aurora (`aws-dbo-aurora`), configuring `axiosConfig.js` and `backend.py`, and starting the app (`npm start` with `venv` active), both Vite (`:5173`) and FastAPI/Uvicorn (`0.0.0.0:8000`) started cleanly.

![Application started in the terminal](images/07-app-start.png)

The React social media application running in the browser at `http://100.27.218.84:5173`.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

Collage of the six provisioned AWS resources (Security Group, EC2 instance, S3 bucket, RDS MySQL instance, Aurora MySQL cluster, and DynamoDB table).

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

Side-by-side capture of the **Create an account** (`/signup`) page (`SekThorn_e20220341`, `e20220341@itc.edu.kh`) and the authenticated feed (`/home`) showing the sample post (`Cloud Lab 5 - e20220341` by `SekThorn_e20220341`).

![Signup and sample post](images/10-signup-post.png)

---

## Questions

1. **Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?**

   When an Aurora cluster has no Aurora Replicas, Aurora automatically directs the cluster **reader endpoint** to the **primary (writer) instance** (`aws-dbo-aurora-instance-1`). Because that single instance serves both writes from `/signup` and reads from `/login` against the same cluster storage, login works normally without a separate replica.

2. **A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?**

   RDS (`user_post`) stores the relational mapping (`id`, `username`), while DynamoDB (`posts`) stores the post attributes keyed by `post_id` (`title`, `content`, and optional `media` S3 URL). In `/get_posts`, the backend queries `SELECT id, username FROM user_post` from RDS, then looks up each `id` in DynamoDB (`table.get_item(Key={'post_id': post_id})`) and merges `username` into each returned post dictionary.

3. **The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?**

   Because `%H:%M:%S` has 1-second precision and omits the date, both scenarios produce a duplicate `id` (`username + HH:MM:SS`). Since `id` is the `PRIMARY KEY` of `user_post`, MySQL rejects the second `INSERT` with a duplicate-key error and `/create_post` returns HTTP `500` (`"Error creating Post"`).

4. **Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?**

   Post fields can vary from post to post—for example, some posts attach a `media` URL while others do not. DynamoDB's schemaless NoSQL model handles optional and varying attributes naturally without altering a fixed SQL table schema or storing null columns.

5. **The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.**

   Storing plaintext passwords in `users` exposes every user's actual password if the database, backups, or query logs are ever compromised (allowing credential theft and reuse). Allowing public `s3:GetObject` access (`Principal: "*"`) lets anyone on the internet who discovers or guesses an object URL download uploaded user media without authentication.

## Clean up

- [ ] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [ ] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [ ] S3 bucket emptied and deleted.
- [ ] DynamoDB table `posts` deleted.
