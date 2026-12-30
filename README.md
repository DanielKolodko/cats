# Cats DevOps Project

Cats is a Flask application that displays a random cat GIF from MySQL. Visitors can add a GIF by submitting its URL. The project demonstrates how to package the app with Docker, provision Google Kubernetes Engine (GKE) with Terraform, and deploy the app with Helm.

![Cats architecture showing the build, deployment, and monitoring components](DevOpsProjectChart.png)

## Run locally

Start Docker Desktop or Docker Engine with Compose installed. From the repository root, run the following commands.

```sh
docker compose up --build -d
docker compose ps
```

1. Open [the home page](http://localhost:5000/). An empty database displays "No GIFs available. Please add some."
2. Open [the upload form](http://localhost:5000/upload) and submit a direct link to a GIF. The app redirects you to the home page.
3. Refresh the home page a few times. Open [the metrics endpoint](http://localhost:5000/metrics) and look for `flask_app_visitor_count_total`. Each request to the home page increments the counter, including repeat visits.

If the web service restarts during the first launch, check whether MySQL has finished initializing.

```sh
docker compose logs --tail=50 db web
```

Run `docker compose down` to stop the services. The named volume keeps your data between runs.

> [!NOTE]
> [Docker Compose](docker-compose.yml) currently defines development credentials directly and publishes ports 5000 (Flask) and 3307 (MySQL). Use this setup on a trusted development machine. The [environment template](.env.example) lists planned settings. Copying it to `.env` alone does not override the hardcoded Compose values.

## Cloud deployment

[Terraform](terraform/) defines the GKE cluster and node pool. The [remote backend](terraform/backend.tf) stores Terraform state in Google Cloud Storage (GCS). The deployment workflow configures cluster access and installs two Helm releases.

| Release | Namespace | Purpose |
| --- | --- | --- |
| `catshelm` | `default` | Deploys Flask and MySQL from the [application chart](helmchart/), including persistent storage and a [ServiceMonitor](helmchart/templates/flask-serviceMonitor.yaml). |
| `kube-prometheus-stack` | `monitoring` | Installs Prometheus and Grafana using the [monitoring values](helmchart/prometheus-grafana-values.yaml). |

The application exposes Prometheus metrics at `/metrics`. To check traffic in Grafana, select the Prometheus data source and query `sum(rate(flask_app_visitor_count_total[5m]))` for the average number of home page requests per second over five minutes.

## GitHub Actions

| Workflow | Trigger | What it does |
| --- | --- | --- |
| [Continuous Integration](.github/workflows/ci.yml) | Pushes to `master`, pull requests targeting `master`, and `v*` tags | Installs Python dependencies, builds the Docker image, and attempts to publish `latest` plus a Git tag or short commit SHA to Docker Hub. |
| [Helm Chart Packaging](.github/workflows/ci-helmcharts.yaml) | `v*` tags or manual runs | Packages the application chart for upload to GCS. |
| [Continuous Deployment](.github/workflows/cd.yaml) | `v*` tags or manual runs | Runs Terraform and deploys the monitoring stack and application to GKE. |
| [Artifact Cleanup](.github/workflows/cleanup.yaml) | Daily at 00:00 UTC or manual runs | Targets Docker Hub tags and Helm packages in GCS older than 30 days. |
| [Terraform Destroy](.github/workflows/terraform-destroy.yaml) | Manual runs only | Destroys resources managed by the selected Terraform state. |

### Testing and release status

The CI test step currently prints a placeholder message. Automated tests with pytest are planned. Use the local checks above to verify the app until the test suite is in place.

> [!WARNING]
> Pull requests targeting `master` also run the Docker Hub publishing steps when credentials are available. A `v*` tag triggers CI, chart packaging, and deployment independently. Deployment does not wait for CI to finish or pass the new image tag to Helm. Verify the image in [the chart values](helmchart/values.yaml) before deploying.

### Before running cloud workflows

- Review the project, cluster, region, bucket names, and Docker Hub repository in the workflows and Terraform configuration. Provision the GCS backend bucket before initializing Terraform.
- Configure the required GitHub Actions secrets, including `GCP_SA_KEY`, `DOCKERHUB_USERNAME`, and `DOCKERHUB_TOKEN`. Keep credentials out of version control.
- Confirm the target project and Terraform state before deploying or destroying infrastructure. Cloud resources can incur charges.
