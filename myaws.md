# Useful aws cli commands
| Command | Description | Example
| -- | -- | -- |
| aws configure | Configure access keys and Default region
| aws ec2 describe-availability-zones --query "AvailabilityZones[*].{"RegionName":RegionName,"ZoneName":ZoneName}" --output table | Display availability zones in a default location