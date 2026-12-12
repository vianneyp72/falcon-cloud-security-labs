# Lab Authoring Features

Reference for the interactive markers the webapp understands. Start from [`lab-template.md`](lab-template.md); the canonical live example is `kubernetes/helm-daemonset/k8s-standard/lab.md`. Voice, callout vocabulary, and mode rules live in the repo `CLAUDE.md`.

## Quick index

| Feature | Marker | Where it works | Defined in |
|---|---|---|---|
| Mode split | `<div data-mode="guide">` / `<div data-mode="lab">` | Top level | `ModeToggle.jsx` |
| Registry picker | `<div data-registry-picker></div>` | Guide mode | `RegistryChoice.jsx` |
| Registry block gate | `<div data-registry="ecr,acr">` | Anywhere | `RegistryChoice.jsx` |
| Additional settings panel | `<div data-deploy-options></div>` or `<div data-deploy-options="proxy,logging"></div>` | Guide mode | `DeployOptions.jsx` |
| Line gate in code | trailing `#@registry=` / `#@region=` / `#@opt=` / `#@choice=` | Code blocks | `LabRenderer.jsx` |
| Option block gate | `<div data-opt="kac">` | Anywhere | `LabRenderer.jsx` |
| Method picker + gate | `<div data-profile-picker>` / `<div data-profile="awscli">` | Both modes | `ProfileMethod.jsx` |
| Test-target picker + gate | `<div data-test-target-picker>` / `<div data-test-target="ec2">` | Both modes | `TestTarget.jsx` |
| Fill-in panel | `<div data-fill-fields="NAME:Label,...">` | Anywhere | `FillFields.jsx` |
| Sensor tags field | `<div data-sensor-tags="SENSOR_TAGS:default"></div>` | Anywhere a sensor is deployed | `SensorTags.jsx` |
| Lab Variables panel | `<div data-lab-variables></div>` + manifest `variables` | Lab mode | `LabVariables.jsx` |
| Cloud block gate | `<div data-cloud="gke">` | Lab mode | `LabRenderer.jsx` |
| Collapsible section | `<details class="lab-section">` + `## H2` in `<summary>` | Anywhere | `content.css` |
| Choice picker + gate | `<div data-choice-picker="os">` / `<div data-choice="os:linux">` | Anywhere | `ChoicePicker.jsx` |
| Detection matrix | `<div data-detection-matrix="Chip,Chip">` around a table | Anywhere | `DetectionMatrix.jsx` |
| Argo CD UI mockup | `<div data-argo-mock="new-app"></div>`, `"yaml-editor"`, `"sync"`, or `"sync-panel"` | Anywhere | `ArgoMockup.jsx` |
| Expandable image | Any markdown image (`![alt](/images/...)`) | Anywhere | `Expandable.jsx` |
| In-page link | `[text](#heading-slug)` | Anywhere | `LabRenderer.jsx` + `lib/scrollToId.js` |
| Variable substitution | `{{CLUSTER_NAME}}`, `{{REGION}}` | Code blocks | `LabRenderer.jsx` |
| Editable placeholder | `<NAME>` or `<NAME:default>` | Code blocks | `CodeBlock.jsx` |
| Checkboxes | `- [ ] text` | Lab mode | `useProgress.js` |
| Callouts | `> **Lede:** text` | Anywhere | `LabRenderer.jsx` |
| Hover tooltip | `<span data-tip="detail">term</span>` | Anywhere (Prerequisites especially) | `LabRenderer.jsx` + `content.css` |
| Diagrams | ASCII trigger block | Core Concepts | `FlowDiagram.jsx` |
| Which forks and options to offer | see "Choosing forks and options" | Quick Deploy | (authoring guidance) |

## Mode split

- The toggle is injected automatically above the H2 whose text matches `deployment steps` (case-insensitive). Keep that heading.
- Leave a blank line after each opening `<div ...>` and before each closing `</div>`, or markdown inside will not render.
- Checkbox progress is stored per mode, so Quick Deploy and Full Lab track separately.
- **Quick Deploy only:** omit the `data-mode="lab"` block entirely. The webapp then hides the toggle and always shows the guide half, even if the reader's stored mode is Full Lab (`contentHasLabMode` / `resolveMode` in `ModeToggle.jsx`). Example: `ecs/fargate-terraform-module/lab.md`.

