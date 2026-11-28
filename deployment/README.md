# Deployment Guide: Learning Japanese App

These are step-by-step instructions of how I deployed the app using Docker Compose and exposed it to the web securely with a Cloudflare Tunnel. 

I first deployed it to an AWS EC2 instance (**Option A**) and later moved it to my own home server (**Option B**). Both options share the same Cloudflare and launch steps (Steps 3 and 4).

## About

This directory contains modified configuration files specifically for deployment. The original files in the project's root and `/backend` directories are intended for local development.

-   **`docker-compose.yml`**: This version includes the `cloudflare` service, reads the tunnel token from a `.env` file in the project root (`CLOUDFLARE_TUNNEL_TOKEN`), only publishes the frontend port on `127.0.0.1` (database and backend are only reachable inside the Docker network), sets `restart: unless-stopped` on every service, and uses a `command` for the backend to ensure it waits for the database.
-   **`Dockerfile`**: This is a modified version of the backend Dockerfile that installs necessary tools for the wait script.
-   **`wait-for-postgres.sh`**: A new script that pauses the backend container's startup until the database container is ready to accept connections.

When deploying, you will use the files from this `deployment` folder instead of the originals.


## Prerequisites

- A server to run Docker, either an AWS account (**Option A**) or your own Linux machine with SSH access (**Option B**).
- A Cloudflare account.
- A domain name of your own, with its nameservers pointing to Cloudflare (see Step 3).
- Git installed on your local machine.
- Terminal with SSH capabilities.

## Option A, Step 1: AWS EC2 Instance Setup

First, I created a virtual machine on AWS to host the application.

1.  **Launch EC2 Instance**:
    - Sign in to AWS Management Console and navigate to the EC2 service.
    - Click "Launch instance".
    - **Name**: A recognizable name (e.g., `my-app-server`).
    - **Application and OS Images (AMI)**: Select the image of your preference. I selected **Amazon Linux**, an example version is `al2023-ami-2023.9.20251105.0-kernel-6.1-x86_64`.
    - **Instance type**: I selected `t2.micro` (eligible for the AWS Free Tier).

2.  **Create Key Pair**:
    - In the "Key pair (login)" section, create a new key pair.
    - Give it a name (e.g., `my-app-key`) and download the `.pem` file.
    - **Important**: Store securely, as it's the way to access the instance.

3.  **Configure Network Security Group**:
    - In "Network settings", click "Edit".
    - Configure the **Inbound security groups rules** to allow traffic on the following ports:

        | Type  | Protocol | Port Range | Source      | Description                  |
        | :---- | :------- | :--------- | :---------- | :--------------------------- |
        | SSH   | TCP      | 22         | `0.0.0.0/0` | For SSH access to the server |
        | HTTP  | TCP      | 80         | `0.0.0.0/0` | For standard web traffic     |
        | HTTPS | TCP      | 443        | `0.0.0.0/0` | For secure web traffic       |


4.  **Launch the Instance**:
    - Review the settings and click "Launch instance".

## Option A, Step 2: Connect and Prepare the Instance

1.  **Connect via SSH**:
    - Find the **Public IPv4 address** of the instance in the EC2 dashboard.
    - In your terminal and use the following command, replacing the placeholders with your key pair path and instance IP.
        ```bash
        ssh -i /path/to/your-key-pair.pem ec2-user@your_public_ip_address
        ```

2.  **Install Dependencies**:
    - Once connected, run the following commands to update the server and install Docker.
        ```bash
        # Update all packages
        sudo dnf update -y
    
        # Install Docker
        sudo dnf install docker -y
    
        # Start the Docker service
        sudo systemctl start docker
    
        # Add the ec2-user to the 'docker' group to run docker commands without sudo
        sudo usermod -aG docker ec2-user
    
        # Log out and log back in for the group change to take effect
        exit
        ```
    - After exiting, **reconnect using the same `ssh` command**.

3.  **Clone the Project**:
    - Install Git and clone the repository.
        ```bash
        sudo dnf install git -y
        git clone https://github.com/csierr/learn-japanese-app.git
        cd learn-japanese-app
        ```

## Option B: Self-Hosted Server

If you already have a Linux server (for example, a home server), you can skip Steps 1 and 2 above. You don't need to open any ports on your router, the Cloudflare Tunnel connects outbound.

1.  **Connect to the server**:
    ```bash
    ssh your_user@your_server_address
    ```

2.  **Check the requirements**: you need `git`, Docker and Docker Compose.
    ```bash
    git --version
    docker --version
    docker compose version
    docker ps
    ```
    If `docker ps` returns `permission denied`, an administrator has to add your user to the `docker` group (`sudo usermod -aG docker your_user`) and you need to log out and back in.

3.  **Make sure Docker starts on boot** (the containers use `restart: unless-stopped`, so they come back automatically):
    ```bash
    systemctl is-enabled docker
    ```
    It should say `enabled`. Otherwise, run `sudo systemctl enable docker`.

4.  **Clone the project**:
    ```bash
    git clone https://github.com/csierr/learn-japanese-app.git
    cd learn-japanese-app
    ```

