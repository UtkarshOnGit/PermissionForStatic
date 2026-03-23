# PermissionForStatic


Go to the S3 Console and click on your bucket name.

Go to the Permissions tab.

Scroll down to Bucket policy and click Edit.

Paste the following JSON code into the editor.

CRITICAL: Replace YOUR-BUCKET-NAME with the actual name of your bucket.

JSON
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
        }
    ]
}

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
        }
    ]
}
Click Save changes.

Refresh your website URL—it should work now!
