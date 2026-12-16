# JKN

A minimal static website served by NGINX in Docker. The root `Jenkinsfile` checks out this repository, builds the image, and pushes versioned and `latest` tags to Docker Hub.

## Run locally

```powershell
docker build -t jkn-web .
docker run --rm -p 8080:80 jkn-web
```

Open <http://localhost:8080>.

## Jenkins setup

1. Configure a Pipeline job to use this GitHub repository and the `Jenkinsfile` at the repository root.
2. Ensure the Jenkins agent has Docker installed and can run Docker commands.
3. Configure the Jenkins **Username with password** credential with ID `dockerhub-credentials`. Use your Docker Hub username and an access token as the password.
4. The default `DOCKERHUB_REPO` is `rakshith2886/jkn`; change it when building if you want to publish to another image repository.

The pipeline pushes the build number tag and `latest`. Do not put Docker Hub credentials in this repository.
