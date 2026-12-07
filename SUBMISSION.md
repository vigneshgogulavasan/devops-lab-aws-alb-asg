# Submission

Fork URL: 

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Terminate one server on purpose and paste the Auto Scaling activity history and a loop of `curl` against the load balancer during the replacement. Did any request fail? What decides how many?

**Your answer:**

Auto-Scaling Activity
Launching a new EC2 instance: i-0fcee342c8a5d2e5f       At 2026-12-07T17:11:45Z an instance was launched in response to an unhealthy instance needing to be replaced.
Terminating EC2 instance: i-07f8dbcd051fc541b - Waiting For ELB Connection Draining.    At 2026-12-07T17:11:45Z an instance was taken out of service in response to an EC2 health check indicating it has been terminated or stopped.
Launching a new EC2 instance: i-07f8dbcd051fc541b       At 2026-12-07T16:59:33Z a user request created an AutoScalingGroup changing the desired capacity from 0 to 2.  At 2026-12-07T16:59:34Z an instance was started in response to a difference between desired and actual capacity, increasing the capacity from 0 to 2.
Launching a new EC2 instance: i-0e99339e57c4f2b9b       At 2026-12-07T16:59:33Z a user request created an AutoScalingGroup changing the desired capacity from 0 to 2.  At 2026-12-07T16:59:34Z an instance was started in response to a difference between desired and actual capacity, increasing the capacity from 0 to 2.

CURL Loop:
200 200 200 200 200 18:17:51
200 200 200 200 200 18:17:54
200 200 200 200 200 18:17:56
200 200 200 200 200 18:17:58
200 200 200 200 200 18:18:01
200 200 200 200 200 18:18:03
200 200 200 200 200 18:18:05
200 200 200 200 200 18:18:07
200 200 200 502 200 18:18:10
502 200 502 200 200 18:18:12
502 200 502 200 502 18:18:14
200 502 200 200 000 18:18:19
000 200 000 200 200 18:18:27
000 200 200 200 200 18:18:32
200 200 200 200 200 18:18:34
200 200 200 200 200 18:18:37
200 200 200 200 200 18:18:39
200 200 200 200 200 18:18:41

Yes, several requests failed (502 or 000) immediately after termination. The exact number of failed requests is determined by the ALB Target Group's health check settings (interval × unhealthy threshold), the incoming request rate (5 requests/second), and the total number of healthy instances sharing the traffic.

### Q2. Show the security groups: why does the instance group allow port 80 from the load balancer's group and not from the world?

**Your answer:**

To enforce the principle of least privilege and prevent users from bypassing the Application Load Balancer to access the EC2 instances directly. Routing all traffic exclusively through the load balancer ensures security controls are applied, distributes traffic evenly across healthy instances, and accommodates the load balancer's dynamically changing IP addresses.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

Your handle: vignesh (the checks look only at ...-vignesh)
PASS  no AWS keys in the repository
== The load balancer ==
PASS  an Application Load Balancer named clippy-alb-<handle> exists, internet-facing and active
PASS  it spans at least 2 availability zones
PASS  target group clippy-web-<handle>: HTTP port 80, health check on /healthz
PASS  health check is fast: interval 30s or less, unhealthy threshold 3 or less
PASS  a listener on port 80 forwards to the target group
== The Auto Scaling group ==
PASS  an Auto Scaling group clippy-web-<handle> exists
PASS  minimum 2, maximum 4 (and desired between them)
PASS  health check type is ELB (a server that fails /healthz is replaced, not just one that is powered off)
PASS  it is attached to the target group
PASS  its servers are spread over at least 2 availability zones
PASS  a target tracking policy on average CPU (target between 30 and 70)
PASS  servers are tagged lab=aws-alb-asg and student=<handle>, and require IMDSv2
== The security groups ==
PASS  the load balancer accepts port 80 from anywhere and nothing else
PASS  the servers accept port 80 ONLY from the load balancer's security group (not from the internet, not by CIDR)
== Use it ==
PASS  at least 2 targets are healthy
PASS  20 requests to the load balancer all answer 200
PASS  the answers come from at least 2 different servers (the version field shows the instance id)
PASS  the activity history shows a server terminated and a replacement launched (you killed one on purpose)

ALL CHECKS PASSED (19/19)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218, region us-east-1, handle vignesh
PASS  no Auto Scaling group clippy-web-vignesh
PASS  no load balancer clippy-alb-vignesh (it bills every hour)
PASS  no target group clippy-web-vignesh
PASS  no launch template clippy-web-vignesh
PASS  no running server tagged lab=aws-alb-asg for you
PASS  no security groups clippy-alb-vignesh or clippy-web-vignesh

TEARDOWN VERIFIED (6/6) in account 686699774218
