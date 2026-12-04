# Falcon Sensor on Google Cloud Run — Image-Embedded (falconutil patch-image)

Embed the CrowdStrike Falcon Container Sensor into your application image with `falconutil patch-image`, push it to Artifact Registry, and deploy it to Cloud Run. Patch from your own terminal, or from a GitHub Actions pipeline.

> **Note:** Patching adds the sensor to your image and some start-up time to each cold start, because the sensor initializes before your app. Setting minimum instances to 1 avoids cold starts on the first request but bills while idle.

> **Prerequisites:**
>
> - GCP project with <span data-tip="Billing must be enabled on the project for Artifact Registry and Cloud Run. Run gcloud auth list; it should show your account. The steps enable the APIs for you.">billing</span> and the `gcloud` CLI authenticated
> - Docker <span data-tip="Runs falconutil locally. docker info should print server details, not an error; start Docker Desktop if it fails. The sensor pull script also needs jq and curl; jq --version should print a version.">installed and running</span>, plus `jq` and `curl`
> - GCP permissions to deploy to Cloud Run
>
>   <details>
>   <summary>Show required permissions</summary>
>
>   Owner, or grant these roles:
>
>   - `roles/serviceusage.serviceUsageAdmin`
>   - `roles/artifactregistry.admin`
>   - `roles/run.admin`
>   - `roles/iam.serviceAccountUser`
>   - `roles/logging.viewer`
>   - `roles/iam.workloadIdentityPoolAdmin` (pipeline option only)
>   - `roles/iam.serviceAccountAdmin` (pipeline option only)
>   - `roles/browser` (pipeline option only)
>
>   </details>
>
> - CrowdStrike Falcon API credentials (Client ID + Secret)
>   - <span data-tip="Only used once to copy the sensor image into your Artifact Registry.">Scopes to pull images</span>:
>     - **Sensor Download** (Read)
>     - **Falcon Images Download** (Read)
> - CrowdStrike <span data-tip="Use the full Customer ID including the checksum suffix. The tip below shows where to find it.">CID</span> (with checksum)
> - **Quick Deploy:** your <span data-tip="The patch reads your image from the same Artifact Registry repository the sensor is copied into. It must be built for linux/amd64 (an Apple Silicon arm64-only image fails to pull) and listen on the port you give Cloud Run, usually 8080.">app image in Artifact Registry</span>
> - **Quick Deploy, pipeline option:** <span data-tip="Any CI works; the steps use GitHub Actions with Workload Identity Federation, so no keys are stored in the repository.">GitHub repository</span> with Actions enabled
> - **Full Lab:** nothing else; the lab creates the repository, sample app, and service. Section 7 (optional) needs a GitHub repository

