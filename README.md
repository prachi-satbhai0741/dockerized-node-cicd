# Dockerized Node.js CI/CD

A small Node.js app that Jenkins builds into a Docker image, pushes to Docker Hub and runs as a container.

**Flow:** code → GitHub → Jenkins → Docker image → Docker Hub → container

## Files

- `index.js`: the web app. It replies with a message on port 3000.
- `package.json`: app name, dependencies (Express) and the `start` script.
- `Dockerfile`: instructions to build the image.
- `.dockerignore`: files Docker should skip, such as `node_modules`.
- `Jenkinsfile`: the pipeline stages.

## Dockerfile, line by line

- `FROM node:24`: start from an image that already has Node.js.
- `WORKDIR /app`: work inside `/app` in the image.
- `COPY package*.json ./`: copy the package files first.
- `RUN npm install`: install dependencies while building. Docker reuses this step if the package files haven't changed.
- `COPY . .`: copy the rest of the code.
- `EXPOSE 3000`: documents the app's port. It does not publish it.
- `CMD ["npm", "start"]`: runs when the container starts.

## Run it yourself

```bash
docker build -t nodejs-app .
docker run -d --name nodejs-app -p 3000:3000 nodejs-app
curl localhost:3000
```

`-d` runs in the background. `-p 3000:3000` maps your machine's port to the container's port.

## Useful commands

```bash
docker ps                  # running containers
docker logs nodejs-app     # app output and errors
docker rm -f nodejs-app    # stop and remove the container
```

## Jenkins pipeline

1. **Checkout:** get the code from GitHub.
2. **Build:** create the Docker image.
3. **Push:** log in with the `dockerhub-creds` credential and upload the image.
4. **Deploy:** remove the old container and run the new one.

