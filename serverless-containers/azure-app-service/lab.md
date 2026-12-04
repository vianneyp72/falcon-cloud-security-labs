# Falcon Sensor on Azure App Service (Containers) — Image-Embedded (falconutil patch-image)

Embed the CrowdStrike Falcon Container Sensor into your application image with `falconutil patch-image`, push it to Azure Container Registry (ACR), and run it on a Linux Azure App Service web app that pulls with a managed identity.

> **Prerequisites:**
>
> - Azure subscription with the `az` CLI <span data-tip="Run az login to sign in, then az account show to confirm the subscription.">logged in</span>
> - Docker engine and a bash shell with `curl` <span data-tip="Docker must be running: docker info should print server details, not an error. You authenticate to ACR with az acr login. The sensor pull script and the checks need bash and curl.">running</span>
> - Web app <span data-tip="The sensor sends telemetry to CrowdStrike over TLS 443. A web app that routes all traffic through a virtual network with a firewall or NAT that blocks this starts fine but never registers a sensor.">can reach the Falcon cloud</span> on 443
> - Azure permissions to assign roles and configure web apps
>
>   <details>
>   <summary>Show required permissions</summary>
>
>   Owner, or assign these roles:
>
>   - `Contributor`
>   - `Role Based Access Control Administrator`
>
>   </details>
>
> - CrowdStrike Falcon API credentials (Client ID + Secret)
>   - <span data-tip="Needed to copy the sensor image from the CrowdStrike registry into your ACR.">Scopes to pull images</span>:
>     - **Sensor Download** (Read)
>     - **Falcon Images Download** (Read)
> - CrowdStrike <span data-tip="Use the full Customer ID including the checksum suffix. The credentials tip below shows where to find it.">CID</span> (with checksum)
> - Falcon Container Sensor <span data-tip="Sensor versions older than 7.22 use a different patch-image aci subcommand and are not covered here.">7.22 or later</span>
> - **Quick Deploy:** existing <span data-tip="A Linux App Service plan with a web app that runs a custom container. Windows containers are not covered.">Linux web app</span> and ACR with your app image
> - **Quick Deploy, pipeline path:** <span data-tip="Any CI works; the steps use GitHub Actions. Creating the pipeline identity also needs permission to register apps in Microsoft Entra ID, such as the Application Developer role.">GitHub repository</span> with Actions
> - **Full Lab:** nothing else; it creates the registry, plan, and web app

