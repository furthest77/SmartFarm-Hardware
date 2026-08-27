# EasyEDA API integration

This repository uses the official EasyEDA API integration path:

```text
Codex -> Node.js Bridge -> Run API Gateway -> EasyEDA Pro eda API
```

## Pinned components

- Skill: `.agents/skills/easyeda-api`
- Skill version: `1.1.27`
- Skill commit: `15f2feaf2c5d2db1c2a58cfdb37bfac31f1170a6`
- Run API Gateway: `1.0.5`

See `upstream.json` for the upstream repository URLs and immutable refs.

## Safety boundary

- Do not edit `easyeda/ValveNode/ValveNode.eprj2` as SQLite.
- The first connection test is read-only.
- Do not call `/execute` until a separate read-only API plan is reviewed.
- Do not invoke create, modify, delete, or save APIs during the initial test.

## Bridge dependencies

Dependencies are installed from the pinned Skill lockfile:

```powershell
Set-Location C:\Projects\SmartFarm-Hardware\.agents\skills\easyeda-api
npm.cmd ci --omit=dev --ignore-scripts --no-audit --no-fund
```

`node_modules/` is local-only and ignored by Git.

## Start the Bridge

Run this only after Run API Gateway 1.0.5 is installed and enabled in EasyEDA Pro:

```powershell
Set-Location C:\Projects\SmartFarm-Hardware
node .agents\skills\easyeda-api\scripts\bridge-server.mjs
```

The Bridge selects the first available localhost port in `49620-49629`.

For a background process on Windows, use:

```powershell
Start-Process -FilePath "node.exe" `
  -ArgumentList ".agents\skills\easyeda-api\scripts\bridge-server.mjs" `
  -WorkingDirectory "C:\Projects\SmartFarm-Hardware" `
  -WindowStyle Hidden
```

## Initial endpoint checks

Only these GET endpoints are permitted for the initial connection check:

```powershell
Invoke-RestMethod http://127.0.0.1:49620/health
Invoke-RestMethod http://127.0.0.1:49620/eda-windows
```

If the Bridge selected another port, replace `49620` with the detected port.

