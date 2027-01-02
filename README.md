### What Is This

This is the implementation of an AWS Lambda Function which is defined in the https://github.com/ahsanjkhan/MathPracsSessionRemindersCDK repository.

The purpose of this Lambda is to process automated session text message reminders for students enrolled in tutoring with MathPracs.

You can learn more about MathPracs at https://mathpracs.com

### How Does It Work

The Lambda is invoked by an AWS EventBridge Scheduler Rule every 3 minutes.

It scans the Sessions DynamoDB table for sessions starting within the next 5 hours. It only sends reminders for sessions titled exactly "<Name> Tutoring" or "<Name> Tutoring Demo" (`VALID_SESSION_NAME_SUFFIXES`), so "(no-show)" and "(Proposed)" sessions get none.

For each upcoming session, it queries the Students DynamoDB table to get phone numbers with SMS enabled. If the only ones are the default numbers added to every new student (read from an SSM parameter created by MathPracs-TutoringManagement-CDK), it raises an alarm, since no parent would get the reminder.

Finally, it integrates with Twilio to send out the text message reminders and tracks sent messages in DynamoDB to prevent duplicates. Each parent reminder ends with "Need to make changes? Visit https://app.mathpracs.com to see your options." (`PORTAL_OPTIONS_NOTICE`), pointing parents to the parent portal.

When anything fails, the Lambda logs it and records a failure in CloudWatch, which sets off one alarm for the whole Lambda. The alarm notifier Lambda then posts to Discord with a link to the logs, where the exact reason is.

### What Are The Components

AWS Lambda, AWS DynamoDB, AWS EventBridge Scheduler, AWS SecretsManager, AWS SSM Parameter Store, AWS CloudWatch, Twilio API.
