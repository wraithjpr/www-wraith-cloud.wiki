Welcome to the www-wraith-cloud wiki!

---

## Deployment

The web site is deployed to AWS S3 bucket, according to Kyle Galbraith's article on Medium:

[How to Host a Website on S3 Without Getting Lost in the Sea](https://medium.freecodecamp.org/how-to-host-a-website-on-s3-without-getting-lost-in-the-sea-e2b82aa6cd38).

The AWS example is at:

[Example: Setting up a Static Website Using a Custom Domain](https://docs.aws.amazon.com/AmazonS3/latest/dev/website-hosting-custom-domain-walkthrough.html).

### AWS Admin

1. Create an S3 bucket:

   - Name is `www.wraith.cloud`;
   - AWS region is `eu-west-2`, that is EU (London).

   `$ aws s3 mb s3://www.wraith.cloud --region eu-west-2`

   or...

   `$ aws s3api create-bucket --bucket www.wraith.cloud --region eu-west-2 --create-bucket-configuration LocationConstraint=eu-west-2`

   The S3 website url is `http://www.wraith.cloud.s3-website.eu-west-2.amazonaws.com/`.

1. Configure the bucket for static website hosting:

   `$ aws s3 website s3://www.wraith.cloud/ --index-document index.html --error-document error.html`

1. Configure anonymous access to the bucket by setting the bucket policy to have public read access to anyone in the world:

   `$ aws s3api put-bucket-policy --bucket www.wraith.cloud --policy file://./aws/s3-bucket-policy.json`

   The policy file, `./aws/s3-bucket-policy.json`, is as follows:

   ```json
   {
     "Id": "PolicyForPublicWebsiteContent",
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Action": ["s3:GetObject"],
         "Effect": "Allow",
         "Resource": "arn:aws:s3:::www.wraith.cloud/*",
         "Principal": "*"
       }
     ]
   }
   ```

1. Set a DNS alias that maps `www.wraith.cloud` to `www.wraith.cloud.s3-website.eu-west-2.amazonaws.com` by creating a record set for `www.wraith.cloud` in AWS Route 53.

   `$ aws route53 change-resource-record-sets --hosted-zone-id Z2WNIS547OEQFQ --change-batch file://./aws/create-dns-alias.www-wraith-cloud.json`

   The change-batch file, `./aws/create-dns-alias.www-wraith-cloud.json`, is as follows:

   ```json
   {
     "Comment": "Create DNS alias to map www.wraith.com to www.wraith.cloud.s3-website.eu-west-2.amazonaws.com",
     "Changes": [
       {
         "Action": "UPSERT",
         "ResourceRecordSet": {
           "Name": "www.wraith.cloud",
           "Type": "A",
           "AliasTarget": {
             "HostedZoneId": "Z3GKZC51ZF0DB4",
             "DNSName": "s3-website.eu-west-2.amazonaws.com",
             "EvaluateTargetHealth": false
           }
         }
       }
     ]
   }
   ```

   The `change-resource-record-sets` responds with a change id and a status. The change will be `PENDING`. You may check the status while the change propagates to the DNS servers, and the status should finally be `INSYNC`:

   `$ aws route53 get-change --id <value in response to change-resource-record-sets command>`

   **NB.** The Galbraith article instructs you to create a CNAME (canonical name) entry in the DNS. However, this did not work in AWS Route 53 and you should create a record set of type A (IPv4 address) instead. That works. See [docs.aws.amazon.com/AmazonS3/latest/dev/website-hosting-custom-domain-walkthrough.html](https://docs.aws.amazon.com/AmazonS3/latest/dev/website-hosting-custom-domain-walkthrough.html).

1. Upload the `index.html` file to the S3 bucket:

   - `aws s3 sync ./build s3://www.wraith.cloud --delete`

     or...

   - `aws s3 cp ./build/ s3://www.wraith.cloud/ --recursive`

     or...

   - `$ aws s3api put-object --bucket www.wraith.cloud --key index.html --body ./build/index.html --content-type text/html`

1. Configure web traffic logging. See the [AWS docs](https://docs.aws.amazon.com/AmazonS3/latest/dev/LoggingWebsiteTraffic.html).

   1. Create a bucket for logging named `logs.wraith.cloud` in the same AWS Region that the `www.wraith.cloud` bucket was created in.

      `$ aws s3 mb s3://logs.wraith.cloud --region eu-west-2`

      or...

      `$ aws s3api create-bucket --bucket logs.wraith.cloud --region eu-west-2 --create-bucket-configuration LocationConstraint=eu-west-2`

      The location of the logs is: `http://logs.wraith.cloud.s3.amazonaws.com/`

   1. Create two folders in the `logs.wraith.cloud` bucket; one named `root`, and the other named `cdn`. If you configure Amazon CloudFront to speed up your website, you will use the `cdn` folder.

      `$ aws s3api put-object --bucket logs.wraith.cloud --key root/`

      `$ aws s3api put-object --bucket logs.wraith.cloud --key cdn/`

   1. First, grant S3 permission with put-bucket-acl:

      `$ aws s3api put-bucket-acl --bucket logs.wraith.cloud --grant-write URI=http://acs.amazonaws.com/groups/s3/LogDelivery --grant-read-acp URI=http://acs.amazonaws.com/groups/s3/LogDelivery`

      This is required to grant S3's log delivery system the necessary permissions (write and read-acp permissions).

   1. Then, apply the logging policy by setting the server access logging in the `www.wraith.cloud` bucket, targetting the `root/` prefix in the `logs.wraith.cloud` bucket.

      `$ aws s3api put-bucket-logging --bucket www.wraith.cloud --bucket-logging-status file://./aws/bucket-logging-status.www-wraith-cloud.json`

      The bucket-logging-status file, `./aws/bucket-logging-status.www-wraith-cloud.json`, is as follows:

      ```json
      {
        "LoggingEnabled": {
          "TargetBucket": "logs.wraith.cloud",
          "TargetPrefix": "root/"
        }
      }
      ```

---
