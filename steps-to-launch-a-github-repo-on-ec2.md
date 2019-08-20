1. launch ec2 instance (t3.n or t3.m aws sdk probably)
2. install nvm on the instance (probably with user data)
3. git clone down the repo (userdata again)
4. node index.js /server.js (should be readable from the package.json)
5. security group needs an ingress based on the port for the server (security group inbound TCP port 3000 from all sources as an example)
6. celebrate