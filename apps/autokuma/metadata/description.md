AutoKuma is a utility that automates the creation of [Uptime Kuma](https://github.com/louislam/uptime-kuma) monitors based on Docker container labels. With AutoKuma you no longer need to create monitors manually in the Uptime Kuma UI.

## Authentication

This app authenticates **exclusively with a JWT token** (`AUTOKUMA__KUMA__AUTH_TOKEN`). Username, password and MFA settings are not used.

## Usage

Add labels in the format `kuma.<id>.<type>.<setting>` to your containers:

```yaml
labels:
  kuma.example.http.name: "Example"
  kuma.example.http.url: "https://example.com"
```

See the [documentation](https://autokuma.bigboot.dev/dev/autokuma/configuration/) for all options.
