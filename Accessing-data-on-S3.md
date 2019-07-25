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

# Download directories / files
aws s3 cp --recursive s3://data-stream-partners-sink/{your-aws-role-username}/path/to/the/desired/directory/ .
aws s3 cp s3://data-stream-partners-sink/{your-aws-role-username}/path/to/the/desired/file.json.gz .
```

## Windows

## MAC

## Code integration
