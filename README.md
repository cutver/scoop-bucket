# Cutver Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for [Cutver](https://cutver.dev). Ships the plugin-enabled `cutver` CLI (with WebAssembly plugin runtime) and the sibling `cutver-mcp` stdio server.

## Install

```powershell
scoop bucket add cutver https://github.com/cutver/scoop-bucket
scoop install cutver
```

## Verify

```powershell
cutver --version
cutver-mcp --version
```

## Maintenance

Manifests are updated automatically on stable releases by the [`cutver/cutver`](https://github.com/cutver/cutver) release pipeline.
