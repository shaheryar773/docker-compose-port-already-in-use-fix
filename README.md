# Docker Compose Port Already in Use: Quick Fixes

Running `docker compose up` but getting a `bind: address already in use` error?

This usually means another Docker container or local application is already using the host port required by your service.

Commonly affected ports include `3000`, `5432`, and `8080`.

## 1. Check Running Containers

List active containers and their port mappings:

```bash
docker ps
```

Look for another container using the same host port.

## 2. Identify the Process Using the Port

On Linux or macOS:

```bash
sudo lsof -i :3000
```

On Windows PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 3000
```

Check the process before stopping it.

## 3. Change the Host Port

If another application needs port 3000, update your Compose configuration:

```yaml
ports:
  - "3001:3000"
```

This maps host port 3001 to container port 3000.

## 4. Restart Your Compose Stack

After checking the conflicting service and updating the configuration, try:

```bash
docker compose up -d
docker compose ps
```

## More Troubleshooting Help

Port conflicts can also affect database containers and backend applications.

- [Fix Docker Compose Port Already in Use: Complete Guide](https://biztechpulsehub.com/docker-compose-port-already-in-use/)
- [Troubleshoot PostgreSQL Connection Refused Errors](https://biztechpulsehub.com/postgresql-connection-refused-fix/)

Visit BizTechPulseHub for additional troubleshooting methods, platform-specific solutions, and detailed configuration examples.

**Note:** Always verify which process owns a port before stopping containers or system services.