> **Tip:** Where to find your Falcon credentials:
>
> - **CID (with checksum):** in the Falcon console, go to **Host setup and management** > **Deploy** > **Sensor downloads** and copy the **Customer ID** from the right panel. Direct link: [US-1](https://falcon.crowdstrike.com/sensor-downloads/all) | [US-2](https://falcon.us-2.crowdstrike.com/sensor-downloads/all) | [EU-1](https://falcon.eu-1.crowdstrike.com/sensor-downloads/all). On GovCloud, open the same page on your GovCloud console host.
> - **API client:** go to **Support and resources** > **Client Management** > **API Clients** > **Create API client**. Copy the client secret right away; the console shows it only once.

> **Warning:** Azure App Service is not a documented target for the Falcon Container sensor, which covers Azure Container Instances and Azure Container Apps. Treat this as not officially supported and confirm support with your CrowdStrike account team before using it in production.

## Reference Docs

| Source | Link |
| ------ | ---- |
| Deploy Falcon Container Sensor on Azure Container Instances (closest documented target) | https://docs.crowdstrike.com/r/en-US/iopiipqy/ndf35434 |
| Deploy Falcon Container Sensor Embedded in Image | https://docs.crowdstrike.com/r/en-US/iopiipqy/k58f1a5e |
| falcon-container-sensor-pull script | https://github.com/CrowdStrike/falcon-scripts/tree/main/bash/containers/falcon-container-sensor-pull |
| Configure a custom container for App Service | https://learn.microsoft.com/azure/app-service/configure-custom-container |
| App Service virtual network integration | https://learn.microsoft.com/azure/app-service/overview-vnet-integration |
| Connect privately to an ACR with Private Link | https://learn.microsoft.com/azure/container-registry/container-registry-private-link |

---

## Core Concepts

App Service runs your container on a managed host you cannot reach, so there is no host agent, no DaemonSet, and no Falcon injector. Like ACI, the only way to get the sensor in is to embed it in the image at build time with `falconutil patch-image`.

- **Patched image** — your app plus the sensor rootfs under `/opt/CrowdStrike`. The entrypoint becomes `falcon-entrypoint`, which starts the sensor and then your original command.
- **Managed identity** — an Azure-issued identity for the web app. Granting it the `AcrPull` role on the registry lets App Service pull the image with no passwords stored anywhere.
- **`--cloud-service ACI`** — `falconutil` has no App Service value, so this lab uses `ACI`, the closest accepted one. In the Falcon console the workload shows with service provider `AZURE_CONTAINER_INSTANCES`, empty pod labels, and pod IPs that read `0.0.0.0`.

```
APP SERVICE EMBEDDED SENSOR — ARCHITECTURE
LOCAL DOCKER (patch)
Falcon Container Image: falconutil binary + sensor runtime
falconutil patch-image: app:latest -> app:latest-falcon
docker push app:latest-falcon
Azure Container Registry (ACR): app:latest | app:latest-falcon | falcon-container
Private endpoint (optional): firewalled ACR
Azure App Service (Linux web app): falcon-sensor + your app
Managed identity: AcrPull role on the registry
CrowdStrike Cloud: telemetry over TLS 443
```

---

## Deployment Steps

<div data-mode="guide">

Steps 1 to 3 are one-time setup from your terminal. Then choose where the patching runs and how your registry is reachable:

<div data-choice-picker="runfrom"></div>

<div data-choice-picker="acrnet"></div>

### 1. Set credentials

<div data-fill-fields="FALCON_CID:CID (with checksum),FALCON_CLIENT_ID:API client ID,FALCON_CLIENT_SECRET:API client secret,ACR_NAME:ACR name,RESOURCE_GROUP:Resource group,WEBAPP_NAME:Web app name,APP_IMAGE:App image (name:tag)" data-fill-derive="REGISTRY=<ACR_NAME>.azurecr.io"></div>

The pull script reads the API client from the environment, never a flag, so the secret stays out of process lists and logs:

```bash
export FALCON_CLIENT_ID="<FALCON_CLIENT_ID>"
export FALCON_CLIENT_SECRET="<FALCON_CLIENT_SECRET>"
```

<div data-choice="runfrom:pipeline">

> **Tip:** The secret is only used in this one-time setup from your terminal. The pipeline reads the sensor from your ACR, so it never needs the API client.

</div>

### 2. Log Docker in to ACR

<div data-choice="acrnet:firewall,private">

With the registry firewall on, the login and the sensor copy (and `docker push` when you run it from your terminal) fail with `403 Forbidden` unless your public IP is allowed first. Print it with `curl -s https://checkip.amazonaws.com`, then allow it. The rule takes a few minutes to apply:

```bash
az acr network-rule add -n <ACR_NAME> --ip-address <MY_PUBLIC_IP>
```

</div>

Authenticate your local Docker so it can copy the sensor into ACR and push the patched image back:

```bash
az acr login --name <ACR_NAME>
```

> **Heads-up:** If your registry's role assignment permissions mode is **RBAC Registry + ABAC Repository Permissions**, `Owner` and `Contributor` give no push or pull access, so your own account also needs the ABAC roles. Check with `az acr show -n <ACR_NAME> --query roleAssignmentMode -o tsv`. If it prints `rbac-abac`, assign yourself **Container Registry Repository Writer** and **Container Registry Repository Catalog Lister**.

### 3. Copy the sensor image into ACR

The patching step and, later, your pipeline pull the sensor from your own registry, so it has to live in ACR. Pick the Falcon cloud your CID belongs to. `--platform x86_64` copies a single-architecture image, which is what App Service Linux runs:

<div data-choice-picker="falconcloud"></div>

<div data-choice="falconcloud:commercial">

```bash
bash <(curl -Ls https://github.com/CrowdStrike/falcon-scripts/releases/latest/download/falcon-container-sensor-pull.sh) \
  -t falcon-container --platform x86_64 --copy <REGISTRY>
```

</div>

<div data-choice="falconcloud:govcloud-1">

```bash
bash <(curl -Ls https://github.com/CrowdStrike/falcon-scripts/releases/latest/download/falcon-container-sensor-pull.sh) \
  -t falcon-container --platform x86_64 --region us-gov-1 --copy <REGISTRY>
```

</div>

<div data-choice="falconcloud:govcloud-2">

```bash
bash <(curl -Ls https://github.com/CrowdStrike/falcon-scripts/releases/latest/download/falcon-container-sensor-pull.sh) \
  -t falcon-container --platform x86_64 --region us-gov-2 --copy <REGISTRY>
```

</div>

> **Verify:** The last lines say `Image copied to: <REGISTRY>/falcon-container:<tag>`.

`--copy` keeps the sensor's tag, so read it back from ACR. It is not known in advance, so you export it:

```bash
export CONTAINER_TAG=$(az acr repository show-tags -n <ACR_NAME> \
  --repository falcon-container --orderby time_desc --query '[0]' -o tsv)
echo "CONTAINER_TAG: $CONTAINER_TAG"
```

> **Verify:** `CONTAINER_TAG` prints a version such as `8.13.0-8303`. Empty output means the copy failed; re-run the previous command and read its last lines.

<div data-choice="runfrom:local">

### 4. Pull the sensor and your app image as amd64

`falconutil` patches from your local Docker cache. Pulling with `--platform linux/amd64` replaces the multi-arch alias with a concrete image so the patch does not try to re-resolve against the private registry.

```bash
docker rmi <REGISTRY>/falcon-container:$CONTAINER_TAG 2>/dev/null
docker pull --platform linux/amd64 <REGISTRY>/falcon-container:$CONTAINER_TAG
```

```bash
docker pull --platform linux/amd64 <REGISTRY>/<APP_IMAGE>
```

### 5. Patch your application image

`falconutil` runs inside the sensor container and reads and writes images through the mounted Docker socket. `--cloud-service ACI` is the closest accepted value for App Service.

<div data-sensor-tags="SENSOR_TAGS:AppService"></div>

```bash
docker run --user 0:0 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --rm <REGISTRY>/falcon-container:$CONTAINER_TAG \
  falconutil patch-image \
  --source-image-uri <REGISTRY>/<APP_IMAGE> \
  --target-image-uri <REGISTRY>/<APP_IMAGE>-falcon \
  --falcon-image-uri <REGISTRY>/falcon-container:$CONTAINER_TAG \
  --cid <FALCON_CID> \
  --image-pull-policy IfNotPresent \
  --platform linux/amd64 \
  --falconctl-opts "--tags=<SENSOR_TAGS:AppService>" \
  --cloud-service ACI
```

> **Verify:** The last line says `Successfully built image`.

> **Heads-up:** A space in a sensor tag makes the sensor fail at start, and the container exits before your app runs. The tags box above rejects spaces.

Confirm the entrypoint was rewritten:

```bash
docker image inspect --format '{{json .Config.Entrypoint}}' <REGISTRY>/<APP_IMAGE>-falcon
```

> **Verify:** It prints `["/opt/CrowdStrike/rootfs/bin/falcon-entrypoint"]`.

### 6. Push the patched image to ACR

```bash
docker push <REGISTRY>/<APP_IMAGE>-falcon
```

</div>

<div data-choice="runfrom:pipeline">

### 4. Give the pipeline access

<div data-choice="acrnet:firewall,private">

> **Warning:** Your registry's firewall blocks GitHub-hosted runners, because their public IPs are not in your allow list and change between runs. Either switch **Run it from** to **My terminal**, or use a self-hosted runner with a fixed public IP: allow it with `az acr network-rule add -n <ACR_NAME> --ip-address <RUNNER_IP>`, and set `runs-on` in the workflow below to your runner's label.

</div>

The workflow signs in to Azure with OIDC, so no password is stored in your repository. These steps use GitHub Actions; any CI follows the same flow. Enter your repository:

<div data-fill-fields="GITHUB_REPO:GitHub repository (owner/name)"></div>

Create an identity for the pipeline. An <span data-tip="An app registration is an identity in Microsoft Entra ID. The service principal is its sign-in account in your subscription. The workflow signs in as it, with no password.">app registration</span> plus a service principal is what the workflow signs in as:

```bash
export PIPELINE_APP_ID=$(az ad app create --display-name falconutil-pipeline --query appId -o tsv)
echo "PIPELINE_APP_ID: $PIPELINE_APP_ID"
```

```bash
az ad sp create --id $PIPELINE_APP_ID
```

Trust workflow runs from your `main` branch. This federated credential is what lets GitHub's short-lived token stand in for a password:

```bash
az ad app federated-credential create --id $PIPELINE_APP_ID --parameters '{"name":"github-main","issuer":"https://token.actions.githubusercontent.com","subject":"repo:<GITHUB_REPO>:ref:refs/heads/main","audiences":["api://AzureADTokenExchange"]}'
```

Let the identity pull and push in your registry. `AcrPush` includes pull, so one role covers the sensor, your app image, and the patched image:

```bash
az role assignment create \
  --assignee-object-id $(az ad sp show --id $PIPELINE_APP_ID --query id -o tsv) \
  --assignee-principal-type ServicePrincipal \
  --role AcrPush \
  --scope $(az acr show -n <ACR_NAME> --query id -o tsv)
```

Print the three values the workflow needs:

```bash
echo "AZURE_CLIENT_ID=$PIPELINE_APP_ID"
echo "AZURE_TENANT_ID=$(az account show --query tenantId -o tsv)"
echo "AZURE_SUBSCRIPTION_ID=$(az account show --query id -o tsv)"
```

In your repository, go to **Settings** > **Secrets and variables** > **Actions**. Under **Variables** add those three values. Under **Secrets** add `FALCON_CID` with your CID including the checksum.

> **Heads-up:** The federated credential only trusts the `main` branch. A workflow run from another branch fails to sign in with `AADSTS70021`.

### 5. Patch and push the image in the workflow

The workflow pulls the sensor from your ACR (copied in step 3), patches your app image, and pushes the `-falcon` tag. Save this as `.github/workflows/falconutil-appservice.yml`:

<div data-sensor-tags="SENSOR_TAGS:AppService"></div>

```yaml
name: falconutil-appservice
on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  patch-and-push:
    runs-on: ubuntu-latest
    env:
      ACR_NAME: <ACR_NAME>
      REGISTRY: <REGISTRY>
      APP_IMAGE: <APP_IMAGE>
    steps:
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - name: Log in to ACR
        run: az acr login --name $ACR_NAME
      - name: Find the newest sensor tag
        run: |
          tag=$(az acr repository show-tags -n $ACR_NAME \
            --repository falcon-container --orderby time_desc --query '[0]' -o tsv)
          echo "SENSOR_TAG=$tag" >> "$GITHUB_ENV"
      - name: Pull the sensor and app images as amd64
        run: |
          docker pull --platform linux/amd64 $REGISTRY/falcon-container:$SENSOR_TAG
          docker pull --platform linux/amd64 $REGISTRY/$APP_IMAGE
      - name: Patch the application image
        run: |
          docker run --user 0:0 \
            -v /var/run/docker.sock:/var/run/docker.sock \
            --rm $REGISTRY/falcon-container:$SENSOR_TAG \
            falconutil patch-image \
            --source-image-uri $REGISTRY/$APP_IMAGE \
            --target-image-uri $REGISTRY/$APP_IMAGE-falcon \
            --falcon-image-uri $REGISTRY/falcon-container:$SENSOR_TAG \
            --cid ${{ secrets.FALCON_CID }} \
            --image-pull-policy IfNotPresent \
            --platform linux/amd64 \
            --falconctl-opts "--tags=<SENSOR_TAGS:AppService>" \
            --cloud-service ACI
      - name: Push the patched image
        run: docker push $REGISTRY/$APP_IMAGE-falcon
```

> **Tip:** The workflow patches from the unpatched tag every run, so a new app build or a newer sensor is picked up by re-running it. The web app keeps pointing at the same `-falcon` tag, so restart it (step 10) to pull the new image.

### 6. Run the workflow

In your repository open the **Actions** tab, select **falconutil-appservice**, then **Run workflow**.

> **Verify:** The patch step ends with `Successfully built image` and the push step uploads the `-falcon` tag. Confirm it in the portal under your registry's **Repositories**.

</div>

### 7. Let the web app pull from ACR with its managed identity

Turn on the web app's system-assigned identity. This creates an identity in Microsoft Entra ID that is tied to the web app's lifetime.

```bash
az webapp identity assign -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query principalId -o tsv
```

Grant that identity the `AcrPull` role on the registry. The command reads the principal ID back, so it needs no pasting:

```bash
az role assignment create \
  --assignee-object-id $(az webapp identity show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query principalId -o tsv) \
  --assignee-principal-type ServicePrincipal \
  --role AcrPull \
  --scope $(az acr show -n <ACR_NAME> --query id -o tsv)
```

Tell App Service to use the identity, not stored credentials, when it pulls:

```bash
az webapp config set -g <RESOURCE_GROUP> -n <WEBAPP_NAME> \
  --generic-configurations '{"acrUseManagedIdentityCreds": true}'
```

> **Heads-up:** If the log shows `UNAUTHORIZED` with "token validation failed", your registry has ARM audience tokens turned off. Turn them on with `az acr config authentication-as-arm update -r <ACR_NAME> --status enabled`.

> **Heads-up:** `AcrPull` (and `AcrPush` for the pipeline) are ignored when the registry's role assignment permissions mode is **RBAC Registry + ABAC Repository Permissions**. Check yours with `az acr show -n <ACR_NAME> --query roleAssignmentMode -o tsv`. If it prints `rbac-abac`, assign **Container Registry Repository Reader** and **Container Registry Repository Catalog Lister** instead of `AcrPull`, and **Container Registry Repository Writer** instead of `AcrPush`.

### 8. Point the web app at the patched image

```bash
az webapp config container set -g <RESOURCE_GROUP> -n <WEBAPP_NAME> \
  --container-image-name <REGISTRY>/<APP_IMAGE>-falcon \
  --container-registry-url https://<REGISTRY>
```

> **Note:** The CLI prints `No credential was provided` and `Retrieving credentials failed` messages here. They are expected, because the web app pulls with its managed identity instead.

> **Heads-up:** App Service assumes your container listens on port 80. If yours listens on another port, set `WEBSITES_PORT` to it: `az webapp config appsettings set -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --settings WEBSITES_PORT=<PORT>`.

<div data-choice="acrnet:firewall,private">

> **Note:** The first pull fails until the registry is reachable from the web app. Step 9 fixes that, and step 10 restarts the app.

</div>

### 9. Let the web app reach your registry

<div data-choice="acrnet:public">

Your registry accepts connections from any network, so App Service pulls with no extra setup. Go to step 10.

</div>

<div data-choice="acrnet:firewall">

With the registry firewall on, App Service pulls from its own outbound IP addresses, and the registry rejects them until you allow them. The log shows `ACRTokenRetrievalFailure` with `Forbidden`. Registry firewall rules need a **Premium** registry.

A web app can use any address in its `possibleOutboundIpAddresses` list, so allow all of them. This adds one rule per address:

```bash
az webapp show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query possibleOutboundIpAddresses -o tsv \
  | tr ',' '\n' | while read -r ip; do az acr network-rule add -n <ACR_NAME> --ip-address "$ip" -o none; done
```

> **Verify:** `az acr show -n <ACR_NAME> --query 'length(networkRuleSet.ipRules)' -o tsv` is at least the number of addresses in the list, which `az webapp show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query possibleOutboundIpAddresses -o tsv | tr ',' '\n' | wc -l` prints. Rules take a few minutes to apply.

> **Heads-up:** The list can grow when App Service adds new pricing tiers, so re-run the command if pulls start failing after a platform change. Premium V4 plans return no outbound addresses at all, and a registry holds at most 200 IP rules. In either case use the private endpoint option.

</div>

<div data-choice="acrnet:private">

> **Costs money:** The private endpoint, the Premium registry it requires, and the private DNS zone all bill while they exist. Remove them in step 14 when you are finished.

With the registry firewall on, App Service cannot pull from it and the log shows `ACRTokenRetrievalFailure` with `Forbidden`. The production fix is a private endpoint: the registry gets a private IP inside a virtual network, and the web app reaches it through VNet integration. Private endpoints need a **Premium** registry.

Create a virtual network with a subnet delegated to App Service. Delegation reserves that subnet for App Service. The network must be in the same region as the web app, so the command reads that region from the app:

```bash
az network vnet create -g <RESOURCE_GROUP> -n <VNET_NAME:falcon-appsvc-vnet> --address-prefixes 10.30.0.0/16 \
  -l "$(az webapp show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query location -o tsv)" \
  --subnet-name appsvc-integration --subnet-prefixes 10.30.1.0/24
```

Delegate that subnet to App Service:

```bash
az network vnet subnet update -g <RESOURCE_GROUP> --vnet-name <VNET_NAME:falcon-appsvc-vnet> -n appsvc-integration \
  --delegations Microsoft.Web/serverFarms
```

Add a second subnet for the private endpoint:

```bash
az network vnet subnet create -g <RESOURCE_GROUP> --vnet-name <VNET_NAME:falcon-appsvc-vnet> -n private-endpoints \
  --address-prefixes 10.30.2.0/24
```

Create the private DNS zone, so `<ACR_NAME>.azurecr.io` resolves to the private IP from inside the network:

```bash
az network private-dns zone create -g <RESOURCE_GROUP> -n privatelink.azurecr.io
```

Link the zone to the network:

```bash
az network private-dns link vnet create -g <RESOURCE_GROUP> -z privatelink.azurecr.io \
  -n <VNET_NAME:falcon-appsvc-vnet>-link -v <VNET_NAME:falcon-appsvc-vnet> -e false
```

Create the private endpoint for the registry:

```bash
az network private-endpoint create -g <RESOURCE_GROUP> -n <ACR_NAME>-pe \
  -l "$(az webapp show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query location -o tsv)" \
  --vnet-name <VNET_NAME:falcon-appsvc-vnet> --subnet private-endpoints \
  --private-connection-resource-id $(az acr show -n <ACR_NAME> --query id -o tsv) \
  --group-id registry --connection-name <ACR_NAME>-pe-conn
```

Register the endpoint in the private DNS zone:

```bash
az network private-endpoint dns-zone-group create -g <RESOURCE_GROUP> --endpoint-name <ACR_NAME>-pe \
  -n default --private-dns-zone privatelink.azurecr.io --zone-name acr
```

Connect the web app to the delegated subnet:

```bash
az webapp vnet-integration add -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --vnet <VNET_NAME:falcon-appsvc-vnet> --subnet appsvc-integration
```

Send image pulls through the network. App Service does this pull before your app starts, so it has its own routing setting, off by default:

```bash
az resource update -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --resource-type "Microsoft.Web/sites" \
  --set properties.outboundVnetRouting.imagePullTraffic=true
```

> **Why this matters:** VNet integration only routes your app's own outbound traffic. Image pulls are made by the platform before your app starts, so without this setting the pull still goes over the public internet and the registry firewall rejects it.

Check that the registry's DNS records point at the private subnet:

```bash
az network private-dns record-set a list -g <RESOURCE_GROUP> -z privatelink.azurecr.io \
  --query '[].{n:name,ip:aRecords[0].ipv4Address}' -o table
```

> **Verify:** `az resource show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --resource-type Microsoft.Web/sites --query properties.outboundVnetRouting` shows `imagePullTraffic` as `true`, and the DNS records list your registry with `10.30.2.x` addresses.

> **Note:** If you later disable the registry's public network access, you can push and pull only from inside the virtual network. Finish steps 11, 13 and 14 first, or run them from a machine inside the network.

</div>

### 10. Verify

Restart the web app and request its URL. The command reads the app's hostname, because newer apps can get a default hostname with a unique suffix:

```bash
az webapp restart -g <RESOURCE_GROUP> -n <WEBAPP_NAME>
```

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://$(az webapp show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query defaultHostName -o tsv)/
```

> **Verify:** The request prints `200`, or whatever status your app returns at `/`. The first start after a restart can take a minute while App Service pulls the image; retry until it answers.

If it does not answer, turn on container logging and stream the log:

```bash
az webapp log config -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --docker-container-logging filesystem
```

```bash
az webapp log tail -g <RESOURCE_GROUP> -n <WEBAPP_NAME>
```

Press Ctrl+C to stop streaming.

> **Heads-up:** A new role assignment can take a few minutes to apply. If the log shows `ImagePullFailure` or `ACRTokenRetrievalFailure`, wait a few minutes and restart the web app again.

Then confirm the sensor registered. In the **Falcon console**, go to **Host setup and management** > **Host management**, filter **Grouping Tags** by your tag (`SensorGroupingTags/AppService` unless you changed it), and look for a **Linux** host with product type **Pod**.

> **Look for:** One new host per container start. A restart or scale-out registers another host record, so several entries for one web app is normal.

### 11. Test a detection (optional)

Run CrowdStrike's vulnapp as a second web app on the same plan. It has buttons that fire safe, simulated attacks, so it proves the sensor is actively watching and not only registered. This step runs from your terminal on either path. The web app admits only your own IP address:

<div data-fill-fields="MY_IP_CIDR:Your public IP with /32 (for example 203.0.113.7/32)"></div>

> **Tip:** Print your public IP with `curl -s https://checkip.amazonaws.com` and add `/32`. If your company routes traffic through a VPN or proxy, use the address the proxy presents.

Pull vulnapp. If this is a new shell, first re-run the `CONTAINER_TAG=` command from step 3:

```bash
docker pull --platform linux/amd64 quay.io/crowdstrike/vulnapp:latest
```

Pull the sensor image:

```bash
docker pull --platform linux/amd64 <REGISTRY>/falcon-container:$CONTAINER_TAG
```

Patch vulnapp and write the result into your ACR:

<div data-sensor-tags="SENSOR_TAGS:AppService"></div>

```bash
docker run --user 0:0 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --rm <REGISTRY>/falcon-container:$CONTAINER_TAG \
  falconutil patch-image \
  --source-image-uri quay.io/crowdstrike/vulnapp:latest \
  --target-image-uri <REGISTRY>/vulnapp:latest-falcon \
  --falcon-image-uri <REGISTRY>/falcon-container:$CONTAINER_TAG \
  --cid <FALCON_CID> \
  --image-pull-policy IfNotPresent \
  --platform linux/amd64 \
  --falconctl-opts "--tags=<SENSOR_TAGS:AppService>" \
  --cloud-service ACI
```

```bash
docker push <REGISTRY>/vulnapp:latest-falcon
```

Create the second web app on the plan your first one uses. Its name must be globally unique:

```bash
az webapp create -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp \
  --plan $(az webapp show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query appServicePlanId -o tsv) \
  --container-image-name mcr.microsoft.com/appsvc/staticsite:latest
```

Give it the same registry access as step 7. Each web app has its own identity, so it needs its own role:

```bash
az webapp identity assign -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp --query principalId -o tsv
```

```bash
az role assignment create \
  --assignee-object-id $(az webapp identity show -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp --query principalId -o tsv) \
  --assignee-principal-type ServicePrincipal \
  --role AcrPull \
  --scope $(az acr show -n <ACR_NAME> --query id -o tsv)
```

```bash
az webapp config set -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp \
  --generic-configurations '{"acrUseManagedIdentityCreds": true}'
```

Point it at the patched image and tell App Service vulnapp listens on port 8080:

```bash
az webapp config container set -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp \
  --container-image-name <REGISTRY>/vulnapp:latest-falcon \
  --container-registry-url https://<REGISTRY>
```

```bash
az webapp config appsettings set -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp --settings WEBSITES_PORT=8080
```

<div data-choice="acrnet:private">

> **Heads-up:** The new web app also needs the virtual network setup from step 9, or it cannot pull. Run both commands for it, then restart it with `az webapp restart -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp`:

```bash
az webapp vnet-integration add -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp --vnet <VNET_NAME:falcon-appsvc-vnet> --subnet appsvc-integration
```

```bash
az resource update -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp --resource-type "Microsoft.Web/sites" \
  --set properties.outboundVnetRouting.imagePullTraffic=true
```

</div>

<div data-choice="acrnet:firewall">

> **Note:** It runs on the same plan, so it uses the outbound addresses you already allowed in step 9.

</div>

Limit the site to your IP. Once an Allow rule exists, every other address is denied:

```bash
az webapp config access-restriction add -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp \
  --rule-name my-ip --action Allow --ip-address <MY_IP_CIDR> --priority 100
```

Open the vulnapp site in your browser. This prints its address:

```bash
echo "https://$(az webapp show -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp --query defaultHostName -o tsv)"
```

Click an attack simulation (for example **Access sensitive files** or **Kill process**). Then in the Falcon console go to **Next-Gen SIEM** > **Monitor and investigate** > **Detections** and filter **Source product** = **Cloud**.

> **Look for:** A detection on the vulnapp host within a few minutes of the click. The site can take a minute to answer the first time while App Service pulls the image.

### 12. Roll back (optional)

Point the web app back at the unpatched image. The identity, role, and network settings stay as they are:

```bash
az webapp config container set -g <RESOURCE_GROUP> -n <WEBAPP_NAME> \
  --container-image-name <REGISTRY>/<APP_IMAGE> \
  --container-registry-url https://<REGISTRY>
```

> **Verify:** The site still answers `200`, or whatever status your app returns at `/`, and no new host appears in **Host management** for your tag. App Service restarts the web app when you change its image.

> **Note:** Rolling back does not delete the `-falcon` image. Run step 8 again any time to protect the web app again.

### 13. Upgrade the sensor later

A patched image keeps the sensor version it was built with. To move to a newer sensor, copy it into ACR, patch your original image again, and push it over the same `-falcon` tag.

<div data-choice="runfrom:local">

Repeat steps 3 to 6.

</div>

<div data-choice="runfrom:pipeline">

Repeat step 3 from your terminal, then run the workflow again (step 6). It picks up the newest sensor tag on its own.

</div>

Restart the web app so App Service pulls the new image:

```bash
az webapp restart -g <RESOURCE_GROUP> -n <WEBAPP_NAME>
```

> **Verify:** In **Host setup and management** > **Host management**, the newest host for your tag shows the new sensor version.

### 14. Clean up (optional)

Removes the patched image and the extras this guide added. Your web app, plan, and registry are not deleted. If you skipped step 12, run it first so the web app stops pointing at an image you are about to delete.

Delete the patched image:

```bash
az acr repository delete -n <ACR_NAME> --image <APP_IMAGE>-falcon --yes
```

> **Warning:** Step 7 switched the web app to pull with its managed identity. If the app keeps running, leave its `AcrPull` role in place. Without it, the next restart, scale-out, or platform move cannot pull the image. Only remove the role if you also point the app back at its original pull method.

If you do remove it, delete the role:

```bash
az role assignment delete \
  --assignee $(az webapp identity show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query principalId -o tsv) \
  --role AcrPull --scope $(az acr show -n <ACR_NAME> --query id -o tsv)
```

Then stop using the identity for pulls. Your app also needs its previous registry credentials set, for example with `az webapp config container set --container-registry-user` and `--container-registry-password`:

```bash
az webapp config set -g <RESOURCE_GROUP> -n <WEBAPP_NAME> \
  --generic-configurations '{"acrUseManagedIdentityCreds": false}'
```

If you ran the detection test, remove the vulnapp web app, its role, and its image. Delete the role first. Once the web app is gone its identity can no longer be looked up, and the role assignment is left behind on the registry:

```bash
az role assignment delete \
  --assignee $(az webapp identity show -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp --query principalId -o tsv) \
  --role AcrPull --scope $(az acr show -n <ACR_NAME> --query id -o tsv)
```

Delete the vulnapp web app:

```bash
az webapp delete -g <RESOURCE_GROUP> -n <WEBAPP_NAME>-vulnapp
```

Delete the vulnapp image:

```bash
az acr repository delete -n <ACR_NAME> --image vulnapp:latest-falcon --yes
```

Confirm the patched image tag is gone. Do this before you remove any network rules below, because a firewalled registry rejects the check once your own IP is removed:

```bash
az acr repository show -n <ACR_NAME> --image <APP_IMAGE>-falcon
```

> **Verify:** It reports the image was not found. If you ran the detection test, `az acr repository list -n <ACR_NAME> -o tsv` also no longer lists `vulnapp`. The `falcon-container` sensor image stays.

<div data-choice="runfrom:pipeline">

Delete the pipeline identity. Deleting the app registration does not remove its role assignment, so remove the role first. If this is a new shell, look up the ID again:

```bash
export PIPELINE_APP_ID=$(az ad app list --display-name falconutil-pipeline --query '[0].appId' -o tsv)
```

```bash
az role assignment delete \
  --assignee $(az ad sp show --id $PIPELINE_APP_ID --query id -o tsv) \
  --role AcrPush --scope $(az acr show -n <ACR_NAME> --query id -o tsv)
```

```bash
az ad app delete --id $PIPELINE_APP_ID
```

Then delete the `falconutil-appservice` workflow file and the `FALCON_CID` secret from your repository.

</div>

<div data-choice="acrnet:firewall">

> **Warning:** Only remove these rules if you added them for a test. If the web app keeps running against a firewalled registry, it needs them to pull on its next restart, scale-out, or platform move.

Remove the firewall rules you added. First the web app's outbound addresses:

```bash
az webapp show -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --query possibleOutboundIpAddresses -o tsv \
  | tr ',' '\n' | while read -r ip; do az acr network-rule remove -n <ACR_NAME> --ip-address "$ip" -o none; done
```

Then your own IP, and your runner's if you used a self-hosted one:

```bash
az acr network-rule remove -n <ACR_NAME> --ip-address <MY_PUBLIC_IP>
```

</div>

<div data-choice="acrnet:private">

> **Warning:** Only remove the private networking if you added it for a test. If the web app keeps running against a firewalled registry, it needs the private endpoint and VNet integration to pull on its next restart, scale-out, or platform move.

Remove the private networking from step 9. First turn image pull routing back off, then remove the web app's virtual network integration, because the subnet cannot be deleted while it is in use:

```bash
az resource update -g <RESOURCE_GROUP> -n <WEBAPP_NAME> --resource-type "Microsoft.Web/sites" \
  --set properties.outboundVnetRouting.imagePullTraffic=false
```

```bash
az webapp vnet-integration remove -g <RESOURCE_GROUP> -n <WEBAPP_NAME>
```

Delete the private endpoint:

```bash
az network private-endpoint delete -g <RESOURCE_GROUP> -n <ACR_NAME>-pe
```

Delete the DNS zone link, then the zone:

```bash
az network private-dns link vnet delete -g <RESOURCE_GROUP> -z privatelink.azurecr.io -n <VNET_NAME:falcon-appsvc-vnet>-link --yes
```

```bash
az network private-dns zone delete -g <RESOURCE_GROUP> -n privatelink.azurecr.io --yes
```

Delete the virtual network:

```bash
az network vnet delete -g <RESOURCE_GROUP> -n <VNET_NAME:falcon-appsvc-vnet>
```

Remove your own IP from the registry firewall, and your runner's if you used a self-hosted one:

```bash
az acr network-rule remove -n <ACR_NAME> --ip-address <MY_PUBLIC_IP>
```

</div>

> **Note:** Host entries stay in the Falcon console for a while after the container is gone. The web app's system-assigned identity, any GitHub Actions variables you added, and the sensor image stay until you remove them.

</div>

<div data-mode="lab">

## 1. Create the Resource Group and Registry

> **What & Why:** Everything in this lab lives in one resource group so cleanup is a single delete. The registry holds your app image and the Falcon sensor image.

> **Why this matters:** A resource group is Azure's folder for related resources. Deleting the group deletes everything inside it, which is why the lab can be torn down in one command.

### Step 1: Sign in and set your values

<div data-lab-variables></div>

- [ ] Sign in and select your subscription:

```bash
az login
az account set --subscription <YOUR_AZURE_SUBSCRIPTION_ID>
```

> **Verify:** `az account show --query name -o tsv` prints the subscription you intend to use.

### Step 2: Create the resource group

- [ ] **Console:** Navigate to **Resource groups** → **Create**
  - Resource group: `falcon-appsvc-lab-rg`
  - Region: `{{REGION}}`
  - Click **Review + create** → **Create**

<details>
<summary>CLI equivalent</summary>

```bash
az group create --name falcon-appsvc-lab-rg --location {{REGION}}
```

</details>

### Step 3: Create the container registry

> **What & Why:** ACR is Azure's private container registry. The name becomes its address (`<name>.azurecr.io`), so it must be globally unique.

- [ ] **Console:** Navigate to **Container registries** → **Create**
  - Resource group: `falcon-appsvc-lab-rg`
  - Registry name: `{{ACR_NAME}}` (5-50 lowercase letters and numbers; names are shared worldwide, so change the default suffix in the Lab Variables panel)
  - Location: `{{REGION}}`
  - Pricing plan: **Standard**
  - Role assignment permissions mode: **RBAC Registry Permissions**, so the `AcrPull` role used later works
  - Click **Review + create** → **Create**

> **Heads-up:** Standard is enough for this lab. Registry firewall rules and private endpoints both need **Premium**, so section 6 upgrades the registry only if you pick one of those options.

<details>
<summary>CLI equivalent</summary>

```bash
az acr create --resource-group falcon-appsvc-lab-rg --name {{ACR_NAME}} --sku Standard --role-assignment-mode rbac
```

</details>

### Step 4: Push a sample app image

> **What & Why:** This is the unpatched image a dev team would produce. You patch it next.

- [ ] Log Docker in to the registry:

```bash
az acr login --name {{ACR_NAME}}
```

- [ ] Pull a small public sample and push it to your registry as amd64:

```bash
docker pull --platform linux/amd64 mcr.microsoft.com/azuredocs/aci-helloworld:latest
docker tag mcr.microsoft.com/azuredocs/aci-helloworld:latest {{ACR_NAME}}.azurecr.io/aci-helloworld:latest
docker push {{ACR_NAME}}.azurecr.io/aci-helloworld:latest
```

- [ ] **Verify in Console:** Navigate to **Container registries** → your registry → **Services** → **Repositories** and confirm `aci-helloworld` with tag `latest`.

---

## 2. Copy the Falcon Container Sensor into the Registry

> **What & Why:** `falconutil` ships inside the Falcon Container Sensor image. Copying it into your registry as single-arch amd64 gives you a concrete image to patch from.

### Step 1: Enter your Falcon credentials

- [ ] Enter your values (the API client is created in the Falcon console; see the credentials tip near the top):

<div data-fill-fields="FALCON_CID:CID (with checksum),FALCON_CLIENT_ID:API client ID,FALCON_CLIENT_SECRET:API client secret"></div>

- [ ] Export the API client. It travels only through the environment, never a flag, and the secret field above is masked and never saved in your browser:

```bash
export FALCON_CLIENT_ID="<FALCON_CLIENT_ID>"
export FALCON_CLIENT_SECRET="<FALCON_CLIENT_SECRET>"
```

### Step 2: Copy the sensor

- [ ] Pick the Falcon cloud your CID belongs to. `--platform x86_64` copies a single-architecture image, which is what App Service Linux runs:

<div data-choice-picker="falconcloud"></div>

<div data-choice="falconcloud:commercial">

```bash
bash <(curl -Ls https://github.com/CrowdStrike/falcon-scripts/releases/latest/download/falcon-container-sensor-pull.sh) \
  -t falcon-container --platform x86_64 --copy {{ACR_NAME}}.azurecr.io
```

</div>

<div data-choice="falconcloud:govcloud-1">

```bash
bash <(curl -Ls https://github.com/CrowdStrike/falcon-scripts/releases/latest/download/falcon-container-sensor-pull.sh) \
  -t falcon-container --platform x86_64 --region us-gov-1 --copy {{ACR_NAME}}.azurecr.io
```

</div>

<div data-choice="falconcloud:govcloud-2">

```bash
bash <(curl -Ls https://github.com/CrowdStrike/falcon-scripts/releases/latest/download/falcon-container-sensor-pull.sh) \
  -t falcon-container --platform x86_64 --region us-gov-2 --copy {{ACR_NAME}}.azurecr.io
```

</div>

> **Look for:** `Image copied to: <name>.azurecr.io/falcon-container:<version>` on the last line. A message that only the available single-platform image was pushed is expected.

- [ ] Read back the tag:

```bash
export CONTAINER_TAG=$(az acr repository show-tags -n {{ACR_NAME}} \
  --repository falcon-container --orderby time_desc --query '[0]' -o tsv)
echo "CONTAINER_TAG: $CONTAINER_TAG"
```

- [ ] **Verify in Console:** **Container registries** → your registry → **Repositories** shows `falcon-container` and `aci-helloworld`.

---

## 3. Patch and Push the App Image

> **What & Why:** `falconutil patch-image` copies the sensor into your app image and rewrites the entrypoint so the sensor starts first. It works on your local Docker, so there is no cloud console step.

### Step 1: Pull the sensor image as amd64

- [ ] Replace the multi-arch alias with a concrete amd64 image:

```bash
docker rmi {{ACR_NAME}}.azurecr.io/falcon-container:$CONTAINER_TAG 2>/dev/null
docker pull --platform linux/amd64 {{ACR_NAME}}.azurecr.io/falcon-container:$CONTAINER_TAG
```

> **Why this matters:** `--image-pull-policy IfNotPresent` only matches a single-arch local image. A multi-arch index sends `falconutil` back to the registry to resolve it, which fails on auth.

### Step 2: Run `falconutil patch-image`

- [ ] Patch the sample image. `--cloud-service ACI` is the closest accepted value for App Service:

<div data-sensor-tags="SENSOR_TAGS:AppService"></div>

```bash
docker run --user 0:0 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --rm {{ACR_NAME}}.azurecr.io/falcon-container:$CONTAINER_TAG \
  falconutil patch-image \
  --source-image-uri {{ACR_NAME}}.azurecr.io/aci-helloworld:latest \
  --target-image-uri {{ACR_NAME}}.azurecr.io/aci-helloworld:latest-falcon \
  --falcon-image-uri {{ACR_NAME}}.azurecr.io/falcon-container:$CONTAINER_TAG \
  --cid <FALCON_CID> \
  --image-pull-policy IfNotPresent \
  --platform linux/amd64 \
  --falconctl-opts "--tags=<SENSOR_TAGS:AppService>" \
  --cloud-service ACI
```

> **Verify:** The output ends with `Successfully built image`.

- [ ] Confirm the entrypoint was rewritten:

```bash
docker image inspect --format '{{json .Config.Entrypoint}}' {{ACR_NAME}}.azurecr.io/aci-helloworld:latest-falcon
```

> **Verify:** It prints `["/opt/CrowdStrike/rootfs/bin/falcon-entrypoint"]`. Your original command moved into `Cmd`, and `falcon-entrypoint` runs it after the sensor starts.

### Step 3: Push the patched image

- [ ] Push it to your registry:

```bash
docker push {{ACR_NAME}}.azurecr.io/aci-helloworld:latest-falcon
```

---

## 4. Create the Web App

> **What & Why:** An App Service plan is the compute you pay for; a web app is your app running on it. You create the web app on a public placeholder image first, give it an identity that can pull from your registry, and only then switch it to the patched image.

> **Costs money:** The B1 plan bills hourly while it exists, even when idle. Delete it in the cleanup section.

### Step 1: Create the plan and web app

- [ ] **Console:** Navigate to **App Services** → **Create** → **Web App**
  - Resource group: `falcon-appsvc-lab-rg`
  - Name: `{{APP_NAME}}` (must be globally unique; the web app's default domain is shown on its **Overview** page)
  - Publish: **Container**
  - Operating System: **Linux**
  - Region: `{{REGION}}`
  - Linux Plan: **Create new** → pricing plan **Basic B1**
  - On the **Container** tab, set Image source to **Other container registries**, Access type to **Public**, Registry server URL to `https://mcr.microsoft.com`, and Image and tag to `appsvc/staticsite:latest`
  - Click **Review + create** → **Create**

<details>
<summary>CLI equivalent</summary>

```bash
az appservice plan create -g falcon-appsvc-lab-rg -n falcon-appsvc-lab-plan --is-linux --sku B1 -l {{REGION}}
```

```bash
az webapp create -g falcon-appsvc-lab-rg -p falcon-appsvc-lab-plan -n {{APP_NAME}} \
  --container-image-name mcr.microsoft.com/appsvc/staticsite:latest
```

</details>

> **Heads-up:** If creation fails with `Operation cannot be completed without additional quota`, your subscription has no Basic plan quota in that region. Pick another region in the Lab Variables panel and start over.

### Step 2: Turn on the managed identity

> **Why this matters:** A system-assigned managed identity is a service principal that Azure creates for the web app and deletes with it. It is how the app proves who it is to the registry, with no password to store or rotate.

- [ ] **Console:** Navigate to your web app → **Settings** → **Identity** → **System assigned** tab → set **Status** to **On** → **Save** → **Yes**

<details>
<summary>CLI equivalent</summary>

```bash
az webapp identity assign -g falcon-appsvc-lab-rg -n {{APP_NAME}} --query principalId -o tsv
```

</details>

### Step 3: Grant the identity `AcrPull` on the registry

- [ ] **Console:** Navigate to **Container registries** → your registry → **Access control (IAM)** → **Add** → **Add role assignment**
  - Role: **AcrPull**
  - Assign access to: **Managed identity** → **Select members** → **App Service** → pick `{{APP_NAME}}`
  - Click **Review + assign**

<details>
<summary>CLI equivalent</summary>

```bash
az role assignment create \
  --assignee-object-id $(az webapp identity show -g falcon-appsvc-lab-rg -n {{APP_NAME}} --query principalId -o tsv) \
  --assignee-principal-type ServicePrincipal \
  --role AcrPull \
  --scope $(az acr show -n {{ACR_NAME}} --query id -o tsv)
```

</details>

### Step 4: Pull with the identity and switch to the patched image

- [ ] **Console:** Navigate to your web app → **Deployment** → **Deployment Center**
  - Source: **Container registry** → Registry source: **Azure Container Registry**
  - Registry: `{{ACR_NAME}}`, Image: `aci-helloworld`, Tag: `latest-falcon`
  - Authentication: **Managed identity** (system assigned)
  - Click **Save**

<details>
<summary>CLI equivalent</summary>

```bash
az webapp config set -g falcon-appsvc-lab-rg -n {{APP_NAME}} \
  --generic-configurations '{"acrUseManagedIdentityCreds": true}'
```

```bash
az webapp config container set -g falcon-appsvc-lab-rg -n {{APP_NAME}} \
  --container-image-name {{ACR_NAME}}.azurecr.io/aci-helloworld:latest-falcon \
  --container-registry-url https://{{ACR_NAME}}.azurecr.io
```

</details>

> **Note:** The CLI prints `No credential was provided` messages for the container command. That is expected, because the app pulls with its identity.

---

## 5. Verify

> **What & Why:** Confirm the container started, then confirm the sensor inside it registered with CrowdStrike.

### Step 1: Confirm the app is serving

- [ ] Request the site:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://$(az webapp show -g falcon-appsvc-lab-rg -n {{APP_NAME}} --query defaultHostName -o tsv)/
```

> **Verify:** It prints `200`. Right after the switch the site can return `503` for a minute while App Service pulls the image; retry until it answers.

### Step 2: Read the container log

- [ ] **Console:** Navigate to your web app → **Monitoring** → **App Service logs** → set **Application logging** to **File System** → **Save**
- [ ] Then **Monitoring** → **Log stream**

<details>
<summary>CLI equivalent</summary>

```bash
az webapp log config -g falcon-appsvc-lab-rg -n {{APP_NAME}} --docker-container-logging filesystem
```

```bash
az webapp log tail -g falcon-appsvc-lab-rg -n {{APP_NAME}}
```

Press Ctrl+C to stop streaming.

</details>

> **Look for:** The container starting without a restart loop, then requests answered. Logs can lag about 30 seconds. A `failed to get container group info` message from the sensor is expected here, because the sensor looks for ACI metadata that App Service does not provide.

### Step 3: Confirm the host in Falcon

- [ ] In the **Falcon console**, go to **Host setup and management** > **Host management**
- [ ] Filter **Grouping Tags** by `SensorGroupingTags/AppService` (or the tags you set)
- [ ] A **Linux** host with product type **Pod** appears within a minute or two

> **Look for:** Service provider `AZURE_CONTAINER_INSTANCES` (because of the `--cloud-service ACI` stand-in), empty pod labels, and pod IPs that read `0.0.0.0`. The host's **External IP** is one of the web app's outbound addresses. Every restart or scale-out adds another host record.

### Step 4: Troubleshooting

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| Log shows `ACRTokenRetrievalFailure` and `Forbidden` | Registry firewall blocks the pull, or `AcrPull` has not propagated | `az acr show -n {{ACR_NAME}} --query networkRuleSet.defaultAction`; `Deny` means follow section 6 |
| Log shows `ImagePullFailure` right after an identity change | Role assignment can take a few minutes to take effect | Wait, then `az webapp restart` |
| Site returns `503` and the log shows the container exiting | App crashes at start, or wrong port | Log stream; set `WEBSITES_PORT` to the app's port |
| Site returns `200` but no host in Falcon | Egress to the Falcon cloud blocked, or the unpatched image is running | `docker image inspect` the pushed tag for the `falcon-entrypoint` entrypoint |

---

## 6. Restrict Registry Network Access

> **What & Why:** Customers often restrict who can reach their registry. App Service pulls images from its own platform addresses, so a registry that only allows your corporate IPs rejects the pull. Pick the setup that matches your registry and the steps below change to fit.

<div data-choice-picker="acrnet"></div>

<div data-choice="acrnet:public">

Your registry already accepts connections from any network, so there is nothing to configure and the web app pulls as it does today. Skip to section 7, or pick **Firewall** or **Private endpoint** above to see how a restricted registry is set up.

</div>

<div data-choice="acrnet:firewall">

> **Costs money:** Registry firewall rules need a **Premium** registry, which bills at a higher rate than Standard while it exists. Delete the resource group when finished.

> **Why this matters:** A web app can use any address in its `possibleOutboundIpAddresses` list, chosen at random for each connection, and the list can grow when App Service adds new pricing tiers. That makes this option simple but brittle. Premium V4 plans return no outbound addresses at all, and a registry holds at most 200 IP rules. Use the private endpoint option for anything a customer keeps.

### Step 1: Upgrade the registry and turn the firewall on

- [ ] **Console:** Navigate to your registry → **Settings** → **Properties** → set **Pricing plan** to **Premium** → **Save**
- [ ] Then **Settings** → **Networking** → **Public access** → **Selected networks** → add your own public IP in the **Firewall** box → **Save**

<details>
<summary>CLI equivalent</summary>

```bash
az acr update -n {{ACR_NAME}} --sku Premium
```

```bash
az acr update -n {{ACR_NAME}} --default-action Deny
```

```bash
az acr network-rule add -n {{ACR_NAME}} --ip-address <MY_PUBLIC_IP>
```

</details>

> **Heads-up:** With the firewall on, your own machine can no longer push or pull unless its public IP is allowed, so add it here. Print it with `curl -s https://checkip.amazonaws.com`. Rules take a few minutes to apply.

### Step 2: Allow the web app's outbound addresses

- [ ] **Console:** Open your web app → **Settings** → **Properties** and copy the **Additional Outbound IP Addresses**. It is the same list as `possibleOutboundIpAddresses`. Then on your registry go to **Settings** → **Networking** → **Public access** and add each address in the **Firewall** box → **Save**

<details>
<summary>CLI equivalent</summary>

```bash
az webapp show -g falcon-appsvc-lab-rg -n {{APP_NAME}} --query possibleOutboundIpAddresses -o tsv \
  | tr ',' '\n' | while read -r ip; do az acr network-rule add -n {{ACR_NAME}} --ip-address "$ip" -o none; done
```

</details>

> **Verify:** `az acr show -n {{ACR_NAME}} --query 'length(networkRuleSet.ipRules)' -o tsv` grew by the number of addresses in the list.

### Step 3: Re-test with a fresh pull

- [ ] Push a new tag so App Service has to pull again, then point the app at it:

```bash
docker tag {{ACR_NAME}}.azurecr.io/aci-helloworld:latest-falcon {{ACR_NAME}}.azurecr.io/aci-helloworld:fw-test
docker push {{ACR_NAME}}.azurecr.io/aci-helloworld:fw-test
```

```bash
az webapp config container set -g falcon-appsvc-lab-rg -n {{APP_NAME}} \
  --container-image-name {{ACR_NAME}}.azurecr.io/aci-helloworld:fw-test
```

> **Verify:** Repeat section 5. The site answers `200` and the container log no longer shows `ACRTokenRetrievalFailure`, even though the registry firewall is on.

</div>

<div data-choice="acrnet:private">

> **Costs money:** The private endpoint, the Premium registry it requires, and the private DNS zone all bill while they exist. Delete the resource group when finished.

> **Why this matters:** With a private endpoint the registry gets a private IP inside your virtual network. The web app reaches it through VNet integration, so no public address has to be allowed and nothing breaks when the plan scales or moves.

### Step 1: Upgrade the registry and turn the firewall on

- [ ] **Console:** Navigate to your registry → **Settings** → **Properties** → set **Pricing plan** to **Premium** → **Save**
- [ ] Then **Settings** → **Networking** → **Public access** → **Selected networks** → add your own public IP in the **Firewall** box → **Save**

<details>
<summary>CLI equivalent</summary>

```bash
az acr update -n {{ACR_NAME}} --sku Premium
```

```bash
az acr update -n {{ACR_NAME}} --default-action Deny
```

```bash
az acr network-rule add -n {{ACR_NAME}} --ip-address <MY_PUBLIC_IP>
```

</details>

> **Heads-up:** With the firewall on, your own machine can no longer push or pull unless its public IP is allowed, so add it here. Print it with `curl -s https://checkip.amazonaws.com`. Rules take a few minutes to apply.

### Step 2: Create the virtual network and subnets

> **Why this matters:** App Service needs its own **delegated** subnet for VNet integration. Delegation reserves the subnet for App Service. The private endpoint goes in a separate subnet.

- [ ] **Console:** Navigate to **Virtual networks** → **Create**
  - Resource group: `falcon-appsvc-lab-rg`, Name: `falcon-appsvc-vnet`, Region: `{{REGION}}`
  - IP addresses: address space `10.30.0.0/16`
  - Subnet 1: `appsvc-integration`, `10.30.1.0/24`, **Subnet delegation** = `Microsoft.Web/serverFarms`
  - Subnet 2: `private-endpoints`, `10.30.2.0/24`
  - Click **Review + create** → **Create**

<details>
<summary>CLI equivalent</summary>

```bash
az network vnet create -g falcon-appsvc-lab-rg -n falcon-appsvc-vnet -l {{REGION}} \
  --address-prefixes 10.30.0.0/16 --subnet-name appsvc-integration --subnet-prefixes 10.30.1.0/24
```

```bash
az network vnet subnet update -g falcon-appsvc-lab-rg --vnet-name falcon-appsvc-vnet \
  -n appsvc-integration --delegations Microsoft.Web/serverFarms
```

```bash
az network vnet subnet create -g falcon-appsvc-lab-rg --vnet-name falcon-appsvc-vnet \
  -n private-endpoints --address-prefixes 10.30.2.0/24
```

</details>

### Step 3: Create the private DNS zone

> **Why this matters:** Without this zone, `{{ACR_NAME}}.azurecr.io` still resolves to the public address from inside the network. The zone `privatelink.azurecr.io` makes the same name resolve to the private IP.

- [ ] **Console:** Navigate to **Private DNS zones** → **Create** → Name `privatelink.azurecr.io`, resource group `falcon-appsvc-lab-rg` → **Create**
- [ ] Open the zone → **DNS Management** → **Virtual network links** → **Add** → link `falcon-appsvc-vnet`, auto-registration off

<details>
<summary>CLI equivalent</summary>

```bash
az network private-dns zone create -g falcon-appsvc-lab-rg -n privatelink.azurecr.io
```

```bash
az network private-dns link vnet create -g falcon-appsvc-lab-rg -z privatelink.azurecr.io \
  -n falcon-appsvc-vnet-link -v falcon-appsvc-vnet -e false
```

</details>

### Step 4: Create the private endpoint

- [ ] **Console:** Navigate to your registry → **Settings** → **Networking** → **Private access** → **Create a private endpoint connection**
  - Name: `falcon-acr-pe`, Region: `{{REGION}}`
  - Resource: target sub-resource **registry**
  - Virtual network: `falcon-appsvc-vnet`, Subnet: `private-endpoints`
  - Integrate with private DNS zone: **Yes**, zone `privatelink.azurecr.io`
  - Click **Create**

<details>
<summary>CLI equivalent</summary>

```bash
az network private-endpoint create -g falcon-appsvc-lab-rg -n falcon-acr-pe -l {{REGION}} \
  --vnet-name falcon-appsvc-vnet --subnet private-endpoints \
  --private-connection-resource-id $(az acr show -n {{ACR_NAME}} --query id -o tsv) \
  --group-id registry --connection-name falcon-acr-pe-conn
```

```bash
az network private-endpoint dns-zone-group create -g falcon-appsvc-lab-rg \
  --endpoint-name falcon-acr-pe -n default --private-dns-zone privatelink.azurecr.io --zone-name acr
```

</details>

> **Verify:** `az network private-dns record-set a list -g falcon-appsvc-lab-rg -z privatelink.azurecr.io --query '[].{n:name,ip:aRecords[0].ipv4Address}' -o table` lists `{{ACR_NAME}}` and `{{ACR_NAME}}.{{REGION}}.data` with `10.30.2.x` addresses.

### Step 5: Connect the web app and send image pulls through the network

- [ ] **Console:** Navigate to your web app → **Settings** → **Networking** → **Outbound traffic configuration** → **Virtual network integration** → **Add virtual network integration** → `falcon-appsvc-vnet` / `appsvc-integration` → **Connect**

<details>
<summary>CLI equivalent</summary>

```bash
az webapp vnet-integration add -g falcon-appsvc-lab-rg -n {{APP_NAME}} \
  --vnet falcon-appsvc-vnet --subnet appsvc-integration
```

</details>

> **Why this matters:** Integration routes your app's own outbound calls. Image pulls are made by the platform before your app starts, so they are controlled by a separate **image pull** routing setting that is off by default.

- [ ] **Console:** On the same **Virtual network integration** page, under **Configuration routing**, check the container image pull option → **Apply**

<details>
<summary>CLI equivalent</summary>

```bash
az resource update -g falcon-appsvc-lab-rg -n {{APP_NAME}} --resource-type "Microsoft.Web/sites" \
  --set properties.outboundVnetRouting.imagePullTraffic=true
```

</details>

> **Verify:** `az resource show -g falcon-appsvc-lab-rg -n {{APP_NAME}} --resource-type Microsoft.Web/sites --query properties.outboundVnetRouting` shows `imagePullTraffic` as `true`.

### Step 6: Re-test with a fresh pull

- [ ] Push a new tag so App Service has to pull again, then point the app at it:

```bash
docker tag {{ACR_NAME}}.azurecr.io/aci-helloworld:latest-falcon {{ACR_NAME}}.azurecr.io/aci-helloworld:pe-test
docker push {{ACR_NAME}}.azurecr.io/aci-helloworld:pe-test
```

```bash
az webapp config container set -g falcon-appsvc-lab-rg -n {{APP_NAME}} \
  --container-image-name {{ACR_NAME}}.azurecr.io/aci-helloworld:pe-test
```

> **Verify:** Repeat section 5. The site answers `200` and the container log no longer shows `ACRTokenRetrievalFailure`, even though the registry firewall is on.

</div>

---

## 7. Cleanup

> **Destructive:** This deletes the resource group and everything in it: the registry and its images, the web app, the plan, the virtual network, and the private endpoint. Run it only when you are finished.

### Step 1: Delete the resource group

- [ ] **Console:** Navigate to **Resource groups** → `falcon-appsvc-lab-rg` → **Delete resource group** → type the name to confirm

<details>
<summary>CLI equivalent</summary>

```bash
az group delete --name falcon-appsvc-lab-rg --yes --no-wait
```

</details>

> **Note:** Host entries stay in the Falcon console for a while after the container is gone.

---

## 8. Challenges

### Challenge 1: Patch an app that has its own startup command

**Scenario:** Your app needs a **Startup Command** set on the web app, for example `node /usr/src/app/index.js`. Show whether the sensor still starts.

<details>
<summary>Hint</summary>

Set the command with `az webapp config set --startup-file`, restart, then read the container log for the sensor's `Wait status of the falcon-sensor` line and look for the host in Falcon.

</details>

<details>
<summary>Solution</summary>

```bash
az webapp config set -g falcon-appsvc-lab-rg -n {{APP_NAME}} --startup-file "node /usr/src/app/index.js"
az webapp restart -g falcon-appsvc-lab-rg -n {{APP_NAME}}
```

The sensor still starts and the host registers. Unlike `--command-line` on ACI, a Startup Command does not replace the Falcon entrypoint, so you do not need to prepend `/opt/CrowdStrike/rootfs/bin/falcon-entrypoint`.

</details>

### Challenge 2: Use a user-assigned identity

**Scenario:** Your security team forbids system-assigned identities because the role assignment would be lost when the web app is recreated. Switch the lab to a user-assigned managed identity.

<details>
<summary>Hint</summary>

Create the identity with `az identity create`, assign it to the web app, grant it `AcrPull`, then set `acrUserManagedIdentityID` to its client ID in the web app's site configuration.

</details>

<details>
<summary>Solution</summary>

```bash
az identity create -g falcon-appsvc-lab-rg -n falcon-appsvc-pull-id
az webapp identity assign -g falcon-appsvc-lab-rg -n {{APP_NAME}} \
  --identities $(az identity show -g falcon-appsvc-lab-rg -n falcon-appsvc-pull-id --query id -o tsv)
az role assignment create --assignee-object-id $(az identity show -g falcon-appsvc-lab-rg -n falcon-appsvc-pull-id --query principalId -o tsv) \
  --assignee-principal-type ServicePrincipal --role AcrPull --scope $(az acr show -n {{ACR_NAME}} --query id -o tsv)
az webapp config set -g falcon-appsvc-lab-rg -n {{APP_NAME}} \
  --generic-configurations "{\"acrUseManagedIdentityCreds\": true, \"acrUserManagedIdentityID\": \"$(az identity show -g falcon-appsvc-lab-rg -n falcon-appsvc-pull-id --query clientId -o tsv)\"}"
```
</details>

---

## Quick Reference

| Action | Console Path | CLI Command |
|--------|-------------|-------------|
| Copy the sensor into ACR | (script only) | `falcon-container-sensor-pull.sh -t falcon-container --platform x86_64 --copy <registry>` |
| Patch an image | (local Docker) | `falconutil patch-image ... --cloud-service ACI` |
| Enable the web app identity | Web app → **Identity** | `az webapp identity assign -g <rg> -n <app>` |
| Allow the identity to pull | Registry → **Access control (IAM)** | `az role assignment create --role AcrPull ...` |
| Pull with the identity | Web app → **Deployment Center** | `az webapp config set --generic-configurations '{"acrUseManagedIdentityCreds": true}'` |
| Set the image | Web app → **Deployment Center** | `az webapp config container set --container-image-name <image>` |
| Read container logs | Web app → **Log stream** | `az webapp log config ... --docker-container-logging filesystem`, then `az webapp log tail -g <rg> -n <app>` |
| Allow a firewalled registry | Registry → **Networking** | `az acr network-rule add -n <acr> --ip-address <ip>` |
| Pull through a private network | Web app → **Networking** | `az webapp vnet-integration add` + `outboundVnetRouting.imagePullTraffic=true` |

</div>
