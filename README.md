# Jenkins Nginx Docker Deployment

This practical deploys a personalized Nginx website using a Jenkins Declarative Pipeline and Docker Hub.

## Website details
- Name: Deepti
- Section: CA
- Docker Hub image: `deeptibaghel04/jenkins-nginx-demo:latest`
- Host port: `8082` (container port `80`)

## Repository files
- `index.html` - personalized website
- `Dockerfile` - builds the Nginx image
- `Jenkinsfile` - checkout, build, Docker Hub push and deployment pipeline

## Jenkins prerequisites
1. Jenkins agent must have Docker Engine and Docker CLI installed.
2. The Jenkins agent user must be allowed to run Docker commands.
3. Install/configure the Jenkins Credentials entry:
   - Kind: Username with password
   - ID: `dockerhub-creds`
   - Username: `deeptibaghel04`
   - Password: Docker Hub access token (recommended), not your account password.

## Create Jenkins Pipeline job
1. Create a new Pipeline job.
2. Select **Pipeline script from SCM**.
3. SCM: **Git**.
4. Repository URL: `https://github.com/DeeptiBaghel-hub/jenkins-nginx-demo.git`
5. Credentials: none (public repository).
6. Branch specifier: `*/main`.
7. Script path: `Jenkinsfile`.
8. Save and click **Build Now**.

The Jenkinsfile polls SCM every two minutes. A webhook can also be configured instead if preferred.

## Verify deployment
On the same machine as the Docker host, run:

```bash
curl http://localhost:8082
docker ps
```

Open `http://localhost:8082` in a browser that can reach the Docker host.

**Note:** Port 8082 must be available, and the Jenkins agent must be able to bind that port. If Jenkins runs in a container, Docker socket/host networking and port reachability need to be configured appropriately.
