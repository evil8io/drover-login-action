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

The action needs a Rancher with [drover](https://github.com/evil8io/drover), a set of tenancy extensions for Rancher.

## Requirements

- The project has a trust statement for the repository. See [Trust statement](#trust-statement).
- The job has the permission `id-token: write`.
- The runner can connect to OpenBao and to Rancher.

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

Before release 1.0, a minor release can contain a breaking change. We move the tag `v0` to each release. Pin a release tag or a commit when your workflow must not get such a change.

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

With this statement, the workflows on the branch `main` of the repository with the ID `123456789` get a token with the role `project-member`.

| Key | Value |
|---|---|
| `name` | A unique name with lowercase letters, digits, and dashes. Pass it in the input `statement`. |
| `issuer` | `github` |
| `claims` | The claims that the [GitHub OIDC token](https://docs.github.com/en/actions/concepts/security/openid-connect) of the workflow must contain. A value is a string or a list of strings, without wildcards. |
| `role` | `project-owner`, `project-member`, or `read-only`. Pass it in the input `role`. |

To get the repository ID, run `gh api repos/<owner>/<repo> --jq .id`.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `openbao-url` | yes | | The `https` URL of OpenBao, without a path, for example `https://rancher-tokens.example.com`. |
| `rancher-url` | yes | | The `https` URL of Rancher, without a path, for example `https://rancher.example.com`. |
| `cluster` | yes | | The ID of the Rancher cluster, for example `c-m-4x2kq7bd`. |
| `project` | yes | | The ID of the Rancher project, for example `p-abc12`. |
| `role` | yes | | The project role of the token: `project-owner`, `project-member`, or `read-only`. |
| `statement` | yes | | The name of the trust statement. |
| `issuer` | no | `github` | The name of the JWT issuer in OpenBao. |
| `audience` | no | the OpenBao URL | The audience of the OIDC token. |
| `ttl` | no | | The lifetime of the token, for example `30m`. |
| `namespace` | no | | The namespace of the kubeconfig context. |
| `kubeconfig` | no | a new file under `RUNNER_TEMP` | The absolute path of the kubeconfig. |
| `export-kubeconfig` | no | `true` | With `true`, the action sets `KUBECONFIG` to the path of the kubeconfig for the later steps of the job. |
| `ca-certificate` | no | | One or more PEM certificates of the private CA that signed the TLS certificates of OpenBao and Rancher. For the requests to OpenBao, the action trusts only these certificates. The action writes the certificates into the kubeconfig for Rancher. |
| `insecure-skip-tls-verify` | no | `false` | With `true`, the action does not verify the TLS certificate of OpenBao. The action also writes `insecure-skip-tls-verify: true` into the kubeconfig for Rancher. A host between the runner and OpenBao or Rancher can then read the tokens. The action fails when you also set `ca-certificate`. |

To find the cluster ID and the project ID, edit the project in the Rancher UI. The URL of that page contains `<cluster ID>/<project ID>`, for example `c-m-4x2kq7bd/p-abc12`.

## Outputs

| Output | Description |
|---|---|
| `kubeconfig` | The path of the kubeconfig. |
| `server` | The URL of the cluster API through Rancher, `<rancher-url>/k8s/clusters/<cluster>`. |
| `token` | The ServiceAccount token. The runner masks it in the log. |
| `expires-in` | The lifetime of the token in seconds, as OpenBao reports it. |

## The token

- The token has the rights of the project role in every namespace of the project: `admin` for `project-owner`, `edit` for `project-member`, and `view` for `read-only`.
- When a job needs the token for a longer time, set `ttl` or run the action again.
- Do not set `ttl` to more time than the job needs, because you cannot revoke a token.

## License

[Apache License 2.0](LICENSE)
