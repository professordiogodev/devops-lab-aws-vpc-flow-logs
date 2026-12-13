<p align="center"><img src="assets/banner.svg" alt="VPC Flow Logs: The Call That Never Arrives" width="100%"></p>

| | |
|-|-|
| **Time** | 60-75 min |
| **Cost** | a few cents (two small servers for an hour) |
| **You need** | An AWS administrator user, the AWS CLI v2 configured for it, Python 3 and a terminal |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** one server calls another and every call times out, with no error anywhere. You turn on VPC Flow Logs, which record every connection the network allowed or blocked, find the blocked one and fix the rule.

| You start with | You finish with |
|----------------|-----------------|
| a client server whose calls to a service server always fail | flow logs that show the call turning from `REJECT` to `ACCEPT` after your fix, and a clean teardown |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=70347dbb" width="300" alt="A packet travelling between two servers and being rejected"></p>

Two servers in the same subnet. The client calls the service every 15 seconds and every call times out. Both servers are running, and the application logs say nothing useful. In the cloud you cannot watch the network cable, but you can ask AWS to write down every connection it accepted or rejected, and look for the **evidence** there.

> [!IMPORTANT]
> **Your mission**
> - Build the broken scene and confirm the client reports `call=fail`
> - Send the VPC's flow logs to CloudWatch Logs with a role that can do only that
> - Ask Logs Insights which connections were rejected and read the evidence
> - Fix the firewall, and see the same connection turn from `REJECT` to `ACCEPT` in the log
> - Optionally, look at who else knocks on your door
> - Tear everything down and prove it

**Time:** 60-75 min | **Cost:** a few cents (two small servers for an hour) | **You need:** an AWS administrator user, the AWS CLI v2 configured for it, Python 3 and a terminal.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **VPC flow log** | a record, written by the network, of every connection that was accepted or rejected |
| **ACCEPT / REJECT** | the network let the packet through / blocked it |
| **network interface** | the virtual network card of a server. Flow records are written per interface |
| **CloudWatch Logs** | AWS's place to keep logs. A **log group** is a folder of them, with a retention period |
| **Logs Insights** | a small query language to search a log group (`filter`, `stats`, `sort`) |
| **security group** | the firewall of a server. A missing rule means the packet is rejected silently |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

First check your Region: run `aws configure get region`. It should print `us-east-1`; if not, run `aws configure set region us-east-1`. Flow logs, the log group and teardown all work in that one Region.

Fork this repository, clone your fork, and build the network:

```bash
./setup.sh
```

Run it **without** `sudo`.

Everyone on the course shares one AWS account, so every name and tag carries **your handle** (your IAM user name, shortened). Print it once and keep it in `$H`; wherever this page says `<handle>`, use that word. Never touch a resource that carries someone else's:

```bash
H=$(bash .lab/handle.sh); echo $H
```

You get one VPC `10.50.0.0/16` with the **client** (`10.50.1.10`) and the **service** (`10.50.1.20`, listens on port **8080**). The client writes the result of its call on **its own tags**: `call` is `ok` or `fail`, and `call-checked` is the time of the last try. Give it two minutes to install its little script, then watch it:

```bash
aws ec2 describe-instances --filters Name=tag:student,Values=$H Name=tag:Name,Values=flowlab-client Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].Tags[?Key==`call`].Value' --output text
```

> [!NOTE]
> **Think** `fail` tells you that something is wrong. It does not tell you *where*: the service could be down, the route missing, the client unable to resolve a name, or a firewall could be saying no. List two ways to find out without logging in to either server. We will use the one that works on any network.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Turn on the flow log

<p align="center"><img src="assets/gifs/recon.gif?v=bafc09e4" width="640" alt="Terminal recording: the client server reporting call = fail on its own tags, and no VPC flow log existing yet"></p>

A flow log needs three things: **what** to watch (the VPC), **where** to write (a log group) and **who** does the writing (an IAM role the Flow Logs service assumes).

1. Create a CloudWatch **log group** for it, named `/clippy/flowlab-<handle>`, set a **retention** of 7 days on it (logs kept forever are logs paid for forever) and tag it `lab=aws-vpc-flow-logs` and `student=<handle>`. Teardown finds your resources by the name and the tags.
2. Create the IAM **role**, named `clippy-flowlab-<handle>-<something>`. Its trust policy lets `vpc-flow-logs.amazonaws.com` assume it; its permissions allow only the `logs:` actions the service needs (`CreateLogStream`, `PutLogEvents`, `DescribeLogStreams`), **on your log group only**. No wildcards. Tag the role `lab=aws-vpc-flow-logs` and `student=<handle>` too.
3. Create the **flow log** on the VPC. Log **ALL** traffic (not only rejected: you will want the accepted version for comparison), use a **custom format** that includes at least the network interface, the source and destination address, the destination port and the action, and set the **maximum aggregation interval to 60 seconds**.

```bash
aws ec2 create-flow-logs --help | less
```

The default aggregation interval is 10 minutes, which is cheaper and much slower. For finding a fault you want the faster one.

<details>
<summary>Show the two role documents and the flow log command</summary>

Trust policy (who may be the role) and permission policy (what it may do, on your log group only):

```json
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow", "Principal": { "Service": "vpc-flow-logs.amazonaws.com" }, "Action": "sts:AssumeRole" } ] }
```

```json
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow",
                   "Action": ["logs:CreateLogStream", "logs:PutLogEvents", "logs:DescribeLogStreams"],
                   "Resource": "arn:aws:logs:<region>:<account id>:log-group:/clippy/flowlab-<handle>:*" } ] }
```

Create the role with `aws iam create-role --assume-role-policy-document file://trust.json`, attach the permissions with `aws iam put-role-policy`, then:

