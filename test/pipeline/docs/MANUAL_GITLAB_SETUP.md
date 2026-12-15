# Manual GitLab Setup for the Build Stream Pipeline

This guide configures an **existing, external GitLab** to run the Omnia Build Stream pipeline by
hand, with no `setup_gitlab_project.py`. It does not install GitLab. Follow it top to bottom; each
step ends with a check.

The result is a private GitLab project that holds the pipeline files and the input files of your
cluster, a set of CI/CD variables, and a runner that can reach the OIM (the Omnia management node).

---

## 0. What you need

| Item | Requirement |
|---|---|
| GitLab | 15.7 or later (needed for `id_tokens`), CI/CD enabled, reachable by HTTPS from your workstation and from the runner |
| GitLab account | Can create a project (Maintainer or Owner of the namespace) and edit its CI/CD settings |
| Runner host | Linux, can reach GitLab, the OIM (SSH, port 22) and OpenBao (port 8200). Needs `python3` with `pyyaml` and `requests`, `git`, `openssh-clients`, `sshpass` |
| OIM | The target server where Omnia runs: its IP, a login user (usually `root`) and the password |
| OpenBao | Unsealed, reachable from the runner, with the domain secrets stored (see [OPENBAO_SETUP.md](OPENBAO_SETUP.md)) |
| Omnia checkout | A local copy of the Omnia repository (the folder with `src/` and `test/`) on your workstation |

Terms used below: **cluster name** is the label of one OIM, for example `cluster1`; the CI/CD
variable prefix is that name in capitals (`CLUSTER1_`).

---

## 1. Create the project

1. In GitLab choose **New project > Create blank project**.
2. Name it, for example `omnia-pipeline`. Set **Visibility** to **Private**.
3. **Clear** "Initialize repository with a README" so the repository starts empty.
4. Create the project.

Check: the project page shows "The repository for this project is empty".

---

## 2. Clone the repository and copy the pipeline files

```bash
git clone https://<gitlab-host>/<namespace>/omnia-pipeline.git
cd omnia-pipeline
git checkout -b main

OMNIA=/path/to/omnia                       # your Omnia checkout
cp    $OMNIA/test/pipeline/.gitlab-ci.yml \
      $OMNIA/test/pipeline/.gitlab-ci-cluster.yml \
      $OMNIA/test/pipeline/.gitlab-ci-build-stream.yml \
      $OMNIA/test/pipeline/.gitlab-ci-utils.yml \
      $OMNIA/test/pipeline/pipeline_triggers.py \
      $OMNIA/test/pipeline/pipeline_config.yml  .
```

Do not copy `pipeline_ci.py`, `pipeline_render.py` or `library/`. The jobs take those from the
Omnia clone on the OIM.

---

## 3. Copy the input and test files of each cluster

All paths are relative to the repository root. Use your cluster name for `<cluster>` (the example
uses `cluster1`).

```bash
C=cluster1
I=clusters/$C/inputs
mkdir -p $I/src/main

# Domain inputs: src/<domain>/input/*  ->  clusters/<cluster>/inputs/src/<domain>/
for d in repo_manager image_build_manager discovery orchestrator telemetry build_stream; do
  if [ -d $OMNIA/src/$d/input ]; then
    mkdir -p $I/src/$d
    find $OMNIA/src/$d/input -maxdepth 1 -type f -exec cp -t $I/src/$d {} +
  fi
done

# Catalogs and omnia.env
cp $OMNIA/src/main/samples/* $I/src/main/ 2>/dev/null
cp $OMNIA/src/main/omnia.env  $I/src/main/omnia.env

# Test templates
for d in main repo_manager image_build_manager discovery orchestrator telemetry build_stream; do
  for f in test_config.yml test_run_config.yml; do
    if [ -f $OMNIA/test/$d/$f ]; then
      mkdir -p $I/test/$d
      cp $OMNIA/test/$d/$f $I/test/$d/$f
    fi
  done
done
```

Do not add `test_creds.yml`. It holds credentials and is supplied separately (section 7).