> **Tip:** Where to find your Falcon credentials:
>
> - **CID (with checksum):** in the Falcon console, go to **Host setup and management** > **Deploy** > **Sensor downloads** and copy the **Customer ID** from the right panel. Direct link: [US-1](https://falcon.crowdstrike.com/sensor-downloads/all) | [US-2](https://falcon.us-2.crowdstrike.com/sensor-downloads/all) | [EU-1](https://falcon.eu-1.crowdstrike.com/sensor-downloads/all). On GovCloud, open the same page on your GovCloud console host.
> - **API client:** go to **Support and resources** > **Client Management** > **API Clients** > **Create API client**. Copy the client secret right away; the console shows it only once.

> **Warning:** The sensor is built into the image, so deploying Cloud Run from source code (a repository or buildpacks) and Cloud Run on Anthos are not supported. Deploy a patched container image.

> **Warning:** **Is the service managed by Terraform or another IaC tool?** Its next apply goes back to the unpatched image and first generation, and the sensor disappears. Change the image and the execution environment in the source, and in Quick Deploy set **Run it from** to **CI pipeline**.

## Reference Docs

| Source | Link |
| ------ | ---- |
| Deploy Falcon Container Sensor for Linux on Google Cloud Run | https://docs.crowdstrike.com/r/en-US/iopiipqy/p6af9353 |
| Deploy Falcon Container Sensor for Linux Embedded in a Container Image | https://docs.crowdstrike.com/r/en-US/iopiipqy/k58f1a5e |
| falcon-container-sensor-pull script | https://github.com/CrowdStrike/falcon-scripts/tree/main/bash/containers/falcon-container-sensor-pull |
| Cloud Run execution environments | https://docs.cloud.google.com/run/docs/configuring/execution-environments |
| Artifact Registry Docker repositories | https://docs.cloud.google.com/artifact-registry/docs/docker |
| Workload Identity Federation for GitHub Actions | https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines |

---

## Core Concepts

Cloud Run is a serverless container platform: no host access, no kernel modules, no DaemonSets. The only way to run the Falcon sensor there is to build it into the container image with `falconutil patch-image`, then deploy that image.

- **Patched image** — your app plus the sensor under `/opt/CrowdStrike`. The entrypoint becomes `falcon-entrypoint`, which starts the sensor and then your original command.
- **Artifact Registry** — Google Cloud's private image registry. A **repository** holds images, and Cloud Run pulls the patched image from it.
- **Second generation (gen2)** — the Cloud Run execution environment the sensor requires. If you leave a service's generation unspecified, Cloud Run picks one for you, so set it explicitly. Cloud Run jobs always use gen2.
- **Workload Identity Federation** (pipeline option) — lets a GitHub Actions run act as a Google service account with a short-lived token, so no key file is stored anywhere.

Patched images get a `-falcon` suffix (`nginx:1.0` becomes `nginx:1.0-falcon`), and you deploy only the `-falcon` tag. The sensor image is copied into your own repository first, so patching never needs CrowdStrike registry access.

```
CLOUD RUN EMBEDDED SENSOR — ARCHITECTURE
Your terminal or CI runner (Docker)
Falcon Container Image: falconutil + sensor runtime
falconutil patch-image: app:1.0 -> app:1.0-falcon (CLOUDRUN)
docker push app:1.0-falcon
Google Artifact Registry: app:1.0 | app:1.0-falcon | falcon-container
Google Cloud Run (gen2): falcon-sensor + your app
CrowdStrike Cloud — Telemetry
```

| Flag | Purpose |
| ---- | ------- |
| `--source-image-uri` | The unpatched app image to read |
| `--target-image-uri` | Where to write the patched image (`-falcon` suffix) |
| `--falcon-image-uri` | The Falcon sensor image (contains `falconutil` and the sensor) |
| `--cid` | Your CID with checksum |
| `--cloud-service` | `CLOUDRUN`, so the sensor reports Cloud Run metadata |
| `--falconctl-opts` | Sensor options, such as `"--tags=..."` grouping tags |
| `--image-pull-policy` | `IfNotPresent` patches from your local Docker cache |

---

## Deployment Steps

<div data-mode="guide">

Steps 1 to 3 are one-time setup from your terminal. Then choose where patching runs:

<div data-choice-picker="runfrom"></div>

### 1. Set your values

<div data-fill-fields="FALCON_CID:CID (with checksum),FALCON_CLIENT_ID:API client ID,FALCON_CLIENT_SECRET:API client secret,PROJECT_ID:GCP project ID,REGION:Region,REPO_NAME:Artifact Registry repository,SERVICE_NAME:Cloud Run service name,APP_IMAGE:App image (name:tag)" data-fill-derive="REGISTRY=<REGION>-docker.pkg.dev/<PROJECT_ID>/<REPO_NAME>"></div>

The pull script reads the API client from the environment, never a flag, so the secret stays out of process lists and logs:

```bash
export FALCON_CLIENT_ID="<FALCON_CLIENT_ID>"
export FALCON_CLIENT_SECRET="<FALCON_CLIENT_SECRET>"
```

<div data-choice="runfrom:pipeline">

> **Tip:** The secret is only used in this one-time setup from your terminal. The pipeline reads the sensor from your Artifact Registry, so it never needs the API client.

</div>

### 2. Prepare Artifact Registry

Enable the APIs the guide uses:

```bash
gcloud services enable artifactregistry.googleapis.com run.googleapis.com --project=<PROJECT_ID>
```

<div data-choice="runfrom:pipeline">

The pipeline option also needs the APIs Workload Identity Federation relies on:

```bash
gcloud services enable iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com cloudresourcemanager.googleapis.com --project=<PROJECT_ID>
```

</div>

Create the Docker repository (this skips it if it already exists):

```bash
gcloud artifacts repositories describe <REPO_NAME> --location=<REGION> --project=<PROJECT_ID> >/dev/null 2>&1 \
  || gcloud artifacts repositories create <REPO_NAME> --repository-format=docker --location=<REGION> --project=<PROJECT_ID>
```

Log Docker in to Artifact Registry so it can push and pull:

```bash
gcloud auth configure-docker <REGION>-docker.pkg.dev --quiet
```

### 3. Copy the sensor image into Artifact Registry

Pick the Falcon cloud your CID belongs to. `--platform x86_64` copies a single-architecture image, which is what Cloud Run runs. The script adds the image name itself, so the copy lands in `<REGISTRY>/falcon-container`:

<div data-choice-picker="falconcloud"></div>

<div data-choice="falconcloud:commercial">

```bash
curl -sSL https://raw.githubusercontent.com/CrowdStrike/falcon-scripts/refs/heads/main/bash/containers/falcon-container-sensor-pull/falcon-container-sensor-pull.sh | bash -s -- \
  -t falcon-container --platform x86_64 --copy <REGISTRY>
```

</div>

<div data-choice="falconcloud:govcloud-1">

```bash
curl -sSL https://raw.githubusercontent.com/CrowdStrike/falcon-scripts/refs/heads/main/bash/containers/falcon-container-sensor-pull/falcon-container-sensor-pull.sh | bash -s -- \
  -t falcon-container --platform x86_64 --region us-gov-1 --copy <REGISTRY>
```

</div>

<div data-choice="falconcloud:govcloud-2">

```bash
curl -sSL https://raw.githubusercontent.com/CrowdStrike/falcon-scripts/refs/heads/main/bash/containers/falcon-container-sensor-pull/falcon-container-sensor-pull.sh | bash -s -- \
  -t falcon-container --platform x86_64 --region us-gov-2 --copy <REGISTRY>
```

</div>

> **Verify:** The last line says `Image copied to: <REGISTRY>/falcon-container:<tag>`.

`--copy` keeps the sensor's tag, which is not known in advance, so read it back and export it:

```bash
export CONTAINER_TAG=$(gcloud artifacts docker images list <REGISTRY>/falcon-container --include-tags --sort-by=~updateTime --limit=1 --format='value(tags[0])')
echo "CONTAINER_TAG: $CONTAINER_TAG"
```

> **Verify:** `CONTAINER_TAG` prints a version such as `8.13.0-8303`. Empty output means the copy failed or the repository path is wrong; re-run the previous command and read its last lines. You can also take the tag from its `Image copied to:` line.

<div data-choice="runfrom:local">

### 4. Pull the sensor and your app image as amd64

`falconutil` patches from your local Docker cache. The sensor copy in step 3 leaves a multi-architecture alias in your local Docker, so remove it and pull a concrete amd64 image. Otherwise the patch tries to re-resolve the image against the registry and fails to authenticate.

```bash
docker rmi <REGISTRY>/falcon-container:$CONTAINER_TAG 2>/dev/null
docker pull --platform linux/amd64 <REGISTRY>/falcon-container:$CONTAINER_TAG
```

```bash
docker pull --platform linux/amd64 <REGISTRY>/<APP_IMAGE>
```

### 5. Patch your application image

`falconutil` runs inside the sensor container and reads and writes images through the mounted Docker socket. `--falconctl-opts` bakes in the sensor grouping tags.

<div data-sensor-tags="SENSOR_TAGS:CloudRun"></div>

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
  --falconctl-opts "--tags=<SENSOR_TAGS:CloudRun>" \
  --cloud-service CLOUDRUN
```

> **Verify:** The last line says `Successfully built image`.

Confirm the entrypoint was rewritten:

```bash
docker image inspect --format '{{json .Config.Entrypoint}}' <REGISTRY>/<APP_IMAGE>-falcon
```

> **Verify:** It prints `["/opt/CrowdStrike/rootfs/bin/falcon-entrypoint"]`.

> **Heads-up:** `--cloud-service` needs sensor 7.22 or later. On an older sensor, run `falconutil patch-image cloudrun` with the same flags except `--cloud-service`.

### 6. Push the patched image

Your Docker login from step 2 handles the push.

```bash
docker push <REGISTRY>/<APP_IMAGE>-falcon
```

</div>

<div data-choice="runfrom:pipeline">

### 4. Give the pipeline access

The workflow signs in to Google Cloud with Workload Identity Federation, so no key file is stored in your repository. These steps use GitHub Actions; any CI follows the same flow. Enter your repository:

<div data-fill-fields="GITHUB_REPO:GitHub repository (owner/name)"></div>

Create a service account for the pipeline. A <span data-tip="A service account is a Google identity for software, not a person. The workflow acts as this account, so it needs only the permissions patching requires.">service account</span> is the identity the workflow acts as:

```bash
gcloud iam service-accounts create falcon-patch-pipeline --display-name="Falcon patch pipeline" --project=<PROJECT_ID>
```

Let it push and pull images in your repository. `roles/artifactregistry.writer` includes read, so one role covers the sensor, your app image, and the patched image:

```bash
gcloud artifacts repositories add-iam-policy-binding <REPO_NAME> --location=<REGION> --project=<PROJECT_ID> \
  --member="serviceAccount:falcon-patch-pipeline@<PROJECT_ID>.iam.gserviceaccount.com" \
  --role="roles/artifactregistry.writer"
```

Create the workload identity pool and a provider that trusts GitHub. The attribute condition limits it to your repository:

```bash
gcloud iam workload-identity-pools create github-pool --location=global --project=<PROJECT_ID> --display-name="GitHub Actions"
```

```bash
gcloud iam workload-identity-pools providers create-oidc github --location=global --project=<PROJECT_ID> \
  --workload-identity-pool=github-pool \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository=='<GITHUB_REPO>'"
```

Allow runs from your repository to act as the service account. This grants other identities permission to impersonate it, which is different from giving the account a role:

```bash
gcloud iam service-accounts add-iam-policy-binding falcon-patch-pipeline@<PROJECT_ID>.iam.gserviceaccount.com --project=<PROJECT_ID> \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/$(gcloud projects describe <PROJECT_ID> --format='value(projectNumber)')/locations/global/workloadIdentityPools/github-pool/attribute.repository/<GITHUB_REPO>"
```

Print the provider name the workflow needs:

```bash
gcloud iam workload-identity-pools providers describe github --location=global --workload-identity-pool=github-pool --project=<PROJECT_ID> --format='value(name)'
```

In your repository, go to **Settings** > **Secrets and variables** > **Actions**. Under **Variables** add `WIF_PROVIDER` with that printed value and `WIF_SERVICE_ACCOUNT` with `falcon-patch-pipeline@<PROJECT_ID>.iam.gserviceaccount.com`. Under **Secrets** add `FALCON_CID` with your CID including the checksum.

> **Heads-up:** If a run fails with `unauthorized_client` or `The given credential is rejected by the attribute condition`, the repository in the provider condition does not match the one running the workflow. Check the `owner/name` spelling.

### 5. Patch and push the image in the workflow

The workflow pulls the sensor from your Artifact Registry (copied in step 3), patches your app image, and pushes the `-falcon` tag. Save this as `.github/workflows/falconutil-cloudrun.yml`, then commit and push it to your default branch:

<div data-sensor-tags="SENSOR_TAGS:CloudRun"></div>

```yaml
name: falconutil-cloudrun
on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  patch-and-push:
    runs-on: ubuntu-latest
    env:
      REGISTRY: <REGISTRY>
      APP_IMAGE: <APP_IMAGE>
    steps:
      - uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.WIF_PROVIDER }}
          service_account: ${{ vars.WIF_SERVICE_ACCOUNT }}
      - uses: google-github-actions/setup-gcloud@v3
      - name: Log Docker in to Artifact Registry
        run: gcloud auth configure-docker <REGION>-docker.pkg.dev --quiet
      - name: Find the newest sensor tag
        run: |
          tag=$(gcloud artifacts docker images list $REGISTRY/falcon-container \
            --include-tags --sort-by=~updateTime --limit=1 --format='value(tags[0])')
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
            --falconctl-opts "--tags=<SENSOR_TAGS:CloudRun>" \
            --cloud-service CLOUDRUN
      - name: Push the patched image
        run: docker push $REGISTRY/$APP_IMAGE-falcon
