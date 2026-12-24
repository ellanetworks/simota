# Ella SIM OTA (beta)

<p align="center">
  <img src="docs/images/logo.svg" alt="Ella SIM OTA" width="120"/>
</p>

**Ella SIM OTA** updates the SIM cards of a 4G or 5G network over the air. It sends secured commands to the cards through any SMSC over SMPP, and reports what each card answered.

## Key Features

- **Roaming list over the air**: read the USIM's operator-controlled PLMN list (EF.OPLMNwAcT), and set or clear its entries.
- **IMSI write**: replace a card's IMSI over the air, with a check of the card's current IMSI and a read-back.
- **Any SMSC**: connects to the SMSC as an SMPP 3.4 client, over TLS or not, such as [Ella SMSC](https://github.com/ellanetworks/smsc).
- **Secured commands**: SCP80 (ETSI TS 102 225) with 3DES or AES key sets imported from the card vendor's key file.
- **Proof of Receipt**: every job shows the card's answer, its status word and what it read back.
- **Easy to operate**: a single binary with an embedded database, a web UI and an HTTP API. Install with Docker or Kubernetes.

## Quick Links

- [Website](https://ellanetworks.com/)
- [Ella SMSC](https://github.com/ellanetworks/smsc)
- [Ella Core](https://github.com/ellanetworks/core)
- [Contributing](CONTRIBUTING.md)

## Tutorial: add a roaming partner to a SIM card

In this tutorial, you put a partner network at the top of a SIM card's roaming list over the air, and read the list back from the card.

You need:

- A SIM card with OTA keys, such as a sysmoISIM-SJA5, in a phone attached to your network, and the vendor's key file for it.
- An SMSC that serves your network, such as [Ella SMSC](https://github.com/ellanetworks/smsc), with an ESME account on its SMPP listener.

1. [Install](#install) Ella SIM OTA and open `http://127.0.0.1:5020`.
2. Connect it to the SMSC. On the **SMSC** page, click **Edit**. Set the host and port of the SMPP listener, TLS or not, the system ID and password of the ESME account, and the originator: the number the OTA messages come from. Click **Update**. The bind state becomes **Bound**.
3. Import the card. On the **Cards** page, click **Import**, choose the key file and the algorithm of its key sets, and click **Import**.
4. Edit the card. Set its **MSISDN**, and its **TAR**, which selects the application that reaches the USIM's files: `b00011` on a sysmoISIM-SJA5.
5. Read the roaming list. On the **Jobs** page, click **New Job**, choose the card and **Read roaming list**, and click **Create**. When the job is **Succeeded**, click it to see the list. Note what slot 1 holds: the next step replaces it.
6. Add the partner. Create a job with **Set roaming list entry**, slot `1`, the partner's MCC and MNC, and its access technologies. When the job is **Succeeded**, the card has the entry: the job shows the slot as read back from the card.
7. Read the roaming list again. The partner is in slot 1.

The phone uses the new list after it restarts.

## How-to Guides

### Install

The UI and the API have no authentication yet: restrict who can reach them.

#### From source

You need Git, Go 1.27, Node.js 24 with npm, and a C compiler.

1. Build Ella SIM OTA:

   ```shell
   git clone https://github.com/ellanetworks/simota.git
   cd simota
   npm ci --prefix ui
   npm run build --prefix ui
   go build -o simota ./cmd/simota
   ```

2. Run it:

   ```shell
   ./simota -config simota.yaml
   ```

3. Open `http://127.0.0.1:5020`. The database is `simota.db`, in the current directory.

#### Docker

1. Create the configuration file, `simota.yaml`:

   ```shell
   cat > simota.yaml <<EOF
   logging:
     level: info
   db:
     path: /data/simota.db
   api:
     address: 0.0.0.0
     port: 5020
   EOF
   ```

2. Start the container:

   ```shell
   docker run -d \
     --name simota \
     --restart unless-stopped \
     -p 127.0.0.1:5020:5020 \
     -v "$(pwd)/simota.yaml:/simota.yaml:ro" \
     -v simota-data:/data \
     ghcr.io/ellanetworks/simota:latest
   ```

3. Open `http://127.0.0.1:5020`. The database is in the `simota-data` volume.

#### Kubernetes

You need a cluster with a default StorageClass.

1. Deploy the manifests of [`k8s`](k8s) in the `ella` namespace:

   ```shell
   git clone https://github.com/ellanetworks/simota.git
   cd simota
   kubectl create namespace ella
   kubectl apply -k k8s
   kubectl -n ella rollout status statefulset/simota
   ```

2. Forward the port of the `simota` Service:

   ```shell
   kubectl -n ella port-forward service/simota 5020:5020
   ```

3. Open `http://127.0.0.1:5020`. The database is in the `data-simota-0` PersistentVolumeClaim.

The Service is a NodePort: anyone who can reach the cluster's nodes can also reach the UI and the API.

### Back up and restore

1. Stop Ella SIM OTA.
2. Back up the database:

   ```shell
   cp simota.db simota-backup.db
   ```

   Or restore it:

   ```shell
   cp simota-backup.db simota.db
   ```

3. Start Ella SIM OTA.

Store backups encrypted: they hold the cards' OTA keys. Restore the latest one: cards refuse commands with a counter they have already seen.

### Write a card's IMSI

1. Provision the new IMSI in the core first, with the card's keys and MSISDN, so that the card can attach and SMS can reach it. Keep the new IMSI's MNC as long as the old one's.
2. If the card has no IMSI on record, set it first, by editing the card.
3. Create an IMSI write for that one card, giving the IMSI it replaces: the card's IMSI on record.
4. Once the job succeeds, restart the device.

If the job ends **Unconfirmed**, retry it with the same current IMSI.

## Reference

### Configuration

```yaml
logging:
  level: info
db:
  path: simota.db
api:
  address: 127.0.0.1
  port: 5020
telemetry:
  enabled: true
  otlp_endpoint: localhost:4317
```

The UI and the API (`/api/v1`, described at `/api/v1/openapi.yaml`) have no authentication yet: restrict who can reach them.

### System requirements

| | Requirement |
|---|---|
| **Operating system** | Linux |
| **Architecture** | amd64, arm64 |
| **CPU** | 1 core |
| **Memory** | 256 MB |
| **Disk** | 1 GB |

### Observability

- **Metrics**: in the Prometheus format, at `/api/v1/metrics`.
- **Logs**: JSON, one object per line, on standard output. Set the level with `logging.level`.
- **Traces**: OpenTelemetry, exported over OTLP/gRPC without TLS, with W3C Trace Context propagation. Set `telemetry.enabled` and `telemetry.otlp_endpoint`.
- **Profiles**: in the pprof format, at `/api/v1/pprof/`. For example, `go tool pprof http://127.0.0.1:5020/api/v1/pprof/heap`.

### Jobs

| Status | Meaning |
|---|---|
| Queued | Waiting to be sent to the SMSC. |
| Sent | With the SMSC, waiting for the card's answer. |
| Succeeded | The card did it, and its answer confirms it. |
| Unconfirmed | A write the card may or may not have done: no answer came back. |
| Failed | Not done. The job tells why. |

## Explanation

### The IMSI write's safeguards

A wrong IMSI cuts the card off the network, and with it off OTA. Requiring the card's current IMSI catches a write to the wrong card, and one based on an outdated view of it. The card's IMSI on record changes only once the write is confirmed.

### When the new IMSI takes effect

The phone keeps using the old IMSI until it restarts. After the restart, a phone may still present its old registration, and a core that still holds it takes the phone for the old subscriber.

## License

Ella SIM OTA is licensed under Business Source (BUSL-1.1).

You need a [Production License](https://ellanetworks.com/pricing) to run Ella SIM OTA in production. For more information, view our [License FAQ](https://ellanetworks.com/license-faq).
