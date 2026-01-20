# Separating Build and Deployment Pipelines

**Note: This task builds upon Task 1 (deployment job). If you haven't completed that task yet, it's better to start with it.**

So far, we have kept the build and deployment jobs in a single pipeline. This has the advantage of easily downloading the correct artifacts (the deployment job automatically downloads the artifact from the current pipeline). However, it can also be split into separate pipelines.

## Triggers

A pipeline is typically executed automatically through a *trigger*. So far, we have set the trigger to start the pipeline automatically on a commit to the `main` branch:

```yaml
# The *trigger* specifies what causes this pipeline to run automatically. In this case: a commit to the *main* branch
trigger:
- main
```

For a Continuous Integration pipeline, it is desirable to trigger on commits to your version control. But for a Continuous Delivery pipeline, you would prefer to trigger it when a build (and thus an artifact) is ready.

You can solve this as follows:

```yaml
# Disable the regular (Git) trigger:
trigger: none
# Instead, link the pipeline to a *resource*:
resources:
  pipelines:
  - pipeline: my-ci-pipeline # Choose a suitable identifier. If you want to reference the (CI) pipeline within this (CD) pipeline, use this name.
    source: Exact-Name-Of-The-CI-Pipeline # This must exactly match the name of the (CI) pipeline that you want to trigger this (CD) pipeline!
    trigger: true
```

## Task

* Split your build and deployment pipelines into two separate files.
  * Note: give your build pipeline a recognizable name. You will need to refer to it in the `source:` attribute!
  * Ensure that the trigger in the deployment pipeline is correctly configured.
* Bonus: Can you also trigger a pipeline that is in a different project?