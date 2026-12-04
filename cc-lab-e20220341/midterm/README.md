# Midterm Practical Exam — Variant 8 (One Load Balancer, Two Services: Path-Based Routing)

- **Student name:** Sek Thorn
- **Student ID:** e20220341
- **Learner Lab user name:** `voclabs/user5623385=SEK_THORN` (Account ID: `8882-1119-3674`)
- **Date completed:** 2026-12-04

## 1. Custom VPC & Routing
- VPC: `route-vpc` (`vpc-0c63e5e3420c1428d`, `10.82.0.0/16`, `us-east-1`)
- Subnets: `route-pub-a` (`subnet-025f756b0ec7bf9e6`, `10.82.1.0/24`, `us-east-1a`, auto-assign public IPv4 enabled) and `route-pub-b` (`subnet-0eef5c7a95318a10e`, `10.82.2.0/24`, `us-east-1b`, auto-assign public IPv4 enabled)
- Internet Gateway: `route-igw` (`igw-06c5406040f9e541f`), attached to `route-vpc`
- Route Table: `route-pub-rt` (`rtb-09a023dce902c6258`), associated with both subnets, routing `10.82.0.0/16 -> local` and `0.0.0.0/0 -> route-igw`

![route-vpc subnets and public route table](images/01-route-vpc-subnets.png)

## 2. Security Group Chaining
- `edge-sg` (`sg-0b3723c30c6b0ced6`): inbound HTTP (TCP 80) from `0.0.0.0/0`
- `svc-sg` (`sg-05e3738ba0bc7ceea`): inbound HTTP (TCP 80) only from `edge-sg` (`sg-0b3723c30c6b0ced6`)

![svc-sg allows HTTP from edge-sg only](images/02-svc-sg-inbound.png)

## 3. Target Groups & Health Checks
- `site-tg`: HTTP:80, health check path `/`, targets `site-a` (`i-0572445c82eb2e985`, `us-east-1a`) and `site-b` (`i-02adc5a0e4909bcf1`, `us-east-1b`) — both `Healthy`
- `api-tg`: HTTP:80, health check path `/api/health`, target `api-1` (`i-00a51c712d3f61635`, `us-east-1b`) — `Healthy`

![site-tg targets and api-tg health check](images/03-site-api-targets.png)

## 4. Listener Rules
- `route-alb` DNS: `route-alb-1403081069.us-east-1.elb.amazonaws.com`
- Listener `HTTP:80`: Priority `10` (`/api/* -> api-tg`), Priority `20` (`/admin` or `/admin/* -> fixed 403: Blocked at the load balancer - e20220341`), `Default -> site-tg`

![route-alb listener rules](images/04-listener-rules.png)

## 5. Routing Tests
- `http://route-alb-1403081069.us-east-1.elb.amazonaws.com/`
![Site page through the ALB](images/05-browser-site-root.png)

- `http://route-alb-1403081069.us-east-1.elb.amazonaws.com/api/status.json`
![API JSON through the ALB](images/06-browser-api-json.png)

- `http://route-alb-1403081069.us-east-1.elb.amazonaws.com/admin` (HTTP `403` fixed response)
![Fixed 403 response for /admin](images/07-browser-admin-403.png)

## 6. No Direct Access
- `http://18.207.196.21/` (`site-a` public IPv4) times out (`ERR_CONNECTION_TIMED_OUT`) because `svc-sg` only allows HTTP from `edge-sg`
![Direct public IP times out](images/08-direct-ip-blocked.png)

## 7. README Question
**Why `/api/health` and not `/` for api-tg (1–3 sentences):**
The `api-1` server has no `index.html` at `/`, so requesting `/` returns an HTTP `403 Forbidden` (non-`200`) error from Apache and causes `api-tg` to mark `api-1` unhealthy and stop forwarding `/api/*` traffic. Using `/api/health` targets the dedicated health endpoint under `/var/www/html/api/health`, which responds with `OK` and HTTP `200`, keeping `api-1` healthy and verifying that Apache serves the `/api/` path properly.

## Clean-Up Confirmation
- [ ] `route-alb`, `site-tg`, `api-tg`, `site-a`, `site-b`, `api-1`, `svc-sg`, `edge-sg`, `route-igw`, and `route-vpc` deleted (clean-up happens after the bell).
