AutoKuma is a utility that automates the creation of [Uptime Kuma](https://github.com/louislam/uptime-kuma) monitors based on Docker container labels. With AutoKuma you no longer need to create monitors manually in the Uptime Kuma UI.

## Authentication

AutoKuma logs in to Uptime Kuma with username and password (`AUTOKUMA__KUMA__USERNAME` / `AUTOKUMA__KUMA__PASSWORD`).

If MFA is enabled, provide the **MFA secret** (`AUTOKUMA__KUMA__MFA_SECRET`, the TOTP seed shown when setting up 2FA). AutoKuma generates the one-time codes itself. A single 6-digit MFA token is not suitable, as it expires after 30 seconds.

## Usage

Add labels in the format `kuma.<id>.<type>.<setting>` to your containers:

```yaml
labels:
  kuma.example.http.name: "Example"
  kuma.example.http.url: "https://example.com"
```

See the [documentation](https://autokuma.bigboot.dev/dev/autokuma/configuration/) for all options.
