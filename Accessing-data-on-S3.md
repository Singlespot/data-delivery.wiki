## Preparation

In order to access data from Singlespot Data Delivery system, make sure that you have access and credentials granted by Singlepsot before hand.

## Why S3 ?

Singlespot Data Delivery use S3 as default storage.

If you want another solution, please contact us in order to discuss the possibility and pricing.

## AWS CLI

AWS provide a CLI (Command Line Interface) which allows access to S3.

* Installation documentation ([link](https://docs.aws.amazon.com/cli/latest/userguide/install-linux-al2017.html)).
* Usage documentation ([link](https://docs.aws.amazon.com/cli/latest/reference/s3/index.html)).

Here is a small example of how to use to access the data:

```sh
# List directories
aws s3 ls s3://data-stream-partners-sink/{your-aws-role-username}/

# Download directories
aws s3 cp --recursive s3://data-stream-partners-sink/{your-aws-role-username}/path/to/the/desired/directory/ .

# Download files
aws s3 cp s3://data-stream-partners-sink/{your-aws-role-username}/path/to/the/desired/file.json.gz .
```

You can also use the `sync` argument to replace `cp`, see the documentation for the options.

## S3Browser (Windows)

One of the third-party tools we recommend for browsing and downloading files from S3 on Windows is [S3Browser](http://s3browser.com/).

It offer a great support of the S3 Api and more functionnality than the online interface.

The steps to access your data on S3 with S3Browser:

* **Accounts** -> **Add new account...**     -> _Insert the credentials given by Singlespot._
* **Buckets**  -> **Add External Bucket...** -> _data-stream-partners-sink/{your-aws-role-username}_

## Cyberduck (Mac OS / Windows)

On Mac Os, we use [Cyberduck](https://cyberduck.io/) as it is not as user-friendly than the last one.

You will need to create a bookmark as the _open connection window_ does not allow that many options.

The steps to access your data on S3 with Cyberduck:

* **Bookmark** -> **New Bookmark**
* **Protocol** -> **Amazon S3**
* **Server Url** -> _data-stream-partners-sink.s3.amazonaws.com_
* **Access Key ID** -> Credentials given by Singlespot
* **Path** -> _data-stream-partners-sink/{your-aws-role-username}/_

## Code integration

AWS provide many sdk available in many programming languages.

This section will demonstrate how to access your data using Python and the [boto3 library](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html).

### Listing a directory content.
```python
# This is a partial listing. It should be enough for checking and understanding the content of a directory.
# To understand why, read list_objects_v2 documentation.
import boto3


if __name__ == '__main__':
    s3 = boto3.client(
        's3',
        aws_access_key_id="YOUR_AWS_KEY_ID",
        aws_secret_access_key="YOUR_AWS_SECRET_KEY"
    )
    response = s3.list_objects_v2(Bucket='data-stream-partners-sink', Prefix='aws_role_username/path/to/what/you/want')
    for item in response['Contents']:
        print(item['Key'])
```

### Downloading a single file
```python
import boto3

if __name__ == '__main__':
    s3 = boto3.client(
        's3',
        aws_access_key_id="YOUR_AWS_KEY_ID",
        aws_secret_access_key="YOUR_AWS_SECRET_KEY"
    )
    response = s3.download_file('data-stream-partners-sink', 'path/inside/the/bucket/to/file.json.gz', 'myfile.json.gz')
```
### Downloading a single file
```python
import boto3

if __name__ == '__main__':
    s3 = boto3.client(
        's3',
        aws_access_key_id="YOUR_AWS_KEY_ID",
        aws_secret_access_key="YOUR_AWS_SECRET_KEY"
    )
    response = s3.download_file('data-stream-partners-sink', 'path/inside/the/bucket/to/file.json.gz', 'myfile.json.gz')
```

Now, you can play with boto3 to do more advanced integration. Boto3 supports a large part of every AWS API, S3 in particular.