<img width="2752" height="1536" alt="EDR_to_SOAR_Pipeline_Architecture" src="https://github.com/user-attachments/assets/7fffcd18-792c-432c-aa86-457f312468b5" />


# EDR: Endpoint-to-Response Detection Pipeline

A local lab for practicing the flow from Windows endpoint telemetry to SIEM detection and SOAR response. Docker Compose runs Wazuh Manager, Elasticsearch, Kibana, and Shuffle; the Windows Wazuh Agent runs separately on the endpoint.

## Architecture

```text
Windows endpoint
  Wazuh Agent
      |  Events (1514/1515)
      v
Wazuh Manager + Filebeat
      |  Wazuh alert indices (9200)
      v
Elasticsearch <----> Kibana (5601)
                         |
                         | Configured alert webhook
                         v
                    Shuffle (3001/3443/5001)
```

The Compose stack uses the `soc-lab` Docker network. Kibana detection rules, webhook connectors, and Shuffle playbooks need to be configured separately; starting the containers does not create them.

## Components

| Component | Purpose | Ports |
| --- | --- | --- |
| Wazuh Manager | Receives events from the Windows agent and produces alerts | 1514, 1515, 55000 |
| Filebeat | Forwards Wazuh alerts to Elasticsearch | Internal |
| Elasticsearch | Stores alert data | 9200 |
| Kibana | Explore alerts and configure detection rules | 5601 |
| Shuffle | Build and run SOAR workflows | 3001, 3443, 5001 |

## Prerequisites

- Docker Desktop with Docker Compose, with enough memory for Elasticsearch's configured 2 GB JVM heap and the other services.
- A Windows endpoint with the Wazuh Agent installed and network access to the machine running the Compose stack.
- A private `.env` file containing the values shown in [`.env.example`](./.env.example). Set `KIBANA_PASSWORD` to the password for Elasticsearch's `kibana_system` account, and ensure the account is configured with that same password in Elasticsearch. `KIBANA_ENCRYPTION_KEY` must be at least 32 characters.

Create `.env` from `.env.example` if you do not already have a local `.env`, then replace the placeholder values. Do not commit `.env`. The Compose file exposes service ports on the host; restrict network access before using this stack beyond an isolated local lab.

## Start the stack

From the repository directory, run in PowerShell:

```powershell
if (-not (Test-Path .\.env)) {
    Copy-Item .\.env.example .\.env
}
docker compose up -d
docker compose ps
```

Configure the Windows Wazuh Agent to use the host name or IP address of the machine running Wazuh Manager. Ensure the endpoint can reach the manager on the required Wazuh ports. After changing the agent configuration, restart its service from an elevated PowerShell prompt:

```powershell
Restart-Service WazuhSvc -Force
```

## Verify the pipeline

Check that the containers are running and that Filebeat can reach Elasticsearch:

```powershell
docker compose ps
docker exec soc-wazuh-manager filebeat test output
```

Then open Kibana at `http://localhost:5601` and check **Analytics → Discover** for recent Wazuh alerts from the endpoint. Configure detection rules under **Security → Rules**, then check **Security → Alerts** to confirm they are running.

To pass an alert to Shuffle, create a webhook connector in Kibana and add it as an action to a detection rule. The webhook URL should use the Docker service name so Kibana can reach Shuffle over the shared network:

```text
http://shuffle-backend:5001/api/v1/hooks/<WEBHOOK_ID>
```

Map the alert fields expected by the target Shuffle playbook, then test the rule and workflow.

## Troubleshooting notes

- **No endpoint events:** Confirm the agent is running, points to the correct manager host, and can reach the Wazuh ports. Inspect manager logs with `docker compose logs wazuh.manager`.
- **Filebeat cannot reach Elasticsearch:** Run `docker exec soc-wazuh-manager filebeat test output` and check the Elasticsearch URL and credentials in the active Filebeat configuration.
- **Index template mismatch:** If changing the Filebeat output index, configure a matching template name and pattern. The local [`filebeat.yml`](./filebeat.yml) is a reference copy; `docker-compose.yml` does not mount it into the Wazuh Manager container, so editing it alone does not change the running service.
- **Filebeat rejects a mounted configuration:** On Linux, Filebeat may reject configuration files writable by group or others. Windows bind mounts can appear with permissive modes; use a suitable Linux-owned volume or otherwise ensure the active configuration has acceptable permissions and no UTF-8 BOM.
- **Kibana cannot connect:** Verify Elasticsearch is healthy and the `kibana_system` password in Elasticsearch matches the value supplied to Kibana in `docker-compose.yml`.
- **Slow Elasticsearch startup:** Elasticsearch is configured with a 2 GB heap. Check available host memory and container logs if the service fails to become healthy.

## Repository layout

- [`docker-compose.yml`](./docker-compose.yml) — Elasticsearch, Kibana, Wazuh Manager, and Shuffle services.
- [`filebeat.yml`](./filebeat.yml) — Local reference Filebeat configuration; it is not mounted by Compose.
- [`detections/`](./detections/) — Detection content.
- [`docs/`](./docs/) — Project documentation.
- [`reporting/`](./reporting/) — Reporting resources.
- [`soar-playbooks/`](./soar-playbooks/) — SOAR playbooks.
- `shuffle-apps/`, `shuffle-database/`, and `shuffle-files/` — Local Shuffle data and runtime directories.