## Choosing forks and options (decide before drafting)

Customers deviate from the default path in a few predictable ways. Offer the ones this method really has, so the page works for their environment on the first read, and offer nothing else. Every fork multiplies the paths to test and read, so each one has to earn its place.

**Test for a fork.** If a customer on this path would need different commands or extra steps, and silently assuming the default would end in a failure they cannot self-diagnose (`403 Forbidden`, `ImagePullBackOff`, `AccessDenied`), it is a fork. One flag of difference is a panel switch. One sentence of difference is a note or tooltip. No difference in what they do is nothing.

**Pick the control by what changes:**

| What changes for the customer | Control | Live example |
|---|---|---|
| Where the images come from (CrowdStrike registry, or their own ECR / ACR / GAR / other) | `data-registry-picker` + `data-registry` blocks | `kubernetes/helm-daemonset/k8s-standard` |
| Whole steps differ by environment | `data-choice-picker` + `data-choice` blocks | `acrnet` (public / firewall / private endpoint): `serverless-containers/azure-app-service`; `ecrrepo` (new / existing): `ecs/ec2-daemon-service`; `runfrom` (terminal / CI): `ecs/fargate-task-patching`; `secrets` (inline / Kubernetes Secrets): `kubernetes/argocd/helm-application` |
| An optional add-on adds lines to one command (proxy, logging, resource limits, KAC / IAR, rollout pacing, GovCloud) | Switch in `data-deploy-options` + `#@opt=` / `#@region=` gates | `ecs/managed-instances-daemon`, `kubernetes/helm-daemonset/k8s-standard` |
| Which tool the reader drives (console, AWS CLI, eksctl) | `data-profile-picker` | `kubernetes/helm-sidecar/eks-fargate` |
| A parameter nobody needs by default | Closed `<details><summary>Other parameters you can add</summary>` table under the command | `ecs/ec2-daemon-service` |
| The method supports only one option | No control. One line saying so, for example `> **Note:** **Which registry?** The template pulls only from **Amazon ECR**.` | `ecs/ec2-daemon-service` |

**Forks worth checking for, in this order.** Offer one only when the method genuinely supports more than one option:

1. **Image source.** CrowdStrike registry or the customer's own (ECR, ACR, GAR, other). Skip it when the method can only use one (ECS pulls only from ECR).
2. **Network posture of the registry or target.** Public, firewalled, private endpoint. Offer it when the cloud service has these tiers and the wrong default fails with 403 or a timeout (`acrnet`). Put the symptom in the gated block, for example "the log shows `ACRTokenRetrievalFailure` with `Forbidden`", so a reader who picked wrong can find the fix.
3. **Where it runs from.** Local terminal or CI pipeline (`runfrom`). Offer it when a pipeline needs different credentials or steps.
4. **New or existing resource.** `ecrrepo`, existing cluster or role. Offer it when reusing one is common and the commands differ.
5. **Falcon cloud.** Commercial, GovCloud US-1, US-2. Use the `cloud` section of the Additional settings panel (`#@region=`) when the cloud only adds lines to one command; use the standalone `falconcloud` picker (`#@choice=falconcloud:govcloud-1`, `<div data-choice="falconcloud:govcloud-1">`) when whole steps differ per cloud, as in the ECS labs (image copy, stack parameters). Both share state. Add it only where the flag is required (see the GovCloud note in the repo memory).
6. **Egress and operations.** Proxy, logging, resource limits, pacing, KAC / IAR components. Panel switches.
7. **Secret handling.** Inline or Kubernetes Secrets (`secrets`). Offer it when the method can store credentials either way.

**Rules for every fork you add:**

- **Default = the cleanest, most common path**, and the page must work untouched with every default. A reader who never touches a control gets a correct deployment.
- **Pickers go together at the top of the guide**, before step 1, under one lead-in line ("Choose where the patching runs and how your registry is reachable:"). The registry picker lives inside its own step. Aim for three pickers or fewer per lab.
- **Gate everything the fork changes**, not just the first command: prerequisites that apply to one branch, Verify output, Troubleshooting rows, and Clean up (a private endpoint created in step 9 must be removed in step 14, with a `> **Costs money:**` callout where it is created).
- **Steps that differ by branch** are numbered so each alternate sequence restarts at the same number, and shared steps after them continue from the highest number reached. `audit-structure.py` checks this.
- **Never leave a trailing "other options are extra parameters" line.** Convert it to the panel or a table.
- **New choice key:** add it to `CHOICES` in `webapp/src/components/ChoicePicker.jsx` and to the table below. That is a `webapp/src` change: call it out in the commit message and add it to the kc2 pending-port note.

