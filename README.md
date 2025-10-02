# s3fs_user_data
Sample script for s3fs installation and bringup in EC2 user data
user_data_script = f'''#!/bin/bash
set -e

# Update system
yum update -y

# Install s3fs-fuse
amazon-linux-extras install epel -y
yum install s3fs-fuse -y

# Create mount point
mkdir -p {S3_MOUNT_POINT}

# Mount S3 bucket using IAM role (no credentials needed)
echo "{S3_BUCKET_NAME} {S3_MOUNT_POINT} fuse.s3fs _netdev,allow_other,iam_role=auto,url=https://s3.amazonaws.com 0 0" >> /etc/fstab

# Mount the bucket
mount -a

# Verify mount
if mountpoint -q {S3_MOUNT_POINT}; then
    echo "S3 bucket successfully mounted at {S3_MOUNT_POINT}" > /var/log/s3fs-mount.log
    chmod 777 {S3_MOUNT_POINT}
else
    echo "Failed to mount S3 bucket" > /var/log/s3fs-mount-error.log
fi

# Create a test file
echo "S3 bucket mounted successfully on $(hostname) at $(date)" > {S3_MOUNT_POINT}/mount-test-$(hostname).txt
'''

print("✅ User data script prepared for s3fs-fuse installation and S3 mounting")

# 15. Create or find existing EC2 instances
print("Checking for existing EC2 instances...")
existing_public_instance = find_existing_resource_by_name('instance', PUBLIC_INSTANCE_NAME)
existing_private_instance = find_existing_resource_by_name('instance', PRIVATE_INSTANCE_NAME)