Repeat for every cluster. To keep several input sets for one cluster, put each under
`clusters/<cluster>/inputs/<dataset>/` instead (same layout inside) and set `dataset` in
`pipeline_config.yml` (section 4).

Resulting layout (Build Stream needs the domains below):

```
clusters/cluster1/inputs/
├── src/
│   ├── main/omnia.env            and catalog_rhel.json
│   ├── repo_manager/
│   ├── image_build_manager/
│   ├── orchestrator/
│   └── build_stream/
└── test/
    ├── repo_manager/  image_build_manager/  orchestrator/  build_stream/
```

Edit the files for your site now or later in the GitLab web editor (networks, catalog, PXE mapping
and so on). They are described in the Omnia input documentation.

---

## 4. Edit `pipeline_config.yml`

Open `pipeline_config.yml` in the repository. The pipeline reads this file from the commit it runs,
so you change settings by committing it. For Build Stream set at least:

```yaml
global:
  clusters: "cluster1"          # comma list; each name needs its own section below
  build_stream_enable: "true"   # run .gitlab-ci-build-stream.yml
  utils_enable: "false"

cluster1:
  connection:
    target_ip: "10.0.0.100"     # the OIM
    target_user: "root"
  omnia:
    repo: "https://github.com/dell/omnia.git"
    branch: "main"
    install_path: "/root/omnia"
  vault:
    server_url: "https://<openbao-host>:8200"
    auth_role: "gitlab-role"
    secret_path: "secret/data/omnia"
  pipeline:
    pipeline_mode: "default"    # default | deploy | cleanup
    domains: "default"          # for Build Stream: repo_manager, image_build_manager, orchestrator, build_stream
    test_mode: "true"
    dataset: ""                 # a folder under clusters/<cluster>/inputs/, or empty
```

Leave the other keys at their defaults unless you know you need them. [CONFIGURATION.md](CONFIGURATION.md)
describes every key. Section 6 shows how each key becomes a CI/CD variable.

---

## 5. Commit and push

```bash
git add -A
git commit -m "Add pipeline and input files"
git push -u origin main
```

Check: in GitLab, **Code > Repository** shows `.gitlab-ci.yml`, `pipeline_config.yml` and the
`clusters/` folder on `main`.

(If the push is rejected because `main` is protected on an empty project, push once as Owner, or
create the first commit with the web editor.)

---

## 6. Create the CI/CD variables

Go to the project, **Settings > CI/CD > Variables > Add variable**. Use type **Variable** unless
the table says **File**. Leave **Expand variable reference** at its default.

A value that is set in `pipeline_config.yml` wins. A value that is empty there falls back to the
CI/CD variable of the same name, so you only need to create the variables below that are **not**
filled in the file. The minimum for Build Stream is the secrets in 6.1 and the host key in 6.2.

### 6.1 Secrets (always set these in GitLab, never in the file)

| Key | Type | Flags | Value |
|---|---|---|---|
| `CLUSTER1_TARGET_PASS` | Variable | Protected | SSH password of the OIM user |
| `PIPELINE_API_TOKEN` | Variable | Protected, Masked | Optional. Project access token with scope `read_api`, role Reporter. Lets the summary read stage logs for the HTML report |
| `SMTP_USER` / `SMTP_PASSWORD` | Variable | Masked | Optional, only when your SMTP server needs a login |

Protected variables are only passed to pipelines on protected branches. `main` is protected by
default; if you run the pipeline from another branch, do not mark the variable Protected.

### 6.2 OIM host key (required)

The jobs refuse to connect to an OIM whose SSH host key is not known.

1. From the runner host (or any host that reaches the OIM):
   ```bash
   ssh-keyscan -T 10 -t ed25519,ecdsa,rsa <OIM_IP>
   ```
2. Confirm it is the right machine. On the OIM:
   ```bash
   ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ```
   and compare the fingerprint with `ssh-keygen -lf` of the scanned line.
