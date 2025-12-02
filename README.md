# Configure gitlab-runner on a host for podman

## steps for root
```bash
dnf install gitlab-runner podman-plugins
```

```bash
usermod --add-subuids 100000-165535 --add-subgids 100000-165535 gitlab-runner
```

```bash
passwd gitlab-runner
```

## steps for gitlab-runner 

```bash
ssh gitlab-runner@<server>
```

```bash
export XDG_RUNTIME_DIR=/run/user/$UID

systemctl --user --now enable podman.socket
systemctl status --user podman.socket| grep Listen
     Listen: /run/user/993/podman/podman.sock

exit
```

## Steps for root

```bash
loginctl enable-linger gitlab-runner
gitlab-runner register --executor "docker"

cat /etc/gitlab-runner/config.toml 
concurrent = 1
check_interval = 0
shutdown_timeout = 0

[session_server]
  session_timeout = 1800

[[runners]]
  name = "host-runner"
  url = "http://<gitlab-server>"
  id = 5
  token = "<gitlab_token>"
  token_obtained_at = 2025-12-01T10:57:40Z
  token_expires_at = 0001-01-01T00:00:00Z
  executor = "docker"
  [runners.cache]
    MaxUploadedArchiveSize = 0
    [runners.cache.s3]
    [runners.cache.gcs]
    [runners.cache.azure]
  [runners.docker]
    host = "unix:///run/user/<gitlab-runner-id>/podman/podman.sock"
    tls_verify = false
    image = "<local-default-image>"
    pull_policy = "never"
    privileged = false
    disable_entrypoint_overwrite = false
    oom_kill_disable = false
    disable_cache = false
    volumes = ["/cache"]
    shm_size = 0
    network_mtu = 0
  [runners.feature_flags]
    FF_NETWORK_PER_BUILD = true
```

```bash
systemctl enable --now gitlab-runner
```