```bash
aws ec2 create-flow-logs --resource-type VPC --resource-ids <vpc id> --traffic-type ALL \
  --log-destination-type cloud-watch-logs --log-group-name /clippy/flowlab-$H \
  --deliver-logs-permission-arn <the role ARN> --max-aggregation-interval 60 \
  --log-format '${interface-id} ${srcaddr} ${dstaddr} ${dstport} ${action}' \
  --tag-specifications 'ResourceType=vpc-flow-log,Tags=[{Key=lab,Value=aws-vpc-flow-logs},{Key=student,Value=<handle>}]'
```

The `${...}` words are the fields to record; keep the single quotes so the shell does not touch them. (If the role was created seconds ago, wait ten seconds before the last command.)

</details>

> [!NOTE]
> **Predict** The flow log is attached to the VPC, but the records are written per *network interface*. When the client calls the service, how many records do you expect: one per call, one per interface, or something else? Write your guess, then check in Part 2.

Check that it works: `aws ec2 describe-flow-logs` must say `ACTIVE` and `DeliverLogsStatus: SUCCESS`. If the status says failure, read the message: it is almost always the role.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Ask the network what happened

Wait two to three minutes, then open the console: **CloudWatch**, left-hand menu **Logs > Logs Insights**. In the box at the top choose your log group `/clippy/flowlab-<handle>`, make sure the time range (top right) covers the last 30 minutes, paste the query below and press **Run query**:

```text
fields @timestamp, srcaddr, dstaddr, dstport, action
| filter dstport = 8080
| sort @timestamp desc
| limit 20
```

(Custom formats are space-separated, and Logs Insights discovers the field names automatically for the standard names.) The same from the CLI, if you prefer:

```bash
aws logs start-query --log-group-name <your group> --start-time $(( $(date +%s) - 900 )) --end-time $(date +%s) \
  --query-string 'fields @timestamp, srcaddr, dstaddr, dstport, action | filter dstport = 8080 | limit 20'
aws logs get-query-results --query-id <the id it printed>
```

Find the client's calls (add `interfaceId` to the fields: the same call appears on the *client's* network interface as `ACCEPT`, its packet left, and on the *service's* as `REJECT`, the packet was not let in. Which side is the evidence of the fault?). What does the `action` column say? Which destination port are they going to? Now compare it with what the **service's security group** allows:

```bash
aws ec2 describe-security-groups --filters Name=tag:student,Values=$H Name=tag:Name,Values=flowlab-service \
  --query 'SecurityGroups[].IpPermissions'
```

> [!NOTE]
> **Think** The flow log said `REJECT`. It did not say *why*. A security group and a network ACL can both reject. How would you tell which one did it here? (Hint: what does a VPC's default network ACL do, and did anybody change it?)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Fix it and watch the log change

Change the service's firewall: the client's security group may reach **port 8080**. Not the whole world, not a CIDR you typed by hand: the **client's security group**. Remove the rule that opens the wrong port.

Watch the client's `call` tag turn `ok` (within 15 seconds), then ask Logs Insights again for the last five minutes, grouped by action:

```text
filter dstport = 8080 and srcaddr = "10.50.1.10"
| stats count(*) by action
```

You should now see both: older `REJECT` records and new `ACCEPT` records for the *same* connection. Look at the time between your fix and the first `ACCEPT` in the log.

> [!NOTE]
> **Think** The fix took effect in seconds; the log needed minutes to show it. Is a flow log a tool for monitoring a live system or for investigating after the fact?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 (optional) - Who else is knocking?

> [!TIP]
> This part is optional: `verify.sh` does not check it. If your time is short, skip to Part 5.

The servers have public IP addresses. Ask the log for the busiest **rejected** sources over the last hour, excluding the lab's own addresses:

```text
filter action = "REJECT" and srcaddr not like /^10\.50\./
| stats count(*) as attempts by srcaddr, dstport
| sort attempts desc
| limit 10
```

The line `srcaddr not like /^10\.50\./` leaves out the lab's own addresses (they all start with `10.50.`). The results depend on the minute you run it; on a fresh public address, scanners often find it within the hour. Which ports do they try? (SSH is 22.) Your servers had no rule for those ports, so the network rejected the lot for you.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=12e8a0d3" width="640" alt="Terminal recording: verify.sh finding the REJECT in the flow log, the firewall fixed, and ending with ALL CHECKS PASSED 19 of 19"></p>

```bash
./verify.sh
```

It reads the flow log, the role and its policy, the log group, the **records AWS wrote** (the REJECTs you hunted and the ACCEPTs after your fix), the service's firewall and the client's tag. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** `DeliverLogsStatus: FAILED`: the role's trust policy names the wrong service, or the policy's resource does not match the log group ARN (it must end in `:*` for the streams). No records after five minutes: the aggregation interval is still 10 minutes, or the client has not started (check the tag `call-checked`). Logs Insights shows nothing: widen the time range at the top right.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=0186c053" width="640" alt="Terminal recording: teardown.sh deleting the roles and VPC, then verify-teardown.sh ending with TEARDOWN VERIFIED 5 of 5"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It removes the servers, the network, your flow log, the log group and the role that delivers the logs (all tagged `lab=aws-vpc-flow-logs`).

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `notes.md` with your commands and what you saw (optional)

**Questions to answer**

1. Paste your Logs Insights query and the rows it returned for the rejected calls from the client to the service. Which destination port was rejected, and which port does the security group open instead?
2. Paste the same query after your fix: the call is now ACCEPT. How long after the fix did the accepts appear in the log, and why is that delay the reason flow logs are not a live monitoring tool?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
