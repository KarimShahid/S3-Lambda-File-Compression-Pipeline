# S3 Lambda File Compression Pipeline

A serverless file compression pipeline that automatically compresses files uploaded to an S3 bucket using AWS Lambda.

## Architecture

```
S3 Bucket (uploads/) → Event Notification → Lambda Function → S3 Bucket (compressed/)
```

## Prerequisites

- AWS Account
- AWS CLI configured (optional)
- Appropriate IAM permissions for S3 and Lambda

## Setup Instructions

### 1. Create S3 Bucket

Create a new S3 bucket in your desired region:

```bash
aws s3 mb s3://your-bucket-name
```

### 2. Create Folder Structure

Create two folders inside the bucket:
- `uploads/` - For uploading source files
- `compressed/` - For storing compressed files

### 3. Create Lambda Function

#### IAM Role Requirements

Create an IAM role for Lambda with the following permissions:
- `AWSLambdaBasicExecutionRole` (for CloudWatch Logs)
- S3 permissions for the bucket:
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": [
          "s3:GetObject",
          "s3:PutObject"
        ],
        "Resource": "arn:aws:s3:::your-bucket-name/*"
      }
    ]
  }
  ```

#### Lambda Configuration

- **Runtime**: Python 3.x
- **Handler**: `lambda_function.lambda_handler`
- **Timeout**: 5 minutes (adjust based on file sizes)
- **Memory**: 512 MB (adjust based on file sizes)

#### Lambda Code

```python
import boto3
import gzip
import os
import shutil

s3 = boto3.client('s3')

def lambda_handler(event, context):
    # Parse event details
    record = event['Records'][0]
    bucket = record['s3']['bucket']['name']
    key = record['s3']['object']['key']

    # Avoid infinite loops: skip if already in compressed/
    if key.startswith("compressed/"):
        return {"status": "skip", "reason": "already compressed prefix"}

    # Temporary file paths
    in_path = '/tmp/input_file'
    out_path = '/tmp/output_file.gz'

    # Download source file
    s3.download_file(bucket, key, in_path)

    # Define destination key
    base_name = os.path.basename(key)
    compressed_key = f"compressed/{base_name}.gz"

    # Compress file in chunks
    with open(in_path, 'rb') as f_in, gzip.open(out_path, 'wb') as f_out:
        shutil.copyfileobj(f_in, f_out, length=1024 * 1024)

    # Upload compressed file to S3
    s3.upload_file(out_path, bucket, compressed_key)

    # Log completion
    print(f"✅ File '{key}' compressed to '{compressed_key}' in bucket '{bucket}'")

    return {"status": "done", "compressed_file": compressed_key}
```

### 4. Configure S3 Event Notification

1. Navigate to your S3 bucket in the AWS Console
2. Go to **Properties** tab
3. Scroll to **Event notifications** section
4. Click **Create event notification**
5. Configure the event:
   - **Event name**: `compress-uploads`
   - **Prefix**: `uploads/`
   - **Event types**: Select `PUT` (All object create events)
   - **Destination**: Lambda function
   - **Lambda function**: Select your compression function

## Testing

### Upload a Test File

Upload any file to the `uploads/` folder:

```bash
aws s3 cp test-file.txt s3://your-bucket-name/uploads/
```

### Verify Compression

Check the `compressed/` folder for the compressed file:

```bash
aws s3 ls s3://your-bucket-name/compressed/
```

The compressed file will be named `test-file.txt.gz`

### Monitor Execution

Check CloudWatch Logs for Lambda execution details and the success message.

## Features

- **Automatic Compression**: Files are automatically compressed upon upload
- **Loop Prevention**: Skips files already in the `compressed/` folder
- **Memory Efficient**: Uses chunk-based compression for large files
- **Serverless**: Fully managed, scales automatically

## File Size Considerations

For large files (>100 MB), consider:
- Increasing Lambda timeout (max 15 minutes)
- Increasing Lambda memory allocation
- Using S3 multipart upload for compressed files

## Cost Optimization

- Lambda charges based on execution time and memory
- S3 charges for storage and data transfer
- Consider lifecycle policies to move old files to cheaper storage classes

## Troubleshooting

**Lambda timeout errors**: Increase timeout in Lambda configuration

**Permission denied errors**: Verify IAM role has correct S3 permissions

**Files not compressing**: Check CloudWatch Logs for error messages

**Infinite loop**: Ensure event notification prefix is set to `uploads/` only

## License

This project is provided as-is for educational and commercial use.