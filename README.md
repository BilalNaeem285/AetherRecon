# AetherRecon: Automated Cyber Reconnaissance & Attack-Surface Mapping

AetherRecon is an enterprise-grade asset discovery platform designed to automate multi-stream offensive security workflows. Built with a decoupled microservices architecture, the system aggregates passive and active threat intelligence into a high-fidelity visual dashboard.

---

## Backend

The backend is built using **FastAPI (Python)** and acts as an asynchronous orchestration engine. The application follows an object-oriented design where every security tool inherits from a standardized blueprint (`base_tool.py`) and executes concurrently without blocking the server pipeline.

### Core Scanning Suite

* **amass:** A heavyweight intelligence tool used for deep passive DNS enumeration, asset scraping, and mapping out an organization's broad infrastructure footprint.
* **subfinder:** A fast, passive subdomain discovery utility that queries multiple public data sources to map out target subdomains rapidly.
* **assetfinder:** A streamlined tool that hunts down subdomains and related assets by tracking down public data linkages associated with the main domain.
* **httpx:** A highly versatile, multi-purpose HTTP toolkit used to probe the discovered subdomains, check which hosts are alive, and gather status codes.
* **httprobe:** A lightweight, rapid execution utility specifically engineered to test huge lists of subdomains for working HTTP and HTTPS servers.
* **whatweb:** The tech-stack detective of the backend; it profiles live targets to identify underlying frameworks, CMS platforms, plugins, and web server signatures.
* **waybackurls:** Queries the historical internet archive indexes to pull down every URL, parameter, and endpoint ever crawled for the target over time.
* **gau (GetAllUrls):** Works alongside `waybackurls`, pulling historical URLs and parameters from multiple public indexing engines to reveal hidden application pathways.
* **dirsearch:** An active directory brute-forcing scanner used to look for hidden paths, administrative panels, and exposed backup or configuration files on web servers.
* **cloudenum:** A targeted cloud reconnaissance utility that searches for publicly exposed storage buckets across AWS S3, Google Cloud Storage, and Azure containers matching the target's namespace.
* **nmap:** The industry standard for network auditing, used by the backend to actively scan target IP addresses, discover open TCP ports, and check for exposed services.

### Multistage Containerization

The entire backend engine is wrapped in an optimized `Dockerfile` built on `python:3.12-bookworm`. The image natively compiles **Go (Golang)** inside the container to handle binary security tools, while symlinking Git-cloned Python modules directly into global system paths (`/usr/local/bin/`) for seamless execution.

---

## Frontend

The client interface is engineered as a detached web application using **Next.js**, prioritizing data rendering performance and user experience.

* **UI/UX & Animations:** Crafted using **Tailwind CSS** for responsive, modern styling. The interface integrates high-end interactive animations driven by the **GSAP (GreenSock Animation Platform)** engine to deliver a fluid, luxury user experience.
* **Data Ingestion:** Operates on an environmental variable framework. It accepts backend connectivity parameters cleanly at build time, completely separating the user interface layer from the data-processing server.

---

## Deployment

The infrastructure lifecycle is managed via GitOps automation utilizing **Terraform** and **GitHub Actions** pipelines, targeting a serverless container cluster on **AWS ECS Fargate**.

* **Two-Phase Progressive Rollout:** To prevent the dependency loop where AWS ECS crashes because its container image doesn't exist yet, Phase 1 deploys foundational networking—the **VPC**, **Application Load Balancer (ALB)**, and **Amazon ECR** registries. Phase 2 compiles, version-tags via Git short-SHAs, and pushes the Docker images before running the final converging infrastructure update.
* **The API Injection Fix:** The pipeline grabs the newly created ALB DNS entry and dynamically passes it as a build argument (`--build-arg NEXT_PUBLIC_API_URL="$ALB_DNS/api"`) while compiling the Next.js container, permanently resolving cross-origin browser communication bugs.
* **Path-Based Routing:** An AWS ALB acts as the primary gateway, splitting incoming traffic at the edge: base traffic (`/`) routes directly to the UI container, while API traffic (`/api`) bypasses the frontend and maps straight to the FastAPI server.
* **Automated Workflows:** Features 4 distinct lifecycle pipelines:
    1.  **01-Bootstrap:** Provisions encrypted remote S3 state storage via passwordless AWS OIDC.
    2.  **02-CI:** Runs code syntax checks and dry-run container builds.
    3.  **03-Deploy:** Handles the progressive live production rollout.
    4.  **04-Destroy:** A secure manual gate that purges S3 data, wipes ECR containers, and collapses infrastructure to eliminate cloud costs instantly.
