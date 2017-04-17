## Pipeline Stages

**Name:** Application Build  
**Trigger:** Application Source (go, js), Dockerfile update,   
**Steps:**  
- Clone repo
- go build # API (and cli)
- go test
- yarn test # Client (spa)
- yarn build
- package # Potentially build out into a single binary.
- create artifact # with any luck this is a single go install, otherwise tar/zip up files.
- docker build -t candidate # candidate implies that we're going to use this for further testing...

**Name:** Staging Set Up  
**Trigger:** New Candidate Build (monitor the ECR repo), (or manually for now?)  
**Steps:**  
  - Create a new TaskDefinition pointing at the new image (It looks like TaskDefinitions do NOT support tagging, so we have a separately named TaskDefinition one for a candidate, one for production).
  - update the file to ECS
  - Run the task on the <staging-cluster>  # This will likely move to a Service definition ...

**Name:** Integration Testing  
**Trigger:** Manual (or staging set up success)  
**Step:s**  
   - Clone the source repo (integration testing in the same repo).
   - Run the integration tests (possibly go test, but more likely a Cucumber/capybara run).
   - Tag the candidate image as production (or perhaps tag as ProductionReady).
   
**Name:** Deploy  
**Trigger:** Manual (or successful integration testing)  
**Steps:**  
   - Create a new Task Definition pointing to the new production image (Update the service if required).
   - Run the task (or service.)
