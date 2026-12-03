# Break it yourself: troubleshooting notes

Break one thing at a time. Record the original configuration before you change anything, and put everything back afterwards.

## Fault 1: database security group

- **Original configuration:** db-sg had one inbound rule: MySQL/Aurora, TCP 3306, source = the app-sg security group (not a CIDR range).
- **What I changed:** I deleted that inbound 3306 rule from db-sg and saved, leaving db-sg with no inbound rules.
- **Symptom (what I saw, and where):** The notes page showed the "database could not be used" error and returned HTTP 503. /health showed "database: error" with an OperationalError.
- **Possible causes I considered:** security group rule missing or wrong source; wrong port; wrong DB_HOST (endpoint) in notes.env; RDS instance stopped; wrong credentials; route table problem.
- **How I verified the actual cause:** The failure was a connection timeout, not an authentication error, so the packets were being dropped, not rejected. The RDS instance was Available, DB_HOST in notes.env was correct, and the credentials had not changed. I opened db-sg inbound rules and found the 3306 rule from app-sg was missing.
- **Fix:** I added the rule back: MySQL/Aurora, TCP 3306, source app-sg. I then reloaded the page and /health returned "database: ok", and an upload and list worked again.
- **What I learned:** A timeout means something is silently dropping traffic (security group, route or NACL), while "connection refused" would mean the host answered and nothing was listening. A security group that references another security group is better than an IP range because it follows the app server wherever it runs.

## Fault 2: S3 permission

- **Original configuration:** The inline policy notes-s3-access on notes-ec2-role allowed s3:PutObject and s3:GetObject on arn:aws:s3:::campus-notes-kidustessema-cats/notes/*, and s3:ListBucket on arn:aws:s3:::campus-notes-kidustessema-cats.
- **What I changed:** I removed s3:GetObject from the policy and saved it. PutObject was left in place.
- **Symptom (what I saw, and where):** Uploading a PDF still worked, but downloading it failed with a "Storage unavailable" error page (HTTP 502). The application log showed an AccessDenied error on S3 GetObject.
- **Possible causes I considered:** the role's policy is missing the action; the ARN or prefix in the policy is wrong; wrong bucket name in notes.env; bucket policy denying access; the role not attached to the instance; the object key is missing.
- **How I verified the actual cause:** The log named the GetObject operation, so the problem was permissions, not the network. The role was attached to the instance and the bucket name was correct. I read the policy and found the s3:GetObject action was missing, while PutObject was still there (which is why uploads worked). This failure does not appear in CloudTrail Event History, because object reads are data events and Event History shows management events only. Only the application log showed it.
- **Fix:** I added s3:GetObject back for arn:aws:s3:::campus-notes-kidustessema-cats/notes/*. A few seconds later the download worked again.
- **What I learned:** Access Denied means checking the role, the action and the ARN. It does not mean the bucket is wrongly public or private. Put and Get are separate actions, so one can work while the other fails. The app uses the role's temporary credentials, so no keys were involved.

## Fault 3: route

- **Original configuration:** public-rt had two routes: 10.15.0.0/16 -> local, and 0.0.0.0/0 -> the Internet Gateway (notes-igw). It was explicitly associated with the public subnet.
- **What I changed:** I deleted the 0.0.0.0/0 -> Internet Gateway route from public-rt and saved.
- **Symptom (what I saw, and where):** The website timed out in the browser, and the Session Manager terminal was just blinking and could not connect.
- **Possible causes I considered:** the route to the Internet Gateway is missing; the Internet Gateway is detached; the subnet is associated with the wrong route table; app-sg does not allow my IP on port 80; the instance has no public IP; nginx or the app is stopped.
- **How I verified the actual cause:** A timeout points to the network path, not to a stopped service (which would be "connection refused" or a 502). The instance was running with a public IP, and app-sg still allowed port 80 from my IP. The Internet Gateway was attached to notes-vpc. In public-rt, the 0.0.0.0/0 route was missing, and the public subnet was still associated with public-rt.
- **Fix:** I added the route back: destination 0.0.0.0/0, target notes-igw. After a few minutes the site loaded again and Session Manager reconnected.
- **What I learned:** The 0.0.0.0/0 route to the Internet Gateway is what makes a subnet public. Without it, the instance cannot be reached from the internet, and it cannot reach the Systems Manager service either, so Session Manager fails too. A missing route and a blocked security group look the same from outside (a timeout), so I check both.

## Optional extra faults

_Wrong database password, stopped service, nginx body limit._
