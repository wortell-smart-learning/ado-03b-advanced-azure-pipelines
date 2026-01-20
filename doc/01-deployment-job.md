# Deployment jobs

When performing a deployment, there are often specific requirements that are stricter than simply setting up artifacts:

* Not every pipeline can access every environment.
* Only code that has been integrated into the `main` branch can be deployed to production.
* Login credentials are needed, preferably retrieved directly from Azure KeyVault.
* Before deploying to a specific environment, a second person or administrator must give approval.

These functionalities are available within Azure DevOps in the form of *deployment jobs*.

## Example

In a deployment job, two important things are different from a normal job:

1. An *environment* is linked. In classical terms, think of "test," "acceptance," "production."
   * Conditions and approvals can be linked to an environment.
   * There are also options to directly link Azure resources (such as VMs) to an environment. However, these options are not available for Data Engineering solutions.
2. A deployment *strategy* must be specified.
   * The simplest strategy is `runOnce`.
   * Other examples of strategies are not very relevant for Data Engineering solutions. (If you're curious, check out [rolling releases](https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/jobs-deployment-strategy-rolling?view=azure-pipelines) and [canary deployment](https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/jobs-deployment-strategy-canary?view=azure-pipelines))

Below are the first lines of a simple release pipeline:

```yaml
- stage: DeployToTestStage
  jobs:
  - job: DeployToTest
    pool:
      vmImage: windows-latest
    steps:
    - task (...)
```

In a *deployment* pipeline, it would look like this:

```yaml
- stage: DeployToTestStage
  jobs:
  # Note: no *job* but *deployment*
  - deployment: DeployToTest
    pool:
      vmImage: windows-latest
    environment: dev # New!
    # Here, there is some additional (code) overhead:
    strategy:
      runOnce:
        deploy:
          # .. and we happily continue (three levels of indentation deeper):
          steps:
          - task (...)
```

## Task

Create a new pipeline based on *deployments*.

* Start with `src/pipeline-yaml/start-pipeline.yml` as a basis.
* Modify the two release jobs into "real" deployment jobs, each with different *environments*.
* See if you can set up a manual approval for the second deployment (to test).

## Bonus

The "Download Pipeline Artifact" step is not necessary for a deployment. Try to find out:

* What happens when you remove this step?
* Is it possible to prevent the artifacts from being downloaded altogether?

It may be helpful to take a good look at the [YAML schema reference for Azure Pipelines](https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/?view=azure-pipelines).