3. Add a variable:

   | Key | Type | Flags | Value |
   |---|---|---|---|
   | `CLUSTER1_SSH_KNOWN_HOSTS` | **File** | Protected | the `ssh-keyscan` output (the lines that do not start with `#`), ending with a newline |

(`PIPELINE_SSH_SKIP_HOST_KEY=true` skips the check. Do not use it outside a throwaway lab.)

### 6.3 Pipeline settings (only if you did not put them in `pipeline_config.yml`)

Replace `CLUSTER1` with your cluster name in capitals.

| Key | Example value |
|---|---|
| `CLUSTERS` | `cluster1` |
| `BUILD_STREAM_ENABLE` | `true` |
| `UTILS_ENABLE` | `false` |
| `CLUSTER1_TARGET_IP` | `10.0.0.100` |
| `CLUSTER1_TARGET_USER` | `root` |
| `CLUSTER1_OMNIA_REPO` | `https://github.com/dell/omnia.git` |
| `CLUSTER1_OMNIA_BRANCH` | `main` |
| `CLUSTER1_OMNIA_INSTALL_PATH` | `/root/omnia` |
| `CLUSTER1_BAO_SERVER_URL` | `https://<openbao-host>:8200` |
| `CLUSTER1_BAO_AUTH_ROLE` | `gitlab-role` |
| `CLUSTER1_BAO_DATA_PATH` | `secret/data/omnia` |
| `CLUSTER1_PIPELINE_MODE` | `default` |
| `CLUSTER1_DOMAINS` | `default` |
| `CLUSTER1_ENABLE_SETUP` | `false` |
| `CLUSTER1_TEST_MODE` | `true` |
| `CLUSTER1_DRY_RUN` | `false` |
| `CLUSTER1_VERBOSE` | `false` |
| `CLUSTER1_SKIP_STAGES` | (empty) |
| `CLUSTER1_DATASET` | (empty, or a dataset folder name) |

Optional: `EMAIL_RECIPIENTS`, `EMAIL_SENDER`, `SMTP_SERVER`, `SMTP_PORT` for the summary email;
`<CLUSTER>_*_TAGS` for deploy tags; `<CLUSTER>_TEST_*_CMD` for test commands; `<CLUSTER>_PXEBOOT_MIN_NODES`,
`<CLUSTER>_ALLOW_DEGRADED_PXEBOOT`. Their names and defaults are in `pipeline_config.yml` and
[CONFIGURATION.md](CONFIGURATION.md).

---

## 7. Optional: test credentials

If the domain tests need credentials that you do not keep in OpenBao, add:

| Key | Type | Flags | Value |
|---|---|---|---|
| `CLUSTER1_TEST_CREDS` | **File** | Protected | the content of `test_creds.yml` |

---

## 8. Set up OpenBao to trust this GitLab

Build Stream fetches the credentials of repo_manager, image_build_manager, orchestrator and
build_stream from OpenBao. Each job presents a short-lived JWT (`VAULT_ID_TOKEN`) whose audience is
`BAO_SERVER_URL`. On the OpenBao host:

```bash
bao auth enable jwt
bao write auth/jwt/config \
    oidc_discovery_url="https://<gitlab-host>" \
    bound_issuer="https://<gitlab-host>" \
    oidc_discovery_ca_pem=@/tmp/gitlab.crt      # only for a self-signed or private-CA GitLab

bao policy write gitlab-policy gitlab-policy.hcl   # read/list secret/data/omnia/*

bao write auth/jwt/role/gitlab-role \
    role_type="jwt" \
    policies="gitlab-policy" \
    token_explicit_max_ttl=3600 \
    user_claim="user_email" \
    bound_audiences="https://<openbao-host>:8200"
```

Store one secret per domain under `secret/omnia/`: `repo_manager`, `image_build_manager`,
`orchestrator`, `build_stream`. Full steps, the policy file and the secret fields are in
[OPENBAO_SETUP.md](OPENBAO_SETUP.md).

Check: `bao read auth/jwt/role/gitlab-role` shows the role, and `https://<gitlab-host>/.well-known/openid-configuration`
opens from the OpenBao host.

---

