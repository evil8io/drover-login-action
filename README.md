<p align="left">
  <img src="https://img.shields.io/github/license/evil8io/drover-login-action"/>
  <a href="https://github.com/evil8io/drover-login-action/releases">
    <img src="https://img.shields.io/github/v/release/evil8io/drover-login-action"/>
  </a>
  <a href="https://github.com/evil8io/drover-login-action/actions/workflows/ci.yml">
    <img src="https://github.com/evil8io/drover-login-action/actions/workflows/ci.yml/badge.svg"/>
  </a>
</p>

# drover-login-action

**drover-login-action** is a GitHub Action for a workflow that deploys to a project of a cluster that Rancher manages. The action logs in to [OpenBao](https://openbao.org) with the OIDC token of the workflow. OpenBao returns a short-lived token of a ServiceAccount of the project. The action writes a kubeconfig for that token. In the later steps of the job, `helm` connects to the cluster through Rancher, without a stored secret.

## Requirements

- [drover](https://github.com/evil8io/drover) must be installed in Rancher.
- The project must have a [trust statement](#trust-statement) for the repository.
- The job must have the permission `id-token: write`.

## Usage

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v5

      - uses: evil8io/drover-login-action@v0
        with:
          openbao-url: https://rancher-tokens.example.com
          rancher-url: https://rancher.example.com
          cluster: c-m-4x2kq7bd
          project: p-abc12
          role: project-member
          statement: deploy-main
          namespace: shop

      - run: helm upgrade --install shop ./chart
```

Before release 1.0, a minor release can contain a breaking change. We move the tag `v0` to each release.

## Trust statement

With a trust statement, a project owner declares which workflows get a token. In the Rancher UI, edit the project and open the tab **Labels & Annotations**. Add the annotation `drover.evil8.io/trust-policy` with your statements as its value:

```json
{
  "statements": [
    {
      "name": "deploy-main",
      "jwt": {
        "issuer": "github",
        "claims": {"repository_id": "123456789", "ref": "refs/heads/main"}
      },
      "role": "project-member"
    }
  ]
}
```

| Key | Value |
|---|---|
| `name` | The name must be unique in the project. Use only lowercase letters, digits, and dashes. Pass the name in the input `statement`. |
| `claims` | The claims that the [GitHub OIDC token](https://docs.github.com/en/actions/concepts/security/openid-connect) of the workflow must contain. Each value must be a string or a list of strings. Do not use wildcards. |
| `role` | The role must be `project-owner`, `project-member`, or `read-only`. Pass the role in the input `role`. |

To get the repository ID, run `gh api repos/<owner>/<repo> --jq .id`.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `openbao-url` | yes | | The URL of OpenBao. It must start with `https://`. Do not add a path. |
| `rancher-url` | yes | | The URL of Rancher. It must start with `https://`. Do not add a path. |
| `cluster` | yes | | The ID of the Rancher cluster. |
| `project` | yes | | The ID of the Rancher project. |
| `role` | yes | | The project role of the token. It must equal the `role` of the trust statement. |
| `statement` | yes | | The name of the trust statement. |
| `issuer` | no | `github` | The name of the JWT issuer in OpenBao. |
| `audience` | no | the OpenBao URL | The audience of the OIDC token. |
| `ttl` | no | | The lifetime of the token, for example `30m`. |
| `namespace` | no | | The namespace of the kubeconfig context. |
| `kubeconfig` | no | a new file under `RUNNER_TEMP` | The path of the kubeconfig. It must be an absolute path. |
| `export-kubeconfig` | no | `true` | With `true`, the action sets `KUBECONFIG` for the later steps of the job. |
| `ca-certificate` | no | | The PEM certificates of the private CA of OpenBao and Rancher. |
| `insecure-skip-tls-verify` | no | `false` | With `true`, the TLS certificates of OpenBao and Rancher are not verified. Do not set it together with `ca-certificate`. |

To find the cluster ID and the project ID, edit the project in the Rancher UI. The URL of that page contains `<cluster ID>/<project ID>`.

## Outputs

| Output | Description |
|---|---|
| `kubeconfig` | The path of the kubeconfig. |
| `server` | The URL of the cluster API through Rancher, `<rancher-url>/k8s/clusters/<cluster>`. |
| `token` | The ServiceAccount token. The runner masks it in the log. |
| `expires-in` | The lifetime of the token in seconds. |

## The token

- The token has the rights of the project role in every namespace of the project: `admin` for `project-owner`, `edit` for `project-member`, and `view` for `read-only`.
- Do not set `ttl` to more time than the job needs, because you cannot revoke a token.

## License

[Apache License 2.0](LICENSE)
