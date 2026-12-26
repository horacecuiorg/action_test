# action_test

<!-- github-actions-workflows -->
## GitHub Actions Workflows

本仓库 `.github/workflows/` 下共有 **9** 个 workflow：

| Workflow | 名称 | 触发 | Runner | 主要步骤 | 用到的 secrets / vars |
|---|---|---|---|---|---|
| `ali-docker.yml` | ali-docker | workflow_dispatch（inputs: dockerhub_image） | ubuntu-latest | build: uses:actions/checkout → Pull image from Docker Hub and Get Actual Image Name → Retag Docker image → Login to Aliyun Docker Registry and Push Image | secrets: ALIYUN_PASSWORD, ALIYUN_USERNAME; vars: ALIYUN_NAMESPACE3 |
| `blank.yml` | CI | workflow_dispatch | ubuntu-latest | build: uses:actions/checkout → Run a one-line script → Run a multi-line script | — |
| `dockerhub_image_lister.yml` | List Container Registry Images (Env Auth) | workflow_dispatch（inputs: dockerhub_namespace, ghcr_owner, ghcr_isUserOrOrg, use_dockerhub_auth, use_ghcr_auth） | ubuntu-latest | list_images: Checkout repository → Set up Python → Install Python dependencies → Log in to Docker Hub → Run Docker Hub Image Lister Script → Log in to GHCR → Run GHCR Image Lister Script → Consolidate and Verify JSON Outputs | secrets: DOCKER_PASSWORD, DOCKER_USERNAME, GHCR_NAMESPACE, GHCR_PAT |
| `euInit2.yml` | euInit2 | workflow_dispatch（inputs: ssh_addr, ssh_user, ssh_port, new_username, ssh_password, ssh_new_port） | ubuntu-latest | remote-ssh: uses:actions/checkout → Set up WARP → 📦 Init → SSH to remote IPv6 server using password | — |
| `hugging_face.yml` | Keep HF Space Alive | schedule cron=*/20 * * * *; workflow_dispatch | ubuntu-latest | ping: Ping Space | secrets: HF_TOKEN |
| `self-Init.yml` | self-Init | workflow_dispatch（inputs: ssh_addr, ssh_user, ssh_port, new_username, ssh_password, ssh_new_port） | self-hosted, Linux, X64, eu | remote-ssh: uses:actions/checkout → 📦 Init → SSH to remote IPv6 server using password | — |
| `self-ali.yml` | self-ali | workflow_dispatch | self-hosted, Linux, X64, ali | build: uses:actions/checkout → Run a one-line script → Run a multi-line script | — |
| `self-docker.yml` | self docker | push(paths=.github/workflows/self-docker.yml); workflow_dispatch | ubuntu-latest | build: 查看信息 → uses:actions/checkout → 再次查看信息 → Verify Docker and Node | container: ghcr.io/horacecuiorg/dockerfile/ubuntu2204:githubrunner |
| `self-eu.yaml` | self-eu | workflow_dispatch | self-hosted, Linux, X64, eu | build: uses:actions/checkout → Run a one-line script → Run a multi-line script | — |
