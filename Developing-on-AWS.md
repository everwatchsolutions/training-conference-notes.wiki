3 Day Course 

Day 1: Foundations of AWS
Foundations
Choosing your data store
S3
Dynamo DB
Day 2: Event-driven development
Kinesis streams
SWF/Step functions
SQS & SNS
Lambda
Day 3: 


DAY 1

Best practices for developing Cloud apps
Have a loosely coupled design
Architect for resiliency
Design for failure
Log metrics
Monitor performance
Implement strong DEVOPS model
Be aware of security and regulatory restrictions
Add security to every layer




Data


Application
Customer Owned
Guest OS
AWS Owned 
Hypervisor


Network


Physical

IAM Identity and Access Management
ARN Aws resource name

Data stores
S3 simple storage service
store and retrieve
scalable, reliable, fast, secure
3 hours downtime per year 
price based on storage

Glacier (think deep freezer storage)
Archived data, unlimited 
Low cost, Pay as you pull  it out

DynamoDB the nosql database
Document and key value pair store
Cost based on size and performance

Elasticache 
In mem cache

RDS
Relational
AWScovers backup and patching

Redshift
Warehousing pedabytes of data

CAP theory: sacrifice one for another
Consistency
Availability
Partition tolerance
AWS data stores consistency decreased as availability increased

Exponential back off
Allowing a exponential amount of time to recover depending on number resources

AWS allows for auto scaling
Fixed and percentage, up and down

DAY 2

Event driven development 

Kinesis
Streams/event channel
Writes 1000 rec/sec 1MB/SEC
Reads 5TPS, 2 MB/sec
1Mb blob max per
Add Firehose to dump data to stores

Orchestration SWF
Step functions now preferred to manage workflow SWF
Consider state machines
Edge transitions set the cost; Pay per transition
States are task, Choice, parallel, fail, success, wait

SNS simple notification service
Pub/sub, topic,fast as simple
256KB max msg

SQS simple queue service
Persisted, not FIFO by default, guaranteed delivery
Cost-based on millions of messages equals cents
Fifo is 300 messages per second
Up to 256 kilobytes Max per message
Based on polling 0 to 20 seconds
SNS + SQS = Fan-out pattern

Lambda
Compute service
Good for small process
Doesn't require ec2 instance
Serverless app
Use XRAY for debugging


AWS resources

https://console.aws.amazon.com


Solutions
https://us-west-2-aws-training.s3.amazonaws.com/awsu-ilt/AWS-100-DEV/v2.3/binaries/studentMaterials/fullCodeForAllLabs.html