```

> **Tip:** The workflow patches from the unpatched tag every run, so a new app build or a newer sensor is picked up by re-running it. Cloud Run pins the image by digest when it deploys, so deploy again (step 7) after each run to roll the new image out.

### 6. Run the workflow

In your repository open the **Actions** tab, select **falconutil-cloudrun**, then **Run workflow**.

> **Heads-up:** If **Run workflow** is missing, the workflow file is not on your default branch yet.

> **Verify:** The patch step ends with `Successfully built image` and the push step uploads the `-falcon` tag. Confirm it in the console under **Artifact Registry** > your repository.

</div>

### 7. Deploy the patched image to Cloud Run

`--execution-environment=gen2` is required: the sensor does not run on first generation. `--no-allow-unauthenticated` keeps the service private, so only callers with a Google identity token can reach it. Cloud Run pulls from Artifact Registry in the same project with its Google-managed service agent, so no registry credentials are passed.

> **Note:** Open **Additional settings** below for a warm instance, an app name, and `io_uring`. The command updates to match.

<div data-deploy-options="warm,appname,iouring"></div>

```bash
gcloud run deploy <SERVICE_NAME> \
  --image=<REGISTRY>/<APP_IMAGE>-falcon \
  --region=<REGION> --project=<PROJECT_ID> \
  --port=<PORT:8080> \
  --execution-environment=gen2 \
  --min-instances=1 \ #@opt=warm
  --set-env-vars=CS_APP_NAME=<APP_NAME> \ #@opt=appname
  --set-env-vars=__CS_ENABLE_IO_URING_SYSCALLS=true \ #@opt=iouring
  --no-allow-unauthenticated
