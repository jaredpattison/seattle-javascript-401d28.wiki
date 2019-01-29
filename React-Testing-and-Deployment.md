## Shallow Rendering API
- Helps in unit testing components
- Avoids asserting behavior of child components
## Static Rendering API
- Renders Static components to HTML -> analyze structure
## Full Rendering API
- Mounts the component in the DOM
- Tests can affect each other if using same DOM
- DOM API must be available at global scope
- Must be run in browser environment
- Can test components that are wrapped in higher order components
## Snapshot Testing
- Renders a UI component, takes a snapshot, compares that to file
- If the test fails, you have a bug or need to update the snapshot
- jest --updateSnapshot
- Or when you review the test you can choose to update snapshot
- Inline snapshots are written back to source code
- Property Matchers test fields like dates and user names
## Continuous Deployments 
- Infrastructure as Code systems provide infrastructure provisioning with machine-readable config files
- Deployment Requirements: Git push triggering, npm build, S3, A CDN
- CloudFormation - upload YAML config files
- Create S3 bucket 
- CloudFront
- CodeBuild
- CodePipeline