## Pickers (Quick Deploy)

Both pickers store the reader's choice in localStorage and every gated block updates live.

**One look and feel.** Pick-one controls render as segmented tabs, on/off options as switch rows, and groups of optional settings as the Additional settings panel. Choose by the reader's decision, not by preference: one of N -> a picker (`data-registry-picker`, `data-choice-picker`, `data-profile-picker`, `data-test-target-picker`); optional add-on to a command -> a switch in the panel (`data-deploy-options`). Never hand-roll toggles with markdown checkboxes or loose HTML. Styling rules for webapp authors are in `webapp/CLAUDE.md`, "Interactive controls".

**Registry picker** (`data-registry-picker`) sets: source (`crowdstrike` or `own`), registry type (`ecr`, `acr`, `gar`, `generic`), and for ECR, `new` vs `existing` repo.

Gate values for `data-registry` and `#@registry=` (comma list means any match):

| Value | Active when |
|---|---|
| `crowdstrike` | Pulling from CrowdStrike's registry |
| `own` | Any own-registry choice |
| `ecr` / `acr` / `gar` / `generic` | That registry type |
| `ecr-new` / `ecr-existing` | ECR with per-image repos / one existing repo |
| `per-image` | Own registry where each image gets its own repo (everything except ECR existing) |

**Additional settings panel** (`data-deploy-options`) is the one way to expose optional settings in Quick Deploy. Never list extra parameters in a trailing Note or in loose toggles the reader has to paste by hand; put each one in this panel and gate its lines in the command with `#@opt=`, so ticking a box rewrites the copy block. Put the panel directly above the command it changes, with this lead-in: `> **Note:** Open **Additional settings** below for <what it covers>. The commands update to match.`

With no value the panel shows the Kubernetes set: Falcon cloud, components (KAC, IAR) and proxy. Pass a comma list to show only what the method supports:

| Section id | Panel row | Gate for the command lines |
|---|---|---|
| `cloud` | Commercial / GovCloud (US-GOV-1, US-GOV-2) | `#@region=gov1` etc., or `#@choice=falconcloud:govcloud-1` |
| `components` | KAC and IAR checkboxes | `#@opt=kac`, `nokac`, `iar`, `noiar` |
| `proxy` | HTTP proxy checkbox | `#@opt=proxy` |
| `logging` | Send sensor logs to CloudWatch | `#@opt=logging` |
| `pacing` | Slow the instance rollout | `#@opt=pacing` |
| `limits` | Cap sensor CPU and memory | `#@opt=limits` |
| `warm` | Keep one Cloud Run instance warm (`--min-instances=1`) | `#@opt=warm` |
| `appname` | Group containers under one app name (`CS_APP_NAME`) | `#@opt=appname` |
| `iouring` | App uses `io_uring` (`__CS_ENABLE_IO_URING_SYSCALLS`) | `#@opt=iouring` |

Example for a CloudFormation lab (the proxy and limits values are editable placeholders, so the reader changes them in the command after ticking the box):

```text
<div data-deploy-options="proxy,logging,limits"></div>

    "APH=<PROXY_HOST>" \ #@opt=proxy
    "EnableLogging=true" \ #@opt=logging
    "SensorCpuLimit=<CPU_LIMIT:512>" \ #@opt=limits
```

The Falcon cloud row shares state with `<div data-choice-picker="falconcloud">`, so a lab can use either and they stay in sync. Use the panel when the cloud only adds lines to one command (as above); use the standalone picker with `data-choice` blocks when whole steps differ per cloud. Settings that do not map to a command line (for example `Trace`, `Billing`) go in a closed `<details><summary>Other parameters you can add</summary>` table under the command.