## 9. Register a runner

The pipeline jobs carry no `tags:`, so the runner must accept **untagged jobs**. Jobs run `python3`,
`ssh` and `sshpass` on the runner, so use a shell executor on a host with those installed.

1. Prepare the runner host:
   ```bash
   sudo dnf install -y python3 python3-pyyaml python3-requests git openssh-clients rsync
   sudo dnf install -y sshpass          # EPEL, or an enabled repository on RHEL
   ```
2. In GitLab: project **Settings > CI/CD > Runners > New project runner** (or ask an administrator
   for a group or instance runner). Leave **Run untagged jobs** ticked. Create it and copy the
   runner authentication token (`glrt-...`).
3. On the runner host, install `gitlab-runner` from the GitLab runner package repository and register it:
   ```bash
   sudo gitlab-runner register --non-interactive \
       --url https://<gitlab-host> \
       --token glrt-xxxxxxxx \
       --executor shell \
       --name omnia-runner
   # self-signed GitLab: add  --tls-ca-file /path/to/gitlab.crt
   sudo systemctl enable --now gitlab-runner
   ```
4. If GitLab uses a private CA, also trust it system-wide on the runner host so `git`, `curl` and
   Python `requests` accept it:
   ```bash
   sudo cp gitlab.crt /etc/pki/ca-trust/source/anchors/ && sudo update-ca-trust extract
   ```

Check: **Settings > CI/CD > Runners** shows the runner with a green dot (online). From the
`gitlab-runner` user, `ssh root@<OIM_IP> true` must not hang on a prompt once the host key is known.

---

## 10. Validate and run

1. **Lint the pipeline:** **Build > Pipeline editor** shows the `.gitlab-ci.yml` of `main`
   with "Pipeline syntax is correct".
2. **Dry run first:** set `dry_run: "true"` in `pipeline_config.yml` (or `CLUSTER1_DRY_RUN=true`),
   commit, then **Build > Pipelines > New pipeline** on `main`. Every job prints what it would do on the OIM and
   changes nothing.
3. In the pipeline you should see `config`, then `trigger_pipelines` which starts one child
   pipeline per cluster. With `build_stream_enable: "true"` the child stages are
   `initialization`, `cleanup_*`, `setup_main`, `test_main_installation`, `prepare_base`,
   `test_repo_manager`, `test_image_build_manager`, `test_orchestrator`, `build_stream`,
   `test_build_stream` and `summary`.
4. Set `dry_run` back to `"false"` and run again for the real deployment.

Pipeline source rules: it starts from **New pipeline** (web), a schedule, the API or a trigger token.
Pushes alone do not start it.

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Pipeline does not start | A push does not trigger it. Use **New pipeline**, a schedule or the API |
| Job stays "pending", "no runners" | The runner is offline, or **Run untagged jobs** is off |
| Child pipelines are the cluster pipeline, not Build Stream | `BUILD_STREAM_ENABLE` (or `global.build_stream_enable`) is not `true` |
| `initialization` fails: host key not known | `CLUSTER1_SSH_KNOWN_HOSTS` is missing, is not type File, or is Protected while the branch is not (section 6.2) |
| `initialization` fails on SSH login | Wrong `CLUSTER1_TARGET_IP`, `_TARGET_USER` or `_TARGET_PASS`; a Protected `TARGET_PASS` on an unprotected branch is empty |
| `prepare_base` or `build_stream` fails fetching credentials | OpenBao unreachable from the runner, the JWT role or `bound_audiences` does not match `BAO_SERVER_URL`, or the secrets are missing (section 8) |
| `sshpass: command not found` | Install `sshpass` on the runner host (section 9) |
| TLS errors from the runner | The GitLab or OpenBao CA is not trusted on the runner host |
| Summary report has no runner lines | `PIPELINE_API_TOKEN` is not set (a warning, not a failure) |

More cases: [TROUBLESHOOTING.md](TROUBLESHOOTING.md) and [BUILD_STREAM_PIPELINE.md](BUILD_STREAM_PIPELINE.md).
