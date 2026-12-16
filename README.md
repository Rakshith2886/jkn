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
3. Add a Jenkins **Username with password** credential with ID `dockerhub-creds`. Use your Docker Hub username and an access token as the password.
4. Run the job with `DOCKERHUB_REPO` set to the full image name, such as `username/jkn`.

The pipeline pushes the build number tag and `latest`. Do not put Docker Hub credentials in this repository.