5.  **Use the deployment files** instead of the development ones:
    ```bash
    cp deployment/docker-compose.yml ./docker-compose.yml
    cp deployment/Dockerfile ./backend/Dockerfile
    cp deployment/wait-for-postgres.sh ./backend/wait-for-postgres.sh
    chmod +x backend/wait-for-postgres.sh
    ```

Then continue with Step 3.

## Step 3: Cloudflare Tunnel Configuration

I used a Cloudflare Tunnel to expose the application to the internet through a custom domain without opening extra ports.

1.  **Create a Tunnel in Cloudflare**:
    - In the Cloudflare dashboard, go to **Networking > Tunnels** (in older dashboards **Zero Trust > Access > Tunnels**).
    - Click **"Create a tunnel"**. Choose `Cloudflared` as the connector type.
    - Give your tunnel a name (e.g., `my-app-tunnel`) and save it.

2.  **Get Your Tunnel Token**:
    - On the next screen, Cloudflare will provide a command to run the connector. This command contains a unique tunnel token. It will look something like this:
      `cloudflare/cloudflared:latest tunnel --no-autoupdate run --token <YOUR_TOKEN_HERE>`
    - **Copy only the token part**. It's a long string of random characters.

3.  **Save the token in a `.env` file**:
    - On your server, in the project root, create a `.env` file with a single line (no quotes/spaces):
        ```bash
        nano .env
        CLOUDFLARE_TUNNEL_TOKEN=your_token_here
        ```
    - Restrict its permissions and make sure it is ignored by git:
        ```bash
        chmod 600 .env
        grep -n "env" .gitignore
        ```
    - The `cloudflare` service in `docker-compose.yml` reads it automatically through `${CLOUDFLARE_TUNNEL_TOKEN}`. **Of course don't commit the token!**

4.  **Route Traffic to Your App**:
    - Back in the Cloudflare dashboard, proceed to the next step ("Route traffic").
    - Create a **Published application route** (called "Public Hostname" in older dashboards).
      - **Subdomain**: Enter the name you want (e.g., `my-app`).
      - **Domain**: Select your domain (e.g., `mydomain.com`).
      - **Service Type**: `HTTP`
      - **Service URL**: `frontend-jap-app:80` (Name must match the `container_name` of the frontend service in `docker-compose.yml`).
    - Save the hostname. The app will now be accessible at `my-app.mydomain.com`.
  
5.  **Make sure your domain uses Cloudflare's nameservers**
    - Add your domain to Cloudflare (**Add a domain**, Free plan). Cloudflare will show you two nameservers.
    - Set those nameservers at your domain registrar. It can take from a few minutes to a few hours to propagate.
    - Check that a `CNAME` record exists in the Cloudflare DNS settings, `name = your subdomain`, `target = <TUNNEL_ID>.cfargotunnel.com`, **Proxied**. It is normally created automatically when you save the route, if it isn't just create it by hand. The Tunnel ID is shown in the tunnel's details page.

## Step 4: Final Setup and Launch

1.  **Create Environment Files**:
    - Create `backend/.env` with the specific configurations (DeepL API key and database credentials, see the main README for the required keys). Use a strong random password for Postgres, and make sure the password is identical in `POSTGRES_PASSWORD` and `DATABASE_URL`.
        ```bash
        nano backend/.env
        chmod 600 backend/.env
        ```
    - If your frontend needs one, create `frontend/.env` too.

2.  **Build and Run the Application**:
    - From the project's root directory on tthe EC2 instance, run the following commands:
        ```bash
        # Build the images based on the Dockerfiles
        # and start all services in detached mode
        docker compose up -d --build
        ```

3.  **Verify the Deployment**:
    - Check that all containers are running correctly.
        ```bash
        docker ps
        ```
    - You should see four containers running, `backend-jap-app`, `frontend-jap-app`, `cloudflare-jap-app` and the database (named `<project-folder>-db-1`, e.g. `learn-japanese-app-db-1`).
    - Check the tunnel is connected, `docker compose logs --tail=30 cloudflare` should show `Registered tunnel connection` and the tunnel should be **Healthy** in Cloudflare.
    - Check the frontend locally, `curl -I http://127.0.0.1:8080` should return `200 OK`.

You can now access the application by visiting the public hostname you configured in Cloudflare (e.g., `https://my-app.mydomain.com`).

## Troubleshooting

-   **`npm install` fails on `onnxruntime-node` (404/`nvcc not found`)**. The frontend `Dockerfile` already runs `npm install --onnxruntime-node-install-cuda=skip`, which skips the CUDA binary download that doesn't exist for CPU-only servers.
-   **"Server not found"/DNS errors in the browser**. The domain isn't resolving yet. Check that the domain is active and uses Cloudflare's nameservers (`dig NS yourdomain.com +short @1.1.1.1`).
-   **Cloudflare Error 1016 (Origin DNS error)**. The `CNAME` for your subdomain is wrong or missing. It must point to `<TUNNEL_ID>.cfargotunnel.com` and be proxied. You can delete it and re-save the published route to recreate it.
-   **Backend logs show `Postgres is unavailable - sleeping`**. This is normal for a few seconds while the database starts.

## App in action!

![alt text](image.png)
