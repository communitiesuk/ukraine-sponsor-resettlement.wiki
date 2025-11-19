# App Changes

Changes to the webapp (including the sidekiq container) are deployed by GitHub actions

## Staging

Deploying to staging is done via the [`deploy-aws-staging.yml` GitHub actions workflow](https://github.com/communitiesuk/ukraine-sponsor-resettlement/blob/master/.github/workflows/deploy-aws-staging.yml)

* When a PR is opened or updated, or there are new commits on the master branch, GitHub actions runs the CI tests. These CI tests are:
  * ruby spec tests
  * rubocop linting
  * bundler-audit dependency auditing
  * brakeman static analysis
* If the CI tests pass, it builds the container image and pushes it to the ECR repository in the staging AWS account under the `latest` tag
* Then, it updates the ECS services (webapp and sidekiq) in the staging account with a new deployment being forced, which deploys the newly pushed image

## Production

Changes are only deployed to production when the [`deploy-aws-production.yml` workflow](https://github.com/communitiesuk/ukraine-sponsor-resettlement/blob/master/.github/workflows/deploy-aws-production.yml) is manually run. When this workflow runs, it:
* Click on 'run workflow', in the pop-up window make sure the branch is set to master and enter 'master' in the text box
* Requires approval from a member of the managed service team (the workflow is paused until this is given)
* Builds the container image
* Pushes the container image to the ECR repo in the production account under the `latest` tag
* Updates the ECS services (webapp and sidekiq) in the production account with a new deployment being forced, which deploys the newly pushed image

# Infrastructure Changes

## App Infrastructure

Changes to the app infrastructure are deployed by terraform through AWS CodePipeline. The CodePipeline lives in the development/CI AWS account and is called `paasmigration-tfpipeline`. The terraform code lives in [the ukraine-sponsor-terraform-scripts repo](https://github.com/communitiesuk/ukraine-sponsor-terraform-scripts).

* The pipeline uses the `staging` branch as the source branch to apply to both staging and production environments
* The pipeline `terraform plan`s the changes in the staging account, and the output of the plan can be checked in the output of the plan codebuild job
* The changes must be manually approved before deploying to staging
* The pipeline then `terraform apply`s the changes to staging
* Then, the pipeline `terraform plan`s the changes in the production account
* There is another manual approval step
* Then, the pipeline `terraform apply`s the changes to production

## CI Infrastructure

Changes to the above terraform pipeline and the development account is controlled by the terraform code in the `dev-ci` directory in the terraform-scripts repo. You must manually plann and apply these with terraform after assuming the `Developer` role in the development/CI AWS account.