To add a new option, add an entry to `EXTRAS` in `DeployOptions.jsx` (label, hint, short name), list its id in the `data-deploy-options` attribute, and gate the lines with `#@opt=<id>`. Update this table. Saved state and defaults are derived from `EXTRAS`, so adding an entry there is the only code change. Examples: `ecs/managed-instances-daemon/lab.md`, `ecs/ec2-daemon-service/lab.md`, `serverless-containers/cloud-run/lab.md`, `kubernetes/helm-daemonset/k8s-standard/lab.md`.

## Line gates in code blocks

Append a marker to the end of a line. The marker is stripped from what the reader sees; the line is dropped if the gate does not match. Markers stack and **all must match**.

```text
--set falcon-kac.enabled=false \ #@opt=nokac
--set falcon-kac.falcon.aph=<PROXY_HOST> \ #@opt=kac #@opt=proxy
--set agentRegion=gov1 \ #@opt=iar #@region=gov1
```

| Marker | Values |
|---|---|
| `#@opt=` | `kac`, `nokac`, `iar`, `noiar`, `proxy`, `logging`, `pacing`, `limits`, `warm`, `appname`, `iouring` |
| `#@choice=` | `key:option` from the Choice picker table (comma list of options means any match), for example `#@choice=secrets:k8s` |
| `#@region=` | `commercial`, `gov`, `gov1`, `gov2` |
| `#@registry=` | see the registry table above |

Gotchas:

- Keep the trailing `\` BEFORE the marker so the copied command still continues correctly.
- A line that is only a marker (such as `#@opt=kac` alone) is kept or dropped as an empty line; use it to gate a blank spacer.
- To vary a `for` loop by component, write one `for` line per combination (see `kac`/`noiar` rows in k8s-standard), each with its own gates.
- Component names `kac` and `iar` are hardcoded in `DeployOptions.jsx`. Other options are the `EXTRAS` entries there; a lab needing a new one adds it first.

## Option block gates

`<div data-opt="kac">` shows its contents only when that Additional-settings option is active (same values as `#@opt=`: `kac`, `nokac`, `iar`, `noiar`, `proxy`, `logging`, `pacing`, `limits`, `warm`, `appname`, `iouring`; comma list means any match). Use it to hide a whole install step, intro line and code block together, when a component is unchecked. Blank lines after the opening tag and before `</div>` are required. See the KAC and Image Analyzer installs in `kubernetes/helm-sidecar/eks-fargate/lab.md`.

## Method picker (Fargate profile)

`<div data-profile-picker></div>` renders an "AWS Console / AWS CLI / eksctl" toggle (default AWS CLI, stored in localStorage). Wrap each variant in `<div data-profile="console">`, `"awscli"` or `"eksctl"` (comma list means any match), with blank lines after the opening tag and before `</div>`. Used in `kubernetes/helm-sidecar/eks-fargate/lab.md` and `kubernetes/helm-daemonset/eks-hybrid/lab.md` (Quick Deploy and Full Lab) so Quick Deploy does not require installing `eksctl`. The method names are hardcoded in `ProfileMethod.jsx`; extend that file to reuse the pattern for another choice.

## Test-target picker (EC2 or Fargate)

`<div data-test-target-picker></div>` renders a "Test the app on: Fargate (sidecar) / EC2 (DaemonSet)" toggle (default Fargate, stored in localStorage). Wrap each variant in `<div data-test-target="fargate">` or `"ec2"` (comma list means any match), with blank lines after the opening tag and before `</div>`. Gates can nest inside `data-profile` blocks, so a cleanup step can vary by both. Used in `kubernetes/helm-daemonset/eks-hybrid/lab.md` (Quick Deploy step 7 and Full Lab section 6) because a hybrid cluster protects the same test app differently on each compute type. The two values are hardcoded in `TestTarget.jsx`; extend that file to reuse the pattern for another choice.

## Sensor tags field

`<div data-sensor-tags="SENSOR_TAGS:eks-fargate"></div>` renders a labeled text box with the best-practice tooltip and live validation (letters, numbers, `-`, `_`, `/` only; 256 characters; no spaces or empty tags). It edits the shared placeholder named before the colon, so the matching `<SENSOR_TAGS:eks-fargate>` in the command below updates as the reader types, and Copy uses it. The text after the colon is the default and must equal the default inside the placeholder. Place it directly above the command it feeds, and do not add a separate "edit the highlighted field" note: the tooltip carries the why, and the box carries the rules.

