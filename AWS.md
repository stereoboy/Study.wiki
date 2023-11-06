# Make Bucket Public
* https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteAccessPermissionsReqd.html

# Copy data from an S3 bucket to another account and Region by using the AWS CLI

* https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/copy-data-from-an-s3-bucket-to-another-account-and-region-by-using-the-aws-cli.html

## Trouble Shooting
```
aws s3 sync s3://source/object-name s3://destination/object-name/
An error occurred (AccessDenied) when calling the GetObjectTagging operation: Access Denied
```
* https://stackoverflow.com/questions/68824370/amazon-s3-cp-fails-with-accessdenied-when-calling-the-getobjecttagging-operati

```
aws s3 sync s3://source/object-name s3://destination/object-name/ --copy-props none
```
