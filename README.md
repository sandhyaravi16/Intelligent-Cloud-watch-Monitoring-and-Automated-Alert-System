# Intelligent-Cloud-watch-Monitoring-and-Automated-Alert-System


##  Project Overview

This project implements an automated AWS resource monitoring and alerting solution using Amazon CloudWatch, AWS Lambda, Amazon EventBridge, and Amazon SNS.

Amazon CloudWatch monitors EC2 instance performance metrics such as CPU Utilization and provides a centralized dashboard to visualize resource performance.

CloudWatch Alarms are configured to detect specific threshold conditions. When an alarm changes its state, Amazon EventBridge detects the matching event and triggers an AWS Lambda function.

The Lambda function processes the monitoring event and sends automated notifications through Amazon SNS to inform users about the alert.

This project helps identify potential infrastructure issues, visualize resource performance, and implement proactive monitoring through automated notifications.

##  Project Objectives

- Monitor AWS infrastructure using Amazon CloudWatch.
- Create a CloudWatch Dashboard for centralized monitoring.
- Track EC2 instance performance metrics.
- Configure CloudWatch Alarms for threshold-based monitoring.
- Use Amazon EventBridge to trigger automated workflows.
- Use AWS Lambda to process monitoring events.
- Send automated email notifications using Amazon SNS.
- Improve infrastructure visibility and issue detection.

##  Technologies Used

- **Amazon Web Services (AWS):** Cloud platform used to build and manage the monitoring solution.
- **Amazon EC2:** Virtual server used as the monitored AWS resource.
- **Amazon CloudWatch:** Monitors AWS resource metrics and creates alarms based on configured thresholds.
- **CloudWatch Dashboard:** Provides centralized graphical visualization of EC2 performance metrics.
- **CloudWatch Alarms:** Detects threshold conditions and monitors metric states.
- **Amazon EventBridge:** Detects matching CloudWatch alarm state-change events and triggers Lambda.
- **AWS Lambda:** Executes Python functions to process monitoring events and automate alert notifications.
- **Amazon SNS (Simple Notification Service):** Sends automated email notifications to subscribed users.
- **AWS IAM:** Manages permissions required for communication between AWS services.
- **Python:** Used to write the Lambda function.
- **AWS Management Console:** Used to configure and manage AWS services.

##  Architecture


             Amazon EC2 Instance
                      |
                      v
               Amazon CloudWatch
                      |
             +--------+--------+
             |                 |
             v                 v
      CloudWatch Dashboard  CloudWatch Alarm
       (Metrics & Graphs)         |
                                  v
                           Amazon EventBridge
                                  |
                                  v
                              AWS Lambda
                                  |
                                  v
                              Amazon SNS
                                  |
                                  v
                           Email Notification
```

##  Implementation Steps

### Step 1: Launch EC2 Instance

- Open the Amazon EC2 console.
- Launch an EC2 instance.
- Select the required AMI and instance type.
- Configure the key pair and security group.
- Launch the instance.

This EC2 instance will be used as the monitored resource.

### Step 2: Configure CloudWatch Monitoring

- Open the Amazon CloudWatch console.
- Navigate to Metrics.
- Select EC2 metrics.
- Monitor CPU Utilization and other available performance metrics.
- Verify that the EC2 metrics are available in CloudWatch.

CloudWatch collects and displays EC2 performance metrics.

### Step 3: Create CloudWatch Dashboard

- Open the Amazon CloudWatch console.
- Navigate to Dashboards.
- Select Create Dashboard.
- Enter a dashboard name.
- Add metric widgets.
- Select EC2 metrics.
- Choose CPU Utilization and other required metrics.
- Configure graphs to visualize resource performance.
- Save the dashboard.

The dashboard provides a centralized view of EC2 performance metrics and helps monitor infrastructure health.

### Step 4: Create CloudWatch Alarm

- Navigate to CloudWatch Alarms.
- Select Create Alarm.
- Choose the EC2 CPU Utilization metric.
- Configure a threshold, for example CPU utilization greater than 80%.
- Define the evaluation period.
- Configure the alarm condition.
- Create the alarm.

When the configured threshold condition is met, the alarm changes its state.

### Step 5: Create SNS Topic

- Open the Amazon SNS console.
- Navigate to Topics.
- Create a new topic.
- Choose Standard topic.
- Enter a topic name.
- Create the topic.
- Create an email subscription.
- Confirm the subscription using the email received.

SNS is used to deliver monitoring notifications to subscribed users.

### Step 6: Create Lambda Function

- Open the AWS Lambda console.
- Create a new Lambda function.
- Select Python as the runtime.
- Configure the execution role.
- Write Python code to process the incoming event.
- Configure the function to publish alert messages to the SNS topic.

The Lambda function processes monitoring events and sends notifications through SNS.

### Step 7: Configure EventBridge

- Open the Amazon EventBridge console.
- Create an event rule.
- Configure an event pattern for CloudWatch alarm state changes.
- Select the required alarm event condition.
- Choose the Lambda function as the target.
- Configure the necessary permissions.
- Create and enable the rule.

EventBridge detects matching events and automatically invokes the Lambda function.

### Step 8: Test Automated Alerts

- Generate or wait for a matching monitoring event.
- Check the CloudWatch alarm state.
- Verify that EventBridge detects the event.
- Check Lambda execution logs in CloudWatch Logs.
- Verify that SNS sends the email notification.

### Step 9: Verify the Project

Confirm the following:

- EC2 metrics are visible in CloudWatch.
- CloudWatch Dashboard displays performance graphs.
- CloudWatch Alarm is configured.
- EventBridge rule is enabled.
- Lambda function executes successfully.
- SNS email notification is received.

##  Project Workflow

1. Launch an EC2 instance.
2. Configure CloudWatch monitoring.
3. Create a CloudWatch Dashboard to visualize EC2 metrics.
4. Create a CloudWatch Alarm with a configured threshold.
5. Create an SNS topic and email subscription.
6. Develop a Python Lambda function.
7. Configure EventBridge to detect matching CloudWatch alarm state-change events.
8. EventBridge triggers the Lambda function.
9. Lambda processes the event and publishes an alert message to SNS.
10. SNS sends an automated email notification.
11. Verify the complete monitoring and alerting workflow.

##  Key Concepts Learned

- Amazon EC2 monitoring.
- Amazon CloudWatch metrics.
- CloudWatch Dashboards and metric widgets.
- CloudWatch Alarms and threshold configuration.
- Amazon EventBridge event rules.
- AWS Lambda serverless computing.
- Python-based event processing.
- Amazon SNS notifications.
- IAM roles and permissions.
- CloudWatch Logs and troubleshooting.
- Event-driven architecture.
- Automated cloud monitoring and alerting.

##  Expected Outcome

- Centralized EC2 performance monitoring.
- Graphical visualization of resource metrics.
- Automatic detection of configured alarm conditions.
- Event-driven Lambda execution.
- Automated email notifications through SNS.
- Improved visibility into AWS infrastructure performance.
- Reduced manual monitoring efforts.
- Proactive identification of infrastructure issues.

##  Conclusion

This project demonstrates how AWS monitoring and serverless services can be integrated to build an intelligent monitoring and automated alerting system.

By combining Amazon CloudWatch, CloudWatch Dashboards, CloudWatch Alarms, Amazon EventBridge, AWS Lambda, and Amazon SNS, the project enables centralized infrastructure monitoring, event-driven automation, and automated email notifications.

It provides practical experience in cloud monitoring, serverless automation, event-driven architecture, Python programming, and AWS service integration.

