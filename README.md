# EXPERIMENT 5: AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL
# DEVELOPED BY: MAHALAKSHMI J
# REGISTER NUMBER: 212225230162
## 1. Objective
To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## 2. Requirements
AWS Account
Web Browser
Internet Connection
Amazon S3 Access
AWS CloudTrail
## 3. Introduction
AWS CloudTrail is a monitoring and auditing service that records activities performed in an AWS account.

It helps identify:

  Who performed an activity.
  What operation was performed.
  When the activity occurred.
  Which AWS service was involved.
  The AWS Region where the activity occurred.
  Whether the operation generated an error.
CloudTrail Event History provides a view of recent management events for auditing and monitoring purposes.

## 4. Implementation Procedure
## PART A – ACCESS AWS CLOUDTRAIL
### Step 1: Login to AWS

1.Open the AWS Management Console.

2.Sign in using your AWS account.

3.Search for CloudTrail in the AWS search bar.

4.Select AWS CloudTrail.

5.Open the CloudTrail Dashboard.
### AWS CloudTrail Dashboard
<img width="951" height="485" alt="image" src="https://github.com/user-attachments/assets/4ab3cabb-8238-40c2-8734-22d62b04f606" />


## Step 2: Open Event History
1.In the CloudTrail navigation menu, select Event history.

2.View the recent AWS management events.

3.Examine the available event details.

4.Filter the events using the event name CreateBucket.

The Event History page displays:

1.Event Name
2.Event Time
3.User Name
4.Event Source
5.Resource Type
6.Resource Name
### CloudTrail Event History
<img width="816" height="426" alt="image" src="https://github.com/user-attachments/assets/fce76715-44e1-4428-a0f5-43eaabcc7ecf" />

## PART B – ANALYZE A CLOUDTRAIL EVENT
## Step 3: Select CreateBucket Event
1.From Event History, select the CreateBucket event.

2.Open the event details.

3.Examine the event information.

4.Identify the user, event source, AWS Region, and operation status.
## Step 4: Analyze the CreateBucket Event
The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.

### Observation Table 1: CreateBucket Event
<img width="1268" height="1241" alt="image" src="https://github.com/user-attachments/assets/722af6d0-277b-4287-9cee-5511fc101743" />


### CreateBucket Event Details
<img width="827" height="412" alt="image" src="https://github.com/user-attachments/assets/fa8c8226-4fc7-4bb9-ab73-14fa95c804d4" />


## PART C – IDENTIFY ANOTHER CLOUDTRAIL EVENT
## Step 5: Select Another Event
1.Return to CloudTrail → Event History.

2.Select another available event.

3.Open its details.

4.Examine the event information.

The event selected for this experiment is AutomatedDefaultVpcCreation.

This event is associated with Amazon EC2.

## Step 6: Analyze the Second Event
### Observation Table 2: AutomatedDefaultVpcCreation Event

<img width="567" height="505" alt="image" src="https://github.com/user-attachments/assets/bf95bd22-44b7-4b03-82db-77775454ee05" />

### AutomatedDefaultVpcCreation Event Details

<img width="807" height="422" alt="image" src="https://github.com/user-attachments/assets/ddc9c9c1-459a-481e-b288-45b4b588008d" />

## PART D – COMPARE THE EVENTS
## Step 7: Prepare the Audit Comparison
The two CloudTrail events are compared based on their event time, user identity, event name, event source, AWS Region, read-only status, and result.

### Observation Table 3: Event Comparison

<img width="717" height="465" alt="image" src="https://github.com/user-attachments/assets/01ce9440-9b94-43eb-905e-c04d735867eb" />

# 5. SECURITY AUDIT ANALYSIS
## Step 8: Identify Who, What, When and Where
### Event 1 – CreateBucket

### 1.WHO: root
### 2.WHAT: Created an Amazon S3 bucket.
### 3.WHEN: October 31, 2026, 10:14:43 (UTC+05:30).
### 4.WHERE: ap-south-1 (Mumbai).
### RESULT: No error code was reported.
### Event 2 – AutomatedDefaultVpcCreation

### 1.WHO: User name was not displayed in the event details.
### 2.WHAT: Automated default VPC creation.
### 3.WHEN: November 04, 2026, 09:15:39.
### 4.WHERE: ap-south-1 (Mumbai).
### RESULT: No error code was reported.
## Step 9: Final Audit Table
<img width="1047" height="292" alt="image" src="https://github.com/user-attachments/assets/c564d371-a817-4560-9a9c-268edcb18652" />
### 6. Meaning of Important CloudTrail Fields
<img width="821" height="435" alt="image" src="https://github.com/user-attachments/assets/1fb87586-b8ec-48ae-988f-1605456fd8f6" />

### 7. Results and Observations
1.AWS CloudTrail was accessed successfully through the AWS Management Console.

2.Event History was used to view recorded AWS management events.

3.The CreateBucket event was analyzed to identify an Amazon S3 bucket creation operation.

4.The AutomatedDefaultVpcCreation event was analyzed to identify an Amazon EC2-related activity.

5.Both events were recorded in the ap-south-1 (Mumbai) Region.

6.Both events displayed read-only as false.

7.No error code was reported for either event.

8.The two events were compared using their audit information.