- Use it in every lab that deploys a sensor (Helm `falcon.tags`, CloudFormation `Tags=`, falconutil `--falconctl-opts "--tags=<SENSOR_TAGS:...>"`, SSM `--tags=`, Ansible `falcon_tags`, `falconctl -s --tags`). Never hardcode tags in a command.
- Two sensors in one lab (for example EC2 nodes and Fargate) use two names (`NODE_SENSOR_TAGS`, `FARGATE_SENSOR_TAGS`) and `data-tags-label="Fargate sidecar grouping tags"` to tell the boxes apart.
- Keep a sensible default so the command works untouched, but name the lab or platform in it (`eks-fargate`) so the reader sees the pattern worth copying.
- Skip it only where the platform cannot set tags (for example the Falcon console install of a pre-tagged AMI).
- Full Lab with a Console route and a CLI equivalent: put one box directly above the Console bullet, have the Console bullet say "the grouping tags from the box above", and use `<SENSOR_TAGS:default>` in the CLI block. Never hardcode the value in either route or in the later Falcon-console filter step ("the tags you set (`default` by default)").

## Fill-in panel

`<div data-fill-fields="FALCON_CID:CID (with checksum),AWS_REGION:AWS region"></div>` renders a labeled form for shared `<NAME>` placeholders so the reader enters them once, outside any copy block. Format is `NAME:Label` pairs separated by commas (no commas inside a label). Add `|target-id` after a label (`EXECUTION_ROLE_ARN:Execution role ARN|execution-role-help`) to turn it into a hover tooltip that jumps to the element with that `id` and opens it if it is a `<details>`; use `<details id="execution-role-help">` for the target. The inputs read and write the same values as inline `<NAME>` fields, so every code block using that name updates live. Names containing `SECRET`, `PASSWORD`, `TOKEN`, or `PRIVATE` render as password inputs and are never saved. Keep secrets in an `export` line below the panel, since a secret placeholder still needs to land in a shell variable. Also list the secret as a field in the panel (`FALCON_CLIENT_SECRET:API client secret`) so the reader enters every credential in one place and cannot miss it; the `export` block below then picks up what they typed.

**Derived placeholders.** Add `data-fill-derive="NAME=<A>.suffix.<B>"` (several allowed, separated by `;`) to compose one placeholder from others. `REGISTRY` below is rebuilt live as the reader types and is empty until every piece is filled:

```html
<div data-fill-fields="AWS_ACCOUNT_ID:AWS account ID,AWS_REGION:AWS region"
     data-fill-derive="REGISTRY=<AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com"></div>
```

### Variable methodology (use this in every lab)

| Kind of value | How to write it | Why |
|---|---|---|
| Reader-supplied (CID, client ID, cluster name, account, region, registry host) | Shared `<NAME>` placeholder, entered once in a `data-fill-fields` panel, written inline in every command | One entry, no re-exporting, nothing to forget after a shell restart |
| Built from other reader values (registry address) | `data-fill-derive` | Reader never assembles the string |
| Secrets (`*SECRET*`, `*PASSWORD*`, `*TOKEN*`, `*PRIVATE*`) | A field in the `data-fill-fields` panel (password input) AND `export X="<X>"` in its own block below | Reader enters every credential in one place; secret placeholders are never saved to localStorage; the shell needs the value |
| Discovered at run time (image tags, image paths, pull tokens) | `export`, computed by a command | The page cannot know them in advance |
| Full Lab cluster name and region | `{{CLUSTER_NAME}}` / `{{REGION}}` from the Lab Variables panel | Already shared across the lab |

Do not `export` a value the reader typed unless it is a secret. Validate blocks then check only the secret and the discovered values.

## Lab Variables panel (Full Lab)

1. Add `<div data-lab-variables></div>` once, under the Step 1 that first needs it.
2. Register the fields on the lab's entry in the `LABS` array in `webapp/src/content/manifest.js`:

