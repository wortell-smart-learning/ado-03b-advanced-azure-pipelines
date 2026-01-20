# Templating

When developing pipelines in a project for a longer period, you often encounter repetitions of YAML sections:

* The way you release a database (or other data product).
* The step-by-step plans for executing pre- and post-deployment scripts for a firewall.
* Different projects executing the same step-by-step plans (but with different source code).

One way to address this is through YAML *templates*. Below are two examples of templating with YAML:

## Example

First, let's consider a (relatively) simple build pipeline:

```yaml
- stage: BuildStage

  jobs:
  - job: BuildJob
    pool:
      name: Azure Pipelines
      vmImage: windows-latest

    variables:
      BuildConfiguration: 'Release'

    steps:
    - task: VSBuild@1
      displayName: 'Build Data Warehouse'
      inputs:
        solution: 'src/AdventureWorksDW/AdventureWorksDW.sqlproj'
        configuration: '$(BuildConfiguration)'
    - task: CopyFiles@2
      displayName: 'Copy Files to: $(Build.ArtifactStagingDirectory)'
      inputs:
        SourceFolder: '$(Build.SourcesDirectory)'
        Contents: '**/bin/$(BuildConfiguration)/**/*.dacpac'
        TargetFolder: '$(Build.ArtifactStagingDirectory)'
        flattenFolders: true
    - task: PublishPipelineArtifact@1
      inputs:
        targetPath: '$(Build.ArtifactStagingDirectory)'
        artifact: 'SQLDW'
        publishLocation: 'pipeline'
```

If we want to capture the last two steps in a template, the template would look like this:

```yaml
steps:
- task: CopyFiles@2
    displayName: 'Copy Files to: $(Build.ArtifactStagingDirectory)'
    inputs:
    SourceFolder: '$(Build.SourcesDirectory)'
    Contents: '**/bin/$(BuildConfiguration)/**/*.dacpac'
    TargetFolder: '$(Build.ArtifactStagingDirectory)'
    flattenFolders: true
- task: PublishPipelineArtifact@1
    inputs:
    targetPath: '$(Build.ArtifactStagingDirectory)'
    artifact: 'SQLDW'
    publishLocation: 'pipeline'
```

We can now add this *template* wherever we want. If we name the template file `steps-template.yml`, the original pipeline can include it as follows:

```yaml
- stage: BuildStage

  jobs:
  - job: BuildJob
    pool:
      name: Azure Pipelines
      vmImage: windows-latest

    variables:
      BuildConfiguration: 'Release'

    steps:
    - task: VSBuild@1
      displayName: 'Build Data Warehouse'
      inputs:
        solution: 'src/AdventureWorksDW/AdventureWorksDW.sqlproj'
        configuration: '$(BuildConfiguration)'
    
    - template: 'steps-template.yml'
```

## Task

Above, you saw how to capture multiple *steps* in a template. Now, we're going to capture an entire *job* in a release template.

Do this step by step, testing your pipeline after each modification!

* Start with the outcome of the exploration of deployment jobs.
  * If you haven't done that, use `src/pipeline-yaml/start-pipeline.yml` as a basis.
* Turn the first release job into a template [see also jobs.template definition - Microsoft Docs](https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/jobs-template?view=azure-pipelines).
* Parameterize the following properties:
  * Job name
  * Database server
  * Database name
  * SQL username
  * SQL password
  * Service connection name (`Subscription`)


  * (If using a deployment job: the `environment`)
* Use this template for the second release job as well.
* Try applying this at the stage level.

Solutions at the job level can be found under `pipeline-yaml/solutions/02-yaml-templates`.

## Other Applications

In addition to smart code reuse, there are various other applications:

* Building on top of an existing template (using the `extends` functionality).
* Configuring your DevOps environments in such a way that an environment (e.g., Production) can only be accessed from one of the prescribed templates.
  * This gives administrators control over what happens in an environment.
  * However, by using templates intelligently, developers remain flexible in applying different build or release steps.

The Microsoft documentation covers several of these scenarios on the following page: [https://docs.microsoft.com/en-us/azure/devops/pipelines/process/templates?view=azure-devops](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/templates?view=azure-devops).

