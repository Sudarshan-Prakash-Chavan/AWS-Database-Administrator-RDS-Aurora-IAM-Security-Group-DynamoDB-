# SadAWSDBA — AWS Database Incident Simulator

An interactive, browser-based AWS CloudShell simulator inspired by **SadServers**, built specifically for practicing **AWS Database Administrator (DBA)** incident response.

No backend, AWS account, or build step required—runs 100% in the browser and hosts directly on **GitHub Pages**.

## Included Scenarios

1. **RDS Connection Timeout (VPC / Security Group)** — Fix blocked PostgreSQL port `5432` ingress from the app security group.
2. **RDS Storage Full (`storage-full`)** — Scale allocated storage on a paused RDS instance with `--apply-immediately`.
3. **Aurora Read Replica Lag** — Identify a bottlenecked reader instance class and scale it up to match the writer.
4. **DynamoDB Write Throttling** — Switch a provisioned table from `5 WCU` to `PAY_PER_REQUEST` (On-Demand).
5. **IAM DB Authentication Disabled** — Enable IAM token-based database authentication on an RDS instance.
6. **Parameter Group `max_connections`** — Increase `max_connections` in a custom parameter group (`pending-reboot`).
7. **Automated Snapshot Restore** — Find the latest automated RDS snapshot and restore it to a new DB instance.

## Run Locally

Download or clone this repo and open `index.html` in any web browser.

## Host on GitHub Pages

1. Push `index.html` and `README.md` to a GitHub repository.
2. Go to **Settings → Pages**.
3. Select branch `main` and folder `/ (root)`, then click **Save**.
4. Visit `https://<your-username>.github.io/<repo-name>/`.

## Contributing

Want to add a scenario (e.g., RDS Proxy, KMS encryption, Multi-AZ failover)? Add a new object to the `SCENARIOS` array in `index.html` and open a pull request.
