# EXPERIMENT 5: Auditing Cloud Activity Using AWS CloudTrail

## Objective

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## Requirements

- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

---

## PART A — ACCESS AWS CLOUDTRAIL

### Step 1: Login to AWS

1. Open the [AWS Management Console](https://console.aws.amazon.com/).
2. Sign in using your AWS account.
3. In the AWS search bar, type **CloudTrail**.
4. Select **AWS CloudTrail**.

**Screenshot 1: AWS CloudTrail Dashboard**

<!-- Add Screenshot 1 here -->
<img width="1911" height="1028" alt="Screenshot 2026-12-08 051718" src="https://github.com/user-attachments/assets/fd7b367a-070d-40ec-96e6-e668f82ace9f" />



### Step 2: Open Event History

1. In the CloudTrail navigation menu, select **Event history**.
2. CloudTrail displays recent AWS activity.
3. Review the available events.

The Event History page may display the following information:

- Event Time
- Username
- Event Name
- Event Source
- Resource Type
- Resource Name

**Screenshot 2: CloudTrail Event History**

<!-- Add Screenshot 2 here -->

<img width="1917" height="1027" alt="Screenshot 2026-12-08 051735" src="https://github.com/user-attachments/assets/bca85013-5755-4bbd-90ad-e40ce20b3823" />


---

## PART B — ANALYZE A CLOUDTRAIL EVENT

### Step 3: Select an Event

1. From the Event History list, select an S3-related event.
2. Click the event to open its details.
3. Examine the event information and event record (JSON).
4. For this experiment, a `CreateBucket` event can be used.

### Step 4: Analyze the CreateBucket Event

The `CreateBucket` event indicates that an Amazon S3 bucket creation operation occurred.

**Observation Table 1: CreateBucket Event**

| Parameter | Observation |
|---|---|
| Event Time | October 31, 2026, 10:19:31 (UTC+05:30)|
| User Name | root|
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region |ap-south-1 |
| Read-only |false |
| Error Code | - |
| Activity | S3 bucket creation |

### Meaning of Important Fields

| Field | Meaning |
|---|---|
| Event Time | Time at which the activity occurred |
| User Name | User or identity associated with the activity |
| Event Name | AWS operation that was performed |
| Event Source | AWS service that generated the event |
| AWS Region | Region where the activity occurred |
| Read-only | Indicates whether the event was only a read operation or involved a change |
| Error Code | Indicates whether an error occurred |

**Screenshot 3: CreateBucket Event Details**

<!-- Add Screenshot 3 here -->

<img width="1917" height="1028" alt="Screenshot 2026-12-08 051939" src="https://github.com/user-attachments/assets/841b751d-ec48-4e5c-b1c2-10f52af0c226" />


---

## PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT

### Step 5: Select Another Event

1. Return to **CloudTrail → Event history**.
2. Select another event.
3. Open its details.
4. Record the important fields.

For example, an event such as `AuthorizeSecurityGroupIngress` may be present.

This event is associated with Amazon EC2.

### Step 6: Analyze the Second Event

**Observation Table 2: AuthorizeSecurityGroupIngress Event**

| Parameter | Observation |
|---|---|
| Event Time | October 31, 2026, 10:36:04 (UTC+05:30)|
| User Name | root|
| Event Name | AuthorizeSecurityGroupIngress  |
| Event Source | ec2.amazonaws.com |
| AWS Region |ap-south-1 |
| Read-only | false|
| Error Code | -|
| Activity | Security Group Ingress Authorization |


**Screenshot 4: Second CloudTrail Event Details**

<!-- Add Screenshot 4 here -->

<img width="1911" height="1032" alt="Screenshot 2026-12-08 052148" src="https://github.com/user-attachments/assets/d20c9949-3f00-430b-94e6-43169a49e97a" />

---

## PART D — COMPARE THE EVENTS

### Step 7: Prepare the Audit Comparison

Compare the two CloudTrail events based on their audit information.

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | October 31, 2026, 10:19:31 (UTC+05:30) | October 31, 2026, 10:36:04 (UTC+05:30) |
| User Name | root | root |
| Event Name | CreateBucket | AuthorizeSecurityGroupIngress |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | ap-south-1 | ap-south-1 |
| Read-only | false | false |
| Error Code | - | - |
| Activity | S3 bucket creation attempt | Security Group Ingress Authorization |

---

## PART E — SECURITY AUDIT ANALYSIS

### Step 8: Identify Who, What, When and Where

For each event, identify the following:

**WHO?**

Who or which identity performed or generated the activity?

**WHAT?**

What AWS operation was performed?

**WHEN?**

At what date and time did the activity occur?

**WHERE?**

In which AWS Region did the activity occur?

**RESULT?**

Was the operation successful or did it generate an error?

### Step 9: Prepare the Final Audit Table

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| October 31, 2026, 10:19:31 (UTC+05:30) | root | CreateBucket | Amazon S3 | ap-south-1 | false | Success (no error code recorded) | S3 bucket creation attempt |
| October 31, 2026, 10:36:04 (UTC+05:30) | root | AuthorizeSecurityGroupIngress | Amazon EC2 | ap-south-1 | false | Success (no error code recorded) | Security Group Ingress Authorization |


---

## PART F — SCREENSHOTS TO SUBMIT

Students should capture and submit the following screenshots:

- [ ] AWS CloudTrail Dashboard
- [ ] CloudTrail Event History
- [ ] CreateBucket Event Details
- [ ] Second CloudTrail Event Details
- [ ] Final Audit/Observation Table

---





## RESULT

The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status.

The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.

---