```

> **Warning:** On an existing service these flags overwrite its port and public access settings. Replace them with your service's current values if they differ. Second generation also needs at least 512 MiB of memory, so add `--memory=512Mi` if your service uses less.

> **Heads-up:** If the deploy fails with `container failed to start and listen on the port`, the port does not match what your app listens on, or a container command replaced the Falcon entrypoint (see the table below).

> **Heads-up:** If the deploy fails with `iam.serviceaccounts.actAs` and a service account named `<PROJECT_NUMBER>-compute`, the project has no Compute Engine default service account yet. Run `gcloud services enable compute.googleapis.com --project=<PROJECT_ID>` and retry.

<details>
<summary>Other parameters you can add</summary>

| Setting | When to use it |
| ------- | -------------- |
| `--command` / `--args` | Your app needs a custom start command. Begin the command with `/opt/CrowdStrike/rootfs/bin/falcon-entrypoint` or the sensor will not start |
| `--allow-unauthenticated` (in place of `--no-allow-unauthenticated`) | Public service for a demo. Your organization may block public services by policy |

</details>

### 8. Verify

Call the service with an identity token to trigger a request, then read the service URL back:

```bash
curl -s -H "Authorization: Bearer $(gcloud auth print-identity-token)" $(gcloud run services describe <SERVICE_NAME> --region=<REGION> --project=<PROJECT_ID> --format='value(status.url)')
```

> **Verify:** The response is your app's output. A `403` means no token was accepted or your identity lacks `roles/run.invoker` on the service; grant the role. A `401` means the token is malformed, so run `gcloud auth login`. A `503` means the container did not answer; read the log below.

Read the container log for the sensor starting before your app:

```bash
gcloud run services logs read <SERVICE_NAME> --region=<REGION> --project=<PROJECT_ID> --limit=50
```

> **Look for:** Sensor start-up lines first, then your app's own start-up output. A container that exits and fails its health check usually means the service is on first generation.

Then confirm the sensor registered. In the **Falcon console**, go to **Cloud security** > **Assets** > **Kubernetes and containers inventory**, open **Pods**, and filter by **PodName** with your service name. Open the **Containers** count.

> **Look for:** A container with a populated **Host ID**. The sensor registers within a couple of minutes of an instance starting. If nothing appears after a few minutes, send another request to start an instance.

### 9. Roll back (optional)

Cloud Run keeps every revision. Send all traffic back to the revision that ran before the patched one. List revisions to find it:

```bash
gcloud run revisions list --service=<SERVICE_NAME> --region=<REGION> --project=<PROJECT_ID>
```

> **Look for:** The newest revision is the first row. The one before the patched deploy is the row below it; copy its name for the next command.

```bash
gcloud run services update-traffic <SERVICE_NAME> --region=<REGION> --project=<PROJECT_ID> --to-revisions=<PREVIOUS_REVISION>=100
```

> **Note:** Rolling back does not delete the patched revision or the `-falcon` image. Traffic stays pinned to the revision you chose. To protect the service again, send traffic back to the newest revision:

```bash
gcloud run services update-traffic <SERVICE_NAME> --region=<REGION> --project=<PROJECT_ID> --to-latest
```

<div data-choice="runfrom:local">

### 10. Upgrade the sensor later

A patched image keeps the sensor version it was built with. To move to a newer sensor, repeat steps 3 to 7: copy the new sensor, patch your original image again, push, and deploy.

</div>

### 11. Clean up (optional)

Deletes the service and the patched image. Run the service delete only if you created the service for this test; for an existing service, use step 9 to roll back instead.

```bash
gcloud run services delete <SERVICE_NAME> --region=<REGION> --project=<PROJECT_ID> --quiet
```

```bash
gcloud artifacts docker images delete <REGISTRY>/<APP_IMAGE>-falcon --delete-tags --quiet
```

<div data-choice="runfrom:pipeline">

Delete the pipeline identities, then the `falconutil-cloudrun` workflow file, the `WIF_PROVIDER` and `WIF_SERVICE_ACCOUNT` variables, and the `FALCON_CID` secret from your repository:

```bash
gcloud iam workload-identity-pools delete github-pool --location=global --project=<PROJECT_ID> --quiet
```

```bash
gcloud iam service-accounts delete falcon-patch-pipeline@<PROJECT_ID>.iam.gserviceaccount.com --project=<PROJECT_ID> --quiet
```

> **Note:** A deleted pool keeps its name for 30 days. To re-run sooner, use a different pool name, or restore it:

```bash
gcloud iam workload-identity-pools undelete github-pool --location=global --project=<PROJECT_ID>
```

</div>

> **Note:** Host entries stay in the Falcon console for a while after the instances are gone. The Artifact Registry repository and the `falcon-container` sensor image stay.

</div>

<div data-mode="lab">

## 1. Set Up Google Cloud and Artifact Registry

> **What & Why:** Everything in this lab runs in one Google Cloud project, and the images live in one Artifact Registry repository. Cloud Run pulls the patched image from there.

> **Why this matters:** A Google Cloud **project** is the container for your resources and billing. APIs are off by default in a project, so a first command can fail with `API has not been used`. Step 2 turns on the ones this lab needs.

### Step 1: Sign in and choose your project

<div data-lab-variables></div>

- [ ] [Install the `gcloud` CLI](https://docs.cloud.google.com/sdk/docs/install) if you do not have it, then sign in:

```bash
gcloud auth login
```

- [ ] List your projects and note the project ID. If you have none, use the project picker at the top of the console to create one, then link billing:

```bash
gcloud projects list
```

- [ ] Enter your project ID in the Lab Variables panel above; every command and console value below reuses it. Then select the project:

```bash
gcloud config set project {{GCP_PROJECT_ID}}
```

> **Heads-up:** The project needs billing enabled before Artifact Registry and Cloud Run work. If a command says billing is not enabled, link a billing account in **Billing** in the console.

> **Verify:** `gcloud config get-value project` prints your project ID.

### Step 2: Enable the APIs

- [ ] **Console:** Navigate to **APIs & Services** → **Enable APIs and services** → search for and enable **Artifact Registry API** and **Cloud Run Admin API**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud services enable artifactregistry.googleapis.com run.googleapis.com --project={{GCP_PROJECT_ID}}
```

</details>

### Step 3: Create the Artifact Registry repository

> **What & Why:** A repository is a private folder of images inside the registry. This one holds your app image, the Falcon sensor image, and the patched image.

- [ ] **Console:** Navigate to **Artifact Registry** → **Repositories** → **Create repository**
  - Name: `{{REPO_NAME}}`
  - Format: **Docker**
  - Mode: **Standard**
  - Location type: **Region**, Region: `{{REGION}}`
  - Click **Create**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud artifacts repositories create {{REPO_NAME}} --repository-format=docker --location={{REGION}} --project={{GCP_PROJECT_ID}}
