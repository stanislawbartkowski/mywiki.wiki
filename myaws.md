# Useful aws cli commands
| Command | Description | Example
| -- | -- | -- |
| aws configure | Configure access keys and Default region

# Display availability zones in the default location
`
aws ec2 describe-availability-zones --query "AvailabilityZones[*].{"RegionName":RegionName,"ZoneName":ZoneName}" --output table 
`