Welcome to the www-wraith-cloud wiki!

----
## Deployment

The web site is deployed to AWS S3 bucket, according to Kyle Galbraith's article on Medium: [How to Host a Website on S3 Without Getting Lost in the Sea](https://medium.freecodecamp.org/how-to-host-a-website-on-s3-without-getting-lost-in-the-sea-e2b82aa6cd38).

### AWS Admin

The AWS region is `eu-west-2`, that is named EU (London).<br>
The S3 bucket name is `www.wraith.cloud`.<br>
The S3 website url is `http://www.wraith.cloud.s3-website-eu-west-2.amazonaws.com/`.

1. Configure the bucket for static website hosting:<br><br>
`$ aws s3 website s3://www.wraith.cloud/ --index-document index.html --error-document error.html`<br><br>
1. Configure anonymous access to the bucket by setting the bucket policy to have public read access to anyone in the world:<br><br>`aws s3api put-bucket-policy --bucket www.wraith.cloud --policy file://s3-bucket-policy.json`<br><br>The policy file, `s3-bucket-policy.json`, is as follows:
````
{
    "Version": "2018-10-13",
    "Id": "PolicyForPublicWebsiteContent",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::www.wraith.cloud/*"
        }
    ]
}
````