```

</details>

- [ ] Log Docker in to Artifact Registry so it can push and pull:

```bash
gcloud auth configure-docker {{REGION}}-docker.pkg.dev --quiet
```

> **Verify:** The output ends with `Docker configuration file updated`, or says the registry is already configured.

---

## 2. Push a Sample App Image

> **What & Why:** This is the unpatched image a dev team would produce: working, but with no sensor. You patch it in section 4.

> **Why this matters:** Cloud Run sends traffic to the port your container listens on, `8080` by default. The stock nginx image listens on `80`, so the sample changes it.

### Step 1: Build the image

- [ ] Create a working folder:

```bash
mkdir -p falcon-cloudrun-sample && cd falcon-cloudrun-sample
```

- [ ] Create a Dockerfile for a small nginx app that listens on 8080:

```bash
cat > Dockerfile <<'DOCKERFILE'
FROM nginx:1.27-alpine
RUN sed -i 's/80;/8080;/' /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
DOCKERFILE
```

- [ ] Create the page it serves:

```bash
echo "<h1>Falcon Lab - Cloud Run</h1>" > index.html
```

- [ ] Build it as amd64, which is what Cloud Run runs:

```bash
docker build --platform linux/amd64 -t {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/nginx:1.0 .
```

### Step 2: Push the image

- [ ] Push it to your repository:

```bash
docker push {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/nginx:1.0
```

- [ ] **Verify in Console:** Navigate to **Artifact Registry** → **Repositories** → `{{REPO_NAME}}` and confirm `nginx` with tag `1.0`.

---

## 3. Copy the Falcon Container Sensor into Artifact Registry

> **What & Why:** `falconutil` ships inside the Falcon Container Sensor image. Copying it into your repository as single-arch amd64 gives you a concrete image to patch from, and keeps patching off CrowdStrike's registry.

### Step 1: Enter your Falcon credentials

- [ ] Enter your values (see the credentials tip near the top). Create the API client with the **Sensor Download** (Read) and **Falcon Images Download** (Read) scopes:

<div data-fill-fields="FALCON_CID:CID (with checksum),FALCON_CLIENT_ID:API client ID,FALCON_CLIENT_SECRET:API client secret"></div>

- [ ] Export the API client. It travels only through the environment, never a flag, and the secret field above is masked and never saved in your browser:

```bash
export FALCON_CLIENT_ID="<FALCON_CLIENT_ID>"
export FALCON_CLIENT_SECRET="<FALCON_CLIENT_SECRET>"
```

### Step 2: Copy the sensor

- [ ] Pick the Falcon cloud your CID belongs to. `--platform x86_64` copies a single-architecture image, which is what Cloud Run runs:

<div data-choice-picker="falconcloud"></div>

<div data-choice="falconcloud:commercial">

```bash
curl -sSL https://raw.githubusercontent.com/CrowdStrike/falcon-scripts/refs/heads/main/bash/containers/falcon-container-sensor-pull/falcon-container-sensor-pull.sh | bash -s -- \
  -t falcon-container --platform x86_64 --copy {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}
```

</div>

<div data-choice="falconcloud:govcloud-1">

```bash
curl -sSL https://raw.githubusercontent.com/CrowdStrike/falcon-scripts/refs/heads/main/bash/containers/falcon-container-sensor-pull/falcon-container-sensor-pull.sh | bash -s -- \
  -t falcon-container --platform x86_64 --region us-gov-1 --copy {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}
```

</div>

<div data-choice="falconcloud:govcloud-2">

```bash
curl -sSL https://raw.githubusercontent.com/CrowdStrike/falcon-scripts/refs/heads/main/bash/containers/falcon-container-sensor-pull/falcon-container-sensor-pull.sh | bash -s -- \
  -t falcon-container --platform x86_64 --region us-gov-2 --copy {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}
```

</div>

> **Look for:** `Image copied to: .../falcon-container:<version>` on the last line.

- [ ] Read back the tag. It is discovered at run time, so it is exported:

```bash
export CONTAINER_TAG=$(gcloud artifacts docker images list {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/falcon-container --include-tags --sort-by=~updateTime --limit=1 --format='value(tags[0])')
echo "CONTAINER_TAG: $CONTAINER_TAG"
```

- [ ] **Verify in Console:** **Artifact Registry** → `{{REPO_NAME}}` shows `falcon-container` and `nginx`.

---

## 4. Patch and Push the App Image

> **What & Why:** `falconutil patch-image` copies the sensor into your app image and rewrites the entrypoint so the sensor starts first. It runs on your local Docker, so there is no cloud console step.

### Step 1: Pull both images as amd64

- [ ] Replace the multi-architecture alias that the sensor copy left in your local Docker with a concrete amd64 image:

```bash
docker rmi {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/falcon-container:$CONTAINER_TAG 2>/dev/null
docker pull --platform linux/amd64 {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/falcon-container:$CONTAINER_TAG
```

- [ ] And of the app image:

```bash
docker pull --platform linux/amd64 {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/nginx:1.0
```

> **Why this matters:** `--image-pull-policy IfNotPresent` only matches a single-arch local image. If Docker held a multi-arch index, `falconutil` would go back to the registry to resolve it, and fail on authentication.

### Step 2: Run `falconutil patch-image`

- [ ] Patch the sample image. `--cloud-service CLOUDRUN` tells the sensor to collect Cloud Run metadata:

<div data-sensor-tags="SENSOR_TAGS:CloudRun"></div>

```bash
docker run --user 0:0 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --rm {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/falcon-container:$CONTAINER_TAG \
  falconutil patch-image \
  --source-image-uri {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/nginx:1.0 \
  --target-image-uri {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/nginx:1.0-falcon \
  --falcon-image-uri {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/falcon-container:$CONTAINER_TAG \
  --cid <FALCON_CID> \
  --image-pull-policy IfNotPresent \
  --platform linux/amd64 \
  --falconctl-opts "--tags=<SENSOR_TAGS:CloudRun>" \
  --cloud-service CLOUDRUN
```

> **Verify:** The output ends with `Successfully built image`.

- [ ] Confirm the entrypoint was rewritten:

```bash
docker image inspect --format 'Entrypoint={{json .Config.Entrypoint}}' {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/nginx:1.0-falcon
```

> **Verify:** It prints `["/opt/CrowdStrike/rootfs/bin/falcon-entrypoint"]`. Your original command moved into `Cmd`, and `falcon-entrypoint` runs it after the sensor starts.

> **Heads-up:** `--cloud-service` needs sensor 7.22 or later. On an older sensor, run `falconutil patch-image cloudrun` with the same flags except `--cloud-service`.

### Step 3: Push the patched image

- [ ] Push it to your repository:

```bash
docker push {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/nginx:1.0-falcon
```

- [ ] **Verify in Console:** **Artifact Registry** → `{{REPO_NAME}}` → `nginx` shows both `1.0` and `1.0-falcon`.

---

## 5. Deploy to Cloud Run

> **What & Why:** Cloud Run runs the patched image. The sensor starts first through the rewritten entrypoint, then launches your app.

> **Why this matters:** Cloud Run pulls from Artifact Registry in the same project with its Google-managed service agent, so you pass no registry credentials. A service account is a Google identity for software, and the running service uses the Compute Engine default one unless you set another.

### Step 1: Create the service

- [ ] **Console:** Navigate to **Cloud Run** → **Services** → **Deploy container** → **Service**
  - Container image URL: click **Select** → **Artifact Registry** → `{{REPO_NAME}}` → `nginx` → `1.0-falcon`
  - Service name: `{{SERVICE_NAME}}`
  - Region: `{{REGION}}`
  - Authentication: **Require authentication**
  - Expand **Containers, Networking, Security**, then on the **Containers** tab set Container port `8080` and **Execution environment** to **Second generation**
  - Click **Create**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud run deploy {{SERVICE_NAME}} \
  --image={{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/nginx:1.0-falcon \
  --region={{REGION}} --project={{GCP_PROJECT_ID}} \
  --port=8080 \
  --execution-environment=gen2 \
  --no-allow-unauthenticated
```

</details>

> **Warning:** Second generation is required. A service can default to either generation, and on first generation the sensor exits immediately and the container fails its health check. Cloud Run jobs always use second generation.

> **Heads-up:** If you set a container command or args, start the command with `/opt/CrowdStrike/rootfs/bin/falcon-entrypoint`. A command you set replaces the patched entrypoint, so without it the sensor never starts.

> **Heads-up:** If the deploy fails with `iam.serviceaccounts.actAs` and a service account named `<PROJECT_NUMBER>-compute`, the project has no Compute Engine default service account yet. Enable the **Compute Engine API** under **APIs & Services** and retry, or run `gcloud services enable compute.googleapis.com --project={{GCP_PROJECT_ID}}`.

---

## 6. Verify

> **What & Why:** Two independent checks: Cloud Run shows the service started with the patched image, and the Falcon console shows the sensor reached the cloud.

### Step 1: Call the service

- [ ] Request the service with your own identity token. The service requires authentication, so an anonymous request is rejected:

```bash
export SERVICE_URL=$(gcloud run services describe {{SERVICE_NAME}} --region={{REGION}} --project={{GCP_PROJECT_ID}} --format='value(status.url)')
curl -s -H "Authorization: Bearer $(gcloud auth print-identity-token)" $SERVICE_URL
```

> **Verify:** It prints `<h1>Falcon Lab - Cloud Run</h1>`. A `403` means no token was accepted or your identity lacks `roles/run.invoker` on the service; grant the role. A `401` means the token is malformed, so run `gcloud auth login`. A `503` means the container did not answer; read the log in the next step.

### Step 2: Read the container log

- [ ] **Console:** Navigate to **Cloud Run** → **Services** → `{{SERVICE_NAME}}` → **Logs**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud run services logs read {{SERVICE_NAME}} --region={{REGION}} --project={{GCP_PROJECT_ID}} --limit=50
```

</details>

> **Look for:** Sensor start-up lines first, then nginx start-up lines. If the container exits and fails its health check, the service is on first generation: open the revision and check **Execution environment**.

### Step 3: Confirm the sensor in Falcon

- [ ] In the **Falcon console**, go to **Cloud security** > **Assets** > **Kubernetes and containers inventory**, open **Pods**, and filter by **PodName** with `{{SERVICE_NAME}}`. Open the **Containers** count.

> **Look for:** A container with a populated **Host ID**. The sensor registers within a couple of minutes of an instance starting. If nothing appears after a few minutes, send another request to start an instance.

### Troubleshooting

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| Deploy fails with `container failed to start and listen on the port` | Port mismatch, or a command that replaced the Falcon entrypoint | `--port` matches the app; a custom command starts with `falcon-entrypoint` |
| Revision starts, then exits and fails its health check | Service is on first generation | Open the revision in the console and check **Execution environment** is **Second generation** (section 5 Step 1) |
| `401` from `curl` | Malformed or expired identity token | Run `gcloud auth login`, then retry |
| `403` from `curl` | No token accepted, or your identity cannot invoke the service | Grant yourself `roles/run.invoker` on the service |
| App runs but no container in Falcon | Egress to the Falcon cloud blocked, or the unpatched image is running | `docker image inspect` the deployed tag for the `falcon-entrypoint` entrypoint |

---

## 7. Automate Patching with a Pipeline (Optional)

> **What & Why:** This section needs a GitHub repository with Actions enabled. Patching by hand does not scale. A GitHub Actions workflow runs the same `falconutil` command on every release. It signs in to Google Cloud without a key file by using Workload Identity Federation.

> **Why this matters:** A key file for a service account is a long-lived password that can leak from a repository or a runner. With Workload Identity Federation, GitHub gives each workflow run a short-lived signed token, and Google Cloud trades it for access to one service account. Nothing is stored and there is nothing to rotate.

### Step 1: Enable the APIs and create a service account

- [ ] **Console:** Turn on the APIs Workload Identity Federation relies on. Navigate to **APIs & Services** → **Enable APIs and services** → search for and enable **Identity and Access Management (IAM) API**, **IAM Service Account Credentials API**, **Security Token Service API**, and **Cloud Resource Manager API**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud services enable iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com cloudresourcemanager.googleapis.com --project={{GCP_PROJECT_ID}}
```

</details>

- [ ] Enter your repository:

<div data-fill-fields="GITHUB_REPO:GitHub repository (owner/name)"></div>

- [ ] **Console:** Navigate to **IAM & Admin** → **Service Accounts** → **Create service account**
  - Name: `falcon-patch-pipeline`
  - Click **Create and continue**, then **Done**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud iam service-accounts create falcon-patch-pipeline --display-name="Falcon patch pipeline" --project={{GCP_PROJECT_ID}}
```

</details>

### Step 2: Let it push and pull images

> **Why this matters:** Roles can be granted on one repository instead of the whole project. That keeps the pipeline from touching anything except your images.

- [ ] **Console:** Navigate to **Artifact Registry** → `{{REPO_NAME}}` → **Permissions** (side panel) → **Add principal**
  - New principals: `falcon-patch-pipeline@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com`
  - Role: **Artifact Registry Writer**
  - Click **Save**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud artifacts repositories add-iam-policy-binding {{REPO_NAME}} --location={{REGION}} --project={{GCP_PROJECT_ID}} \
  --member="serviceAccount:falcon-patch-pipeline@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com" \
  --role="roles/artifactregistry.writer"
```

</details>

### Step 3: Create the workload identity pool and GitHub provider

- [ ] **Console:** Navigate to **IAM & Admin** → **Workload Identity Federation** → **Create pool**
  - Name: `github-pool`
  - Add a provider: **OpenID Connect (OIDC)**, name `github`, Issuer URL `https://token.actions.githubusercontent.com`
  - Attribute mapping: `google.subject` = `assertion.sub`, `attribute.repository` = `assertion.repository`
  - Attribute condition: `assertion.repository=='<GITHUB_REPO>'` (use your `owner/name` from the panel above)
  - Click **Save**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud iam workload-identity-pools create github-pool --location=global --project={{GCP_PROJECT_ID}} --display-name="GitHub Actions"
```

```bash
gcloud iam workload-identity-pools providers create-oidc github --location=global --project={{GCP_PROJECT_ID}} \
  --workload-identity-pool=github-pool \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository=='<GITHUB_REPO>'"
```

</details>

> **Why this matters:** The attribute condition is the lock. Without it, any GitHub repository could ask Google Cloud for a token from this pool.

### Step 4: Allow your repository to act as the service account

> **Why this matters:** This is the step people find confusing. You are not giving the service account a role. You are granting other identities (workflow runs from your repository) permission to become it, with the **Workload Identity User** role.

- [ ] **Console:** Navigate to **IAM & Admin** → **Service Accounts** → `falcon-patch-pipeline` → **Principals with access** → **Grant access**
  - New principals: `principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github-pool/attribute.repository/<GITHUB_REPO>`. Find the project number under **Dashboard** > **Project info**; the CLI equivalent below looks it up for you
  - Role: **Workload Identity User**
  - Click **Save**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud iam service-accounts add-iam-policy-binding falcon-patch-pipeline@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com --project={{GCP_PROJECT_ID}} \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/$(gcloud projects describe {{GCP_PROJECT_ID}} --format='value(projectNumber)')/locations/global/workloadIdentityPools/github-pool/attribute.repository/<GITHUB_REPO>"
```

</details>

- [ ] Print the provider name the workflow needs:

```bash
gcloud iam workload-identity-pools providers describe github --location=global --workload-identity-pool=github-pool --project={{GCP_PROJECT_ID}} --format='value(name)'
```

> **Verify:** It prints a path that starts with `projects/` and ends with `/providers/github`.

### Step 5: Add the repository variables and secret

- [ ] In your repository, go to **Settings** > **Secrets and variables** > **Actions**. Under **Variables** add `WIF_PROVIDER` (the value from the previous step) and `WIF_SERVICE_ACCOUNT` (`falcon-patch-pipeline@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com`). Under **Secrets** add `FALCON_CID` with your CID including the checksum.

> **Heads-up:** If a run fails with `unauthorized_client` or `The given credential is rejected by the attribute condition`, the repository in the provider condition does not match the one running the workflow. Check the `owner/name` spelling.

### Step 6: Create the workflow

- [ ] Save this as `.github/workflows/falconutil-cloudrun.yml`, then commit and push it to your default branch. It reads the newest sensor tag from your repository, patches the sample image, and pushes the `-falcon` tag:

<div data-sensor-tags="SENSOR_TAGS:CloudRun"></div>

```yaml
name: falconutil-cloudrun
on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  patch-and-push:
    runs-on: ubuntu-latest
    env:
      REGISTRY: {{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}
      APP_IMAGE: nginx:1.0
    steps:
      - uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.WIF_PROVIDER }}
          service_account: ${{ vars.WIF_SERVICE_ACCOUNT }}
      - uses: google-github-actions/setup-gcloud@v3
      - name: Log Docker in to Artifact Registry
        run: gcloud auth configure-docker {{REGION}}-docker.pkg.dev --quiet
      - name: Find the newest sensor tag
        run: |
          tag=$(gcloud artifacts docker images list $REGISTRY/falcon-container \
            --include-tags --sort-by=~updateTime --limit=1 --format='value(tags[0])')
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
            --falconctl-opts "--tags=<SENSOR_TAGS:CloudRun>" \
            --cloud-service CLOUDRUN
      - name: Push the patched image
        run: docker push $REGISTRY/$APP_IMAGE-falcon
```

> **Why this matters:** The workflow patches from the unpatched tag every run, so a new app build or a newer sensor is picked up by re-running it. The `permissions` block with `id-token: write` is what lets the run request the short-lived token.

### Step 7: Run the workflow

- [ ] In your repository open the **Actions** tab, select **falconutil-cloudrun**, then **Run workflow**. If **Run workflow** is missing, the file is not on your default branch yet.

<details>
<summary>CLI equivalent</summary>

```bash
gh workflow run falconutil-cloudrun.yml
```

</details>

> **Verify:** The patch step ends with `Successfully built image` and the push step uploads `nginx:1.0-falcon`. The tag already existed from section 4, so the green run and the push step output are your confirmation.

---

## 8. Clean Up

> **Destructive:** This deletes the Cloud Run service, every image in the repository, and the pipeline identities. Run it only when you are finished.

### Step 1: Delete the service

- [ ] **Console:** Navigate to **Cloud Run** → **Services** → select `{{SERVICE_NAME}}` → **Delete**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud run services delete {{SERVICE_NAME}} --region={{REGION}} --project={{GCP_PROJECT_ID}} --quiet
```

</details>

### Step 2: Delete the repository

- [ ] **Console:** Navigate to **Artifact Registry** → **Repositories** → select `{{REPO_NAME}}` → **Delete**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud artifacts repositories delete {{REPO_NAME}} --location={{REGION}} --project={{GCP_PROJECT_ID}} --quiet
```

</details>

### Step 3: Delete the pipeline identities

Skip this step if you did not do section 7.

- [ ] **Console:** Delete the pool under **IAM & Admin** → **Workload Identity Federation**, and the account under **IAM & Admin** → **Service Accounts**

<details>
<summary>CLI equivalent</summary>

```bash
gcloud iam workload-identity-pools delete github-pool --location=global --project={{GCP_PROJECT_ID}} --quiet
```

```bash
gcloud iam service-accounts delete falcon-patch-pipeline@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com --project={{GCP_PROJECT_ID}} --quiet
```

</details>

- [ ] Delete the `falconutil-cloudrun` workflow file, the `WIF_PROVIDER` and `WIF_SERVICE_ACCOUNT` variables, and the `FALCON_CID` secret from your repository, and the `falcon-cloudrun-sample` folder from your machine.

> **Note:** A deleted pool keeps its name for 30 days. To re-run sooner, use a different pool name, or restore it:

```bash
gcloud iam workload-identity-pools undelete github-pool --location=global --project={{GCP_PROJECT_ID}}
```

> **Note:** Host entries stay in the Falcon console for a while after the instances are gone.

---

## 9. Challenges

### Challenge 1: Scan before patching

**Scenario:** Your security policy says an image must pass a vulnerability scan before it gets the sensor. Add a scan step that fails the workflow when the image has findings.

<details>
<summary>Hint</summary>

`crowdstrike/fcs-action` takes `scan_type: image` and an `image` input. It needs a Falcon API client with the **Cloud Security Tools Download** (Read), **Falcon Container CLI** (Read and Write), and **Falcon Container Image** (Read and Write) scopes, which differ from the pull client. Add `FALCON_CLIENT_ID` and `FALCON_REGION` (for example `us-1`) as variables and `FALCON_CLIENT_SECRET` as a secret, then place the step after the source image is pulled and before the patch step.

</details>

<details>
<summary>Solution</summary>

Add these steps between "Pull the sensor and app images" and "Patch the application image":

```yaml
      - name: Scan image for vulnerabilities
        id: scan
        continue-on-error: true
        uses: crowdstrike/fcs-action@v5.0.4
        with:
          falcon_client_id: ${{ vars.FALCON_CLIENT_ID }}
          falcon_region: ${{ vars.FALCON_REGION }}
          scan_type: image
          image: ${{ env.REGISTRY }}/${{ env.APP_IMAGE }}
        env:
          FALCON_CLIENT_SECRET: ${{ secrets.FALCON_CLIENT_SECRET }}
      - name: Gate on scan results
        if: steps.scan.outputs.exit-code != '0'
        run: |
          echo "::error::Image failed the vulnerability scan. Fix it before patching."
          exit 1
```

The workflow now stops before patching if the scan finds issues above your policy.

</details>

### Challenge 2: Deploy from the pipeline

**Scenario:** The pipeline stops at the registry, so someone still deploys by hand. Extend it to roll the patched image out to Cloud Run.

<details>
<summary>Hint</summary>

The pipeline service account needs permission to deploy and to act as the identity the service runs as. Use `google-github-actions/deploy-cloudrun` and pass the second generation flag.

</details>

<details>
<summary>Solution</summary>

Grant the pipeline account `roles/run.developer` on the project, and `roles/iam.serviceAccountUser` on the service account your service runs as. Then append this step to the job:

```yaml
      - name: Deploy to Cloud Run
        uses: google-github-actions/deploy-cloudrun@v3
        with:
          service: {{SERVICE_NAME}}
          region: {{REGION}}
          image: ${{ env.REGISTRY }}/${{ env.APP_IMAGE }}-falcon
          flags: --execution-environment=gen2 --port=8080 --no-allow-unauthenticated
```

</details>

### Challenge 3: Keep the sensor with a custom start command

**Scenario:** Redeploy your service with `--command=nginx --args=-g,"daemon off;"` and watch the sensor stop registering: a command you set replaces the entrypoint `falconutil` wrote. Fix the deployment without rebuilding the image.

<details>
<summary>Solution</summary>

A command you set on the service replaces the entrypoint that `falconutil` wrote. Start the command with the Falcon entrypoint so the sensor launches first:

```bash
gcloud run deploy {{SERVICE_NAME}} \
  --image={{REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{REPO_NAME}}/nginx:1.0-falcon \
  --region={{REGION}} --project={{GCP_PROJECT_ID}} \
  --command=/opt/CrowdStrike/rootfs/bin/falcon-entrypoint \
  --args=nginx,-g,"daemon off;"
```

</details>

---

## Quick Reference

| Action | Console Path | CLI Command |
|--------|-------------|-------------|
| Create the repository | **Artifact Registry** → **Create repository** | `gcloud artifacts repositories create <repo> --repository-format=docker --location=<region>` |
| Docker login to Artifact Registry | | `gcloud auth configure-docker <region>-docker.pkg.dev` |
| Copy the sensor into your repository | | `falcon-container-sensor-pull.sh -t falcon-container --platform x86_64 --copy <registry>` |
| Read the sensor tag | **Artifact Registry** → repository → `falcon-container` | `gcloud artifacts docker images list <registry>/falcon-container --include-tags --sort-by=~updateTime --limit=1` |
| Patch an image | | `falconutil patch-image ... --cloud-service CLOUDRUN` |
| Deploy to Cloud Run | **Cloud Run** → **Deploy container** | `gcloud run deploy <service> --image=<uri> --execution-environment=gen2` |
| Read container logs | **Cloud Run** → service → **Logs** | `gcloud run services logs read <service>` |
| Create the pipeline pool | **IAM & Admin** → **Workload Identity Federation** | `gcloud iam workload-identity-pools create <pool> --location=global` |
| Roll back | **Cloud Run** → service → **Revisions** → **Manage traffic** | `gcloud run services update-traffic <service> --to-revisions=<rev>=100` |
| Send traffic to the newest revision again | **Cloud Run** → service → **Revisions** → **Manage traffic** | `gcloud run services update-traffic <service> --to-latest` |

</div>
