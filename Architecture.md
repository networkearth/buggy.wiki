# Constraints
1. iNaturalist does not allow for posting under a group - information has to be posted as the observer.
2. Kobo Toolbox itself has no way to deal with sensitive information - all we will have is a public identifier like an email. This raises two issues - (1) in no way can we put a password into a kobo record - (2) it's possible that someone could attempt to insert data as another person. Therefore we need another forum to allow people to sign off on the records they want uploaded to iNaturalist. 
3. iNaturalist only allows for ~1 request to their API per second per oauth token. This means that we need to be able to queue up jobs for submissions which in turn means that we need to be able to hold onto credentials for at least the amount of time between submission of consent to upload and the upload itself. Furthermore during that time we need a way to let the user know that submissions are in progress so that they don't end up creating duplications of work. 

# Solution
![security](https://user-images.githubusercontent.com/16074833/201939831-26f33de1-e41e-4769-9bb7-73e4156c7717.png)

1. **Queueing** by using S3 and AWS Batch we can effectively create a queue of jobs that the API can read from. Data can asynchronously get added to the S3 Bucket and then AWS Batch can have a queue of jobs that link back to the S3 bucket through user emails.
2. **Access Controls and Encryption** by using S3 Encryption and only allowing the batch jobs and API to read from the bucket we can ensure no malicious hands get on user data. In order to allow cleanup by admins we _can_ allow for delete access to human users.

