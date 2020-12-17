## SMS++ GitLab CI/CD guide

Simply put, [GitLab CI/CD] is a system that does stuff automatically when triggered, for example, by new commits.
Across the SMS++ projects we use it to check if the code compiles, installs and works properly when new commits are pushed.

In each repository that supports CI/CD there is a `.gitlab-ci.yml` file. Some of them have also a `Dockerfile`.

[GitLab CI/CD]: https://docs.gitlab.com/ee/ci/README.html

### The CI/CD pipeline

The `.gitlab-ci.yml` file describes a *pipeline* of *jobs*.
A job is usually a sequence of shell commands.
Each job belongs to a *stage*, a stage may contain one or more jobs.
Common stages in the SMS++ projects are *build*, *test* and *deploy*.

When the pipeline is triggered, the jobs are executed in the sequence defined by the stages.
A job is executed if the jobs in the preceding stages terminate with success.
Jobs belonging to the same stage can be executed in parallel.

Each job runs in its own environment defined by an image.
Data can be passed from a job to another through *caches* and *artifacts*.

For further details, see the [`.gitlab-ci.yml` full reference](https://docs.gitlab.com/ee/ci/yaml/README.html).

### The Docker image

A Docker *container* is a running virtual environment based on an image. A `Dockerfile` is a sequence of commands that describes how to build a Docker image (See the [Dockerfile reference]).

For each CI/CD job, its executor (*runner*) fetches a Docker image, launches a container and runs the job in it.
By default, runners can fetch images from the [Docker Hub], but in the SMS++ projects we usually provide our own custom images.

Our own custom images contain all the packages needed to configure and build the SMS++ modules.
By using them the runner saves time when preparing the environment for the jobs.
For modules that use CPLEX, this is the only viable option as there is no way to automatically fetch that dependency.

The Dockerfile of each project contains the instructions for building the image to be used by its pipeline. The image must be built (manually or via CI/CD) and then uploaded on the repository's *container registry*.
The pipeline will fetch it from there.

> **Note:** The images are not meant to be publicly available.
> This is particularly true for those that contain proprietary software like CPLEX. We can, however, distribute the Dockerfiles.


[Dockerfile reference]: https://docs.docker.com/engine/reference/builder/
[Docker Hub]: https://hub.docker.com/