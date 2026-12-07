# Notes

### 1. Check the Handle
``` bash
H=$(bash .lab/handle.sh); echo $H 
```
vignesh

### 2. Find AMI id
```bash
aws ssm get-parameter --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id --query Parameter.Value --output text
```
ami-0f3cf53976cd62294

### 3. Target Group Activity
```bash
TG=$(aws elbv2 describe-target-groups --names clippy-web-vignesh --query 'TargetGroups[0].TargetGroupArn' --output text)

aws elbv2 describe-target-health --target-group-arn $TG --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]' --output text

DNS=$(aws elbv2 describe-load-balancers --names clippy-alb-vignesh --query 'LoadBalancers[0].DNSName' --output text)

for i in 1 2 3 4 5 6; do curl -s http://$DNS/healthz; echo; done
```
{"status":"ok","version":"i-0e99339e57c4f2b9b","uptime_seconds":954.33}
{"status":"ok","version":"i-0fcee342c8a5d2e5f","uptime_seconds":222.76}
{"status":"ok","version":"i-0fcee342c8a5d2e5f","uptime_seconds":223.0}
{"status":"ok","version":"i-0e99339e57c4f2b9b","uptime_seconds":955.23}
{"status":"ok","version":"i-0e99339e57c4f2b9b","uptime_seconds":955.48}
{"status":"ok","version":"i-0fcee342c8a5d2e5f","uptime_seconds":223.76}

### 4. Kill One instance
```bash
aws ec2 terminate-instances --instance-ids i-0fcee342c8a5d2e5f
```
Note: We can get the Instance ID easily from the console

### 5. Check the activity again
```bash
aws autoscaling describe-scaling-activities --auto-scaling-group-name clippy-web-$H --max-items 5 --query 'Activities[].[Description,Cause]' --output text
```
Launching a new EC2 instance: i-0fcee342c8a5d2e5f       At 2026-12-07T17:11:45Z an instance was launched in response to an unhealthy instance needing to be replaced.
Terminating EC2 instance: i-07f8dbcd051fc541b - Waiting For ELB Connection Draining.    At 2026-12-07T17:11:45Z an instance was taken out of service in response to an EC2 health check indicating it has been terminated or stopped.
Launching a new EC2 instance: i-07f8dbcd051fc541b       At 2026-12-07T16:59:33Z a user request created an AutoScalingGroup changing the desired capacity from 0 to 2.  At 2026-12-07T16:59:34Z an instance was started in response to a difference between desired and actual capacity, increasing the capacity from 0 to 2.
Launching a new EC2 instance: i-0e99339e57c4f2b9b       At 2026-12-07T16:59:33Z a user request created an AutoScalingGroup changing the desired capacity from 0 to 2.  At 2026-12-07T16:59:34Z an instance was started in response to a difference between desired and actual capacity, increasing the capacity from 0 to 2.

