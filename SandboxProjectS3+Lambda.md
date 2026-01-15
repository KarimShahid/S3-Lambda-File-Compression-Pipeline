# Sandbox Project: S3 + Lambda

Create a s3 bucket

![Screenshot 2025-09-05 at 4.17.51 AM.png](images/Screenshot_2025-09-05_at_4.17.51_AM.png)

Create two folders inside of the bucket

![Screenshot 2025-09-05 at 4.18.14 AM.png](images/Screenshot_2025-09-05_at_4.18.14_AM.png)

Create the Lambda function

![Screenshot 2025-09-05 at 4.28.39 AM.png](images/Screenshot_2025-09-05_at_4.28.39_AM.png)

Hooking the S3 with Lambda.

s3 bucket → Permission tabs → Event Notifications

![Screenshot 2025-09-05 at 4.42.02 AM.png](images/Screenshot_2025-09-05_at_4.42.02_AM.png)

![Screenshot 2025-09-05 at 4.42.51 AM.png](images/Screenshot_2025-09-05_at_4.42.51_AM.png)

![Screenshot 2025-09-05 at 4.43.21 AM.png](images/Screenshot_2025-09-05_at_4.43.21_AM.png)

Updating the Lambda Code

```python
import boto3
import gzip
import os
import shutil

s3 = boto3.client('s3')

def lambda_handler(event, context):
    # --- 1) Parse event details ---
    record = event['Records'][0]
    bucket = record['s3']['bucket']['name']
    key = record['s3']['object']['key']

    # --- 2) Avoid loops: skip if already in compressed/ ---
    if key.startswith("compressed/"):
        return {"status": "skip", "reason": "already compressed prefix"}

    # --- 3) Temp paths ---
    in_path = '/tmp/input_file'
    out_path = '/tmp/output_file.gz'

    # --- 4) Download source file ---
    s3.download_file(bucket, key, in_path)

    # --- 5) Destination key ---
    base_name = os.path.basename(key)
    compressed_key = f"compressed/{base_name}.gz"

    # --- 6) Compress file in chunks ---
    with open(in_path, 'rb') as f_in, gzip.open(out_path, 'wb') as f_out:
        shutil.copyfileobj(f_in, f_out, length=1024 * 1024)

    # --- 7) Upload back to S3 ---
    s3.upload_file(out_path, bucket, compressed_key)

    # --- 8) Log notification ---
    print(f"✅ File '{key}' was compressed to '{compressed_key}' in bucket '{bucket}'")

    return {"status": "done", "compressed_file": compressed_key}

```

Testing the pipeline

uploading to the /uploads

![Screenshot 2025-09-05 at 4.46.04 AM.png](images/285c5eb5-a99a-45f5-a5b6-ab5833e93c0f.png)

![Screenshot 2025-09-05 at 4.48.06 AM.png](images/Screenshot_2025-09-05_at_4.48.06_AM.png)

Checking if /compressed has the img file or not

The img file has been compressed and moved to /compressed

![Screenshot 2025-09-05 at 4.47.05 AM.png](images/Screenshot_2025-09-05_at_4.47.05_AM.png)

![Screenshot 2025-09-05 at 4.47.46 AM.png](images/Screenshot_2025-09-05_at_4.47.46_AM.png)