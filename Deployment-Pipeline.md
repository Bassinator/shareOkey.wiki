1. Setup Development Environment.
This will be done by an eclipse Che Factory on codenvy.io. Just one click and you will have an IDE with a working development runtime as well es the project checked out. Shared development of the Development Environment itself is out of scope at this point in time. May be done as described here [beware of docker-in-docker](https://jpetazzo.github.io/2015/09/03/do-not-use-docker-in-docker-for-ci/). But I think this is not possible on codenvy SAAS. Perhaps in the future with che on AWS?
-> RESULT: IDE, DEVENV, PROJECTS. Ready for local development and unit testing.
2. Artefact Repository:
I use a hosted Nexus Repo. So this needed to be setup manually. See [OSSRH Guide](http://central.sonatype.org/pages/ossrh-guide.html). This does not follow the IAC Principle and a second account is needed. But for the beginning this is better than setup a repo on AWS and pay for the EC2 instance.