```js
{
  id: 'category/method', label: 'Title', area: 'Category', md: 'category/method/lab.md',
  variables: {
    modes: ['lab'],
    fields: [
      { key: 'CLOUD', label: 'Cloud', type: 'select', default: 'gke',
        options: [{ value: 'gke', label: 'GKE', regionLabel: 'Zone', regionDefault: 'us-central1-a' }] },
      { key: 'CLUSTER_NAME', label: 'Cluster name', type: 'text', default: 'falcon-helm-lab' },
      { key: 'REGION', label: 'Region', type: 'text' },
    ],
  },
},
```

3. Use `{{CLUSTER_NAME}}` / `{{REGION}}` directly in commands. Do NOT also `export` them.
4. `CLOUD` is special: it drives `data-cloud` blocks, relabels `REGION` via `regionLabel`, and resets `REGION` to `regionDefault`. Single-provider labs can omit `CLOUD` and `data-cloud` blocks.

## Editable placeholders

`<NAME>` (uppercase, digits, `_`) in a fenced code block becomes an inline input; `<NAME:default>` pre-fills a default (no spaces, quotes, or angle brackets in the default). Blocks that share a name stay in sync across the lab. Names containing `SECRET`, `PASSWORD`, `TOKEN`, or `PRIVATE` are kept in memory only and never saved to localStorage.

- Use for values the customer must supply (`<YOUR_CLUSTER_NAME>`, `<ACR_NAME>`).
- Lowercase angle brackets (`<node-1>` in sample output) are not matched and stay literal.

## Collapsible sections and in-page links

Wrap a long H2 section so it starts closed:

```markdown
<details class="lab-section">
<summary>

## Linux

</summary>

### First sample
...

</details>
```

Blank lines around the `## H2` inside `<summary>` are required, so it still renders as a heading with an `id` and shows in the TOC. Link to any heading with `[text](#heading-slug)` (the slug is the lowercased heading text with punctuation removed and spaces turned into `-`). The router owns the URL hash, so these links scroll instead of navigating. Inside a section, wrap each item in `<details class="detection-card">` with its `### H3` in the `<summary>` (same blank-line rule) to get a collapsible card per item; an open card gets a red left border. Both in-page links and TOC clicks open every closed section and card that holds the target first. Example: `detections/quick-detection-samples.md`.

## Choice picker (OS, Linux distribution)

`<div data-choice-picker="KEY"></div>` renders a segmented toggle; `<div data-choice="KEY:option">` shows its contents only while that option is selected (comma list means any match). Blank lines after the opening tag and before `</div>` are required. Keys and options live in `CHOICES` in `ChoicePicker.jsx`:

| Key | Options | Default |
|-----|---------|---------|
| `os` | `windows`, `linux` | `linux` |
| `distro` | `debian` (Debian / Ubuntu), `rhel` (RHEL / Fedora), `amazon` (Amazon Linux) | `debian` |
| `argo` | `ui` (Argo CD UI), `cli` (Argo CD CLI) | `ui` |
| `secrets` | `inline` (values in the Application), `k8s` (Kubernetes Secrets) | `inline` |
| `falconcloud` | `commercial`, `govcloud-1`, `govcloud-2` | `commercial` |
| `acrnet` | `public` (all networks), `firewall` (selected IPs), `private` (private endpoint) | `public` |
| `ecrrepo` | `new`, `existing` | `new` |
| `runfrom` | `local` (My terminal), `pipeline` (CI pipeline) | `local` |
| `detect` | `rootkit`, `cli`, `collection`, `dns`, `creds`, `revshell`, `ransom`, `webshell` (the detection scripts that fire on ECS EC2 and Managed Instances) | `rootkit` |
| `fargatedetect` | `rootkit`, `cli`, `collection`, `dns`, `creds`, `revshell` (the scripts that fired on the Fargate Container Sensor within a 4 minute warm-up; ransomware, web shell and the other detection-container scripts did not) | `rootkit` |

Every picker for a key shares one value, saved in localStorage, so the reader picks once and every gated block on the page (and on other pages) follows. Put one picker per key at the top of a section or card, not before every step. Gate shared steps with a comma list (`distro:rhel,amazon`). Once a step is gated, drop any prose that only explains another option ("on Linux use `-c`", "on Amazon Linux use dnf instead"); the reader never sees the other variant. Use it instead of stacking `Debian / Ubuntu:` / `RHEL:` labels over two blocks: each step then stays one visible block. Gates nest, so wrap the `distro` picker in `<div data-choice="os:linux">` when the card also has an `os` picker. Add a new key to `CHOICES` to reuse the pattern for another choice. Example: `detections/quick-detection-samples.md`.

