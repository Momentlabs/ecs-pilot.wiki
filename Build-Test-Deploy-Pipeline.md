## Pipeline Stages

**Name:** Application Build  
**Trigger:** Application Source (go, js), Dockerfile update,   
**Creds:** AWS/IAMRole(ECS/ECR), Github(source)  
**Steps:**  
- Clone repo
- go build # API (and cli)
- go test
- yarn test # Client (spa)
- yarn build
- package # Potentially build out into a single binary.
- create artifact # with any luck this is a single go install, otherwise tar/zip up files.
- docker build -t candidate # candidate implies that we're going to use this for further testing...\
- docker login, docker tag, docker push # Tag and push the repo to ECR.
- create new TaskDefintion pointing at this new image (td's can't be tagged, so we have to use a naming convention?)
- update this TD to ECS.

**Name:** Staging Set Up  
**Trigger:** New Candidate Build (monitor the ECR repo), (or manually for now?)  
**Creds:** AWS/IAMRole(ECS)  
**Steps:**  
  - Run the task on the <staging-cluster>  # This will likely move to a Service definition ...

**Name:** Integration Testing  
**Trigger:** Manual (or staging set up success)  
**Creds:** Github, AWS/IAMRole(ECS/ECR)  
**Steps:**  
   - Clone the source repo (integration testing in the same repo).
   - Run the integration tests (possibly go test, but more likely a Cucumber/capybara run).
   - Tag the candidate image as production (or perhaps tag as ProductionReady).

**Name:** Release  
**Trigger:** Manual (or succesful integration testing) 
**Creds:** Github, AWS/IAMRole(ECS/ECR)  
**Steps:**
   - Run the production to extract the binary # NOTE this doesn't release the binary for DARWIN!!!
   - push the binary to github releases.

**Name:** Deploy  
**Trigger:** Manual (or release)  
**Creds:** AWS/IAMRole(ECS/ECR)  
**Steps:**  
   - Create a new Task Definition pointing to the new production image (Update the service if required).
   - Run the task (or service.)
