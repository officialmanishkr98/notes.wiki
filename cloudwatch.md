To set up a CloudWatch Agent on your EC2 instance to ship logs to AWS CloudWatch, follow these steps:

### Step 1: Install the CloudWatch Agent

1. **Connect to your EC2 instance**:
   ```sh
   ssh -i your-key-pair.pem ec2-user@your-ec2-instance-public-dns
   ```

2. **Download the CloudWatch Agent**:
   ```sh
   wget https://s3.amazonaws.com/amazoncloudwatch-agent/amazon_linux/amd64/latest/amazon-cloudwatch-agent.rpm
   ```

3. **Install the CloudWatch Agent**:
   ```sh
   sudo rpm -U ./amazon-cloudwatch-agent.rpm
   ```

### Step 2: Create CloudWatch Agent Configuration File

1. **Create a configuration file**:
   ```sh
   sudo vim /opt/aws/amazon-cloudwatch-agent/bin/config.json
   ```

2. **Add the following content to the configuration file**:
   ```json
   {
     "logs": {
        "logs_collected": {
            "files": {
                "collect_list": [
                    {
                        "file_path": "/var/log/syslog",
                        "log_group_name": "/aws/ec2/testing",
                        "log_stream_name": "{instance_id}/syslog",
                        "timestamp_format": "%b %d %H:%M:%S"
                    },
                    {
                        "file_path": "/home/ubuntu/maven/logs/application.log",
                        "log_group_name": "/aws/ec2/testing",
                        "log_stream_name": "{instance_id}/java",
                        "timestamp_format": "%b %d %H:%M:%S"
                    }
                ]
            }
        }
      }
   }
   ```
   Ensure the `log_stream_name` is unique (you can use `{instance_id}` for instance-specific logs).

### Step 3: Start the CloudWatch Agent

1. **Start the CloudWatch Agent using the configuration file**:
   ```sh
   sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
   ```

### Step 4: Verify the CloudWatch Agent is Running

1. **Check the status of the CloudWatch Agent**:
   ```sh
   sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a status
   ```

2. **Verify logs in CloudWatch**:
   - Go to the [CloudWatch Console](https://console.aws.amazon.com/cloudwatch/)
   - Navigate to **Logs** and then to your log group (`your-log-group`)
   - You should see log streams being created and logs being uploaded.

### Step 5: Optional - Set Up IAM Role for EC2 Instance

Ensure your EC2 instance has the necessary IAM role with permissions to write to CloudWatch Logs.

1. **Attach an IAM role to your EC2 instance**:
   - Go to the [IAM Console](https://console.aws.amazon.com/iam/)
   - Create a role with the policy `CloudWatchAgentServerPolicy` or attach the AWS-managed policy `CloudWatchAgentServerPolicy` to an existing role.
   - Attach this IAM role to your EC2 instance.

### Example Policy for CloudWatch Logs

If you need a custom policy, here is an example policy you can use:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "logs:PutLogEvents",
                "logs:DescribeLogStreams",
                "logs:DescribeLogGroups",
                "logs:CreateLogStream",
                "logs:CreateLogGroup"
            ],
            "Resource": "*"
        }
    ]
}
```

Following these steps will set up the CloudWatch Agent on your EC2 instance to ship your logs to AWS CloudWatch.