## Detection matrix

Wrap a markdown table in `<div data-detection-matrix="Sensor health,Ransomware,...">` (blank lines inside the div are required) to render it as a filterable matrix: a search box, one-click use-case chips (the attribute value), Platform and Outcome toggles, and one dot column per platform. The table must have exactly these columns, in order:

| Column | Format |
|--------|--------|
| Sample | `[Name](#heading-slug)` linking to the sample's `### H3` |
| Platforms | Comma list of `Windows`, `Linux`, `macOS`, `Container` |
| Severity | `Critical`, `High`, `Medium`, `Low`, `Informational`, or free text |
| Result | `Detect`, `Blocked`, or `Killed` (Blocked/Killed count as Prevent) |
| Tactic | Shown under the sample name |
| Use cases | Comma list of use-case keywords, searched but not shown |

Search matches every word: fuzzily against the sample name (typos work), and as a substring against tactic, use cases, platform, and result. Chips set the search to their text, so each chip should appear in the Use cases of the rows it should match. Example: `detections/quick-detection-samples.md`.

## Argo CD UI mockups and expandable images

`<div data-argo-mock="new-app"></div>` renders a vector replica of the real Argo CD v3.4.5 **+ NEW APP** panel with **EDIT AS YAML**; `"yaml-editor"` shows the YAML editor with **SAVE** / **CREATE**; `"sync"` shows the `falcon-platform` tile before and after sync; `"sync-panel"` shows the **SYNCHRONIZE** slide-in. Numbered badges mark click order. They are drawn in code (not screenshots), use fixed Argo colors in both site themes (the real product does not theme), and stay sharp at any size. Add another mock by adding an entry to `MOCKS` in `ArgoMockup.jsx`. Example: `kubernetes/argocd/helm-application/lab.md`.

Every mockup, and every markdown image, gets an expand button (top right on hover) that opens a full-screen view; Esc, the close button, or a click outside closes it. Images whose path starts with `/images/` load from `webapp/public/images/`. Prefer a vector mockup over a raster screenshot for UI walkthroughs.

## Hover tooltips (terse prerequisites)

Keep visible text straight to the point and move the detail into a tooltip: `<span data-tip="detail text">key term</span>`. The reader sees a dotted underline; hover or keyboard focus shows the bubble. Required for every bullet in the **Prerequisites** blockquote; use it elsewhere for one-off definitions that would otherwise clutter a sentence.

- Put it on the most informative word (tool name, scope group, credential), one per bullet, 1-2 short sentences.
- Plain text only: no markdown, backticks, newlines, or double quotes (use single quotes; write `&amp;` for `&`). It is an HTML attribute, so none of it is rendered as markdown.
- Never hide a hard requirement or a command the reader must run only in a tooltip. Tooltips are for "how to check" and "why", not the requirement itself.
- Tooltip text is not part of the callout classifier's input, so it can safely contain words like "check" or "warning".
- Touch devices have no hover; the span is focusable, so a tap shows it.

## Diagrams

1. Add a fenced block (no language) with box-drawing or keyword text unique to this lab.
2. In `webapp/src/components/FlowDiagram.jsx`, copy the closest builder: `buildK8sDaemonsetDiagram` (standard cluster), `buildEksHybridDiagram` (sidecar plus node DaemonSet), `buildGkeAutopilotDiagram` (admission gate), `buildCloudRunPipelineDiagram` (build or deploy pipeline).
3. Add a `text.includes(...)` route in `buildDiagramFromContent()`, more specific matches first.
4. Do not add a second expand button, and add a `[data-theme="light"]` override for any new node variant (see `webapp/CLAUDE.md`).

## Registering a new lab

In `webapp/src/content/manifest.js`: add the `?raw` import and `labs` map entry, a `LABS` entry, and at least one nav placement under a cloud (steps in `webapp/CLAUDE.md`, "Adding a New Lab"). Until `modernized: true` is set the lab shows as Legacy or Roadmap. Then run `npm run build` in `webapp/`.
