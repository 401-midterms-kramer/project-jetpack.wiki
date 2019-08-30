.env stuff (parsing from a non-static location)

automate the security group stuff 

instance will launch in default VPC (lee's is unreachable so the ec2 launch script will not work for him)
  - no action for this

no error handling for missing package.json

overall dependency on that AMI which requires manual updating

authentication is really bad
  - anyone can make a username/password
  - anyone can login to any server and use its resources with the hard coded credentials (lee:lee)

Static webpages are not currently supported 
  - our "demo-1" would make it trivial to make that work however (maybe make a user guide for that)
