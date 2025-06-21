# Docker Deployment Guide

This page will guide you through deploying the **Roblox Ranking API** using Docker on a **Linux** system. Docker provides an easy, consistent, and flexible way to run the API in a containerized environment.

---

## Prerequisites

- A Linux machine with [Docker installed](https://docs.docker.com/get-docker/)
- A properly configured `.env` file with your environment variables (see the [Setting up your `.env` file](./Creating-your-own-.env-file) wiki page)
- Basic familiarity with terminal/command line usage

---

## Step 1: Clone the Repository

Open your terminal and clone the repository:

```bash
git clone https://github.com/connorakey/roblox-ranking-api
cd roblox-ranking-api
```

## Step 2: Build the Docker Image

Build the Docker image locally by running:
```bash
docker build -t roblox-ranking-api .
```
This will create a Docker image named roblox-ranking-api using the Dockerfile included in the repo.

## Step 3: Run the Docker Container

Run the container while passing your .env file and mapping the port.

Important: Replace $PORT below with the port number defined in your .env file.

```bash
docker run --env-file .env -p $PORT:$PORT roblox-ranking-api
```
    --env-file .env tells Docker to load environment variables from your .env file

    -p $PORT:$PORT maps the container port to your host machine's port

### Step 4: Verify Deployment

If there are no error messages, your API should now be running and accessible on the port you specified.

You can test it by opening your browser or using curl:

curl http://localhost:$PORT

### Troubleshooting

    Make sure Docker is running properly on your system

    Double-check your .env file for correct values (Roblox cookie, port, MongoDB URI)

    Verify that the port you use is open and not blocked by firewalls

### Summary
```bash
git clone https://github.com/connorakey/roblox-ranking-api
cd roblox-ranking-api
docker build -t roblox-ranking-api .
docker run --env-file .env -p $PORT:$PORT roblox-ranking-api
```

You're now ready to enjoy a scalable, containerized Roblox Ranking API!
If you encounter issues or have questions, please consult the other wiki pages or open an issue on GitHub.