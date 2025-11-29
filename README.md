# Atalaia 🔭

**Atalaia** (Portuguese for *Watchtower* or *Sentinel*) is a Kubernetes-based backend infrastructure designed to observe and monitor edge computing devices in the field.

It leverages **GKE Autopilot** to orchestrate an observability stack, acting as the central fortress collecting telemetry from remote boards running custom Go/C++ collectors.

##   Architecture

The system follows a push-model architecture suitable for devices behind NAT or unstable networks:

1.  **The Edge:** Beagly-AI devices run a custom Go agent that pulls metrics from `node-exporter`.
2.  **The Bridge:** Devices push these metrics via HTTPS to the **Pushgateway** running in this cluster.
3.  **The Core:** **Prometheus** scrapes the Pushgateway to ingest data into TSDB.
4.  **The View:** **Grafana** visualizes the health and status of the "pack."

##   Project Structure

```bash
atalaia/
├── k8s/                # Kubernetes Manifests (YAML)
│   ├── 01-storage.yaml       # PVC definitions
│   ├── 02-configmap.yaml     # Prometheus & Nginx configs
│   ├── 03-stack.yaml         # Deployments (Prom/Graf/Pushgateway)
│   ├── 04-services.yaml      # Internal networking
│   └── 05-ingress.yaml       # External Ingress controllers
├── scripts/            # Automation scripts
│   └── setup-gke.sh          # Bootstraps the GKE Autopilot cluster
└── README.md
```

##   Getting Started

### Prerequisites

*   Google Cloud CLI (`gcloud`)
*   Kubernetes CLI (`kubectl`)
*   A Google Cloud Project with Billing enabled

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/aviler/atalaia.git
    cd atalaia
    ```

2.  **Bootstrap the Cluster:**
    Edit `scripts/setup-gke.sh` to add your Project ID, then run:
    ```bash
    ./scripts/setup-gke.sh
    ```

3.  **Deploy the Stack:**
    ```bash
    kubectl apply -f k8s/
    ```

##   License

This project is licensed under the **PolyForm Noncommercial License 1.0.0**.

You are free to use, modify, and distribute this software for personal or non-commercial purposes. **Commercial use (using this software for business purposes or to generate revenue) is strictly prohibited without a separate commercial license.**

Please contact the author for commercial inquiries.
