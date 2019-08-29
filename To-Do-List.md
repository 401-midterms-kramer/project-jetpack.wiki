Current state of "starting up"
 - [ ] pre-requisites
   - [ ] AWS account
   - [ ] local credentials for AWS CLI (aws-sdk will pull these creds for all of the actions in this)
 - [ ] create a PEM key on your aws account I wrote a script for this and changed the name of the pem file to match in the ec2-launch script to match also my version of the launch script was on the wrong ami (might have missed a pull from brandyns branch so we may have a conflict on that line later.
 - [ ] run the app.js (currently with the terminate commented out)
 - [ ] Set security group rules ("a very specific AWS thing") might have time to automate this
    - [ ] sg rule TCP 22 anywhere
    - [ ] sg rule tcp 3000 anywhere
    - [ ] sg rule tcp 3001-4000 anywhere
    - [ ] sg rule 12027 from instances private dns
 - [ ] now the client will work following the prompts as normal

To Do list:
 - [ ] this is all slightly better and still should be improved