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

**drover-login-action** is a GitHub Action for a workflow that deploys to a project of a cluster that Rancher manages. The action logs in to [OpenBao](https://openbao.org) with the OIDC token of the workflow. OpenBao returns a token of a ServiceAccount of the project, valid for 15 minutes by default. The action writes a kubeconfig for that token. In the later steps of the job, `kubectl` and `helm` connect to the cluster through Rancher, without a stored secret.

OpenBao is part of the chart of [drover](https://github.com/evil8io/drover), a set of tenancy extensions for Rancher.

## Requirements

- A platform admin installed the drover chart in the Rancher management cluster, with `projectSync.serviceAccounts.enabled` set to `true`.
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

      - run: kubectl get pods

      - run: helm upgrade --install shop ./chart
```

Before release 1.0, a minor release can contain a breaking change. We move the tag `v0` to each release. Pin a release tag or a commit when your workflow must not get such a change.

## Trust statement

In the trust annotation of the Rancher project, a project owner declares which workflows get a token. The owner also declares the project role of the token. With the statement below, OpenBao gives the workflows on the branch `main` of the repository with the ID `123456789` a token with the role `project-member`:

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

- The repository ID is in the output of `gh api repos/<owner>/<repo> --jq .id`. GitHub keeps the ID when you rename the repository.
- `claims` can contain any claim of the [GitHub OIDC token](https://docs.github.com/en/actions/concepts/security/openid-connect) except `aud`, for example `environment` or `workflow_ref`.
- Pass the `role` of the statement in the input `role`.

### Format of the annotation

The trust annotation is an annotation of the Rancher project. Its default name is `drover.evil8.io/trust-policy`. In the Rancher UI, set it on the tab **Labels & Annotations** of the project. With `kubectl`, set it on the `projects.management.cattle.io` object in the Rancher management cluster. The name of this object is the project ID, and its namespace is the cluster ID.

The value is a JSON object of at most 16384 bytes. Its only key is `statements`, a list of statements. A statement contains `name`, `role`, and exactly one of `jwt` and `aws`. Other keys are not permitted, also not in `jwt` and `aws`.

| Key | Value |
|---|---|
| `name` | 1 to 32 lowercase letters, digits, and dashes, with a letter or a digit at each end. Each statement of the annotation must have a different name. |
| `role` | `project-owner`, `project-member`, or `read-only`. |
| `jwt.issuer` | The name of a JWT issuer of the platform. The default name for GitHub Actions is `github`. |
| `jwt.claims` | An object with one or more claims. The value of a claim is a string or a list of strings, for example `["push", "workflow_dispatch"]`. A number, a boolean, an empty string, and an empty list are not permitted. |
| `aws.arn` | The full ARN of an IAM role, without a wildcard. The ARN must start with `arn:aws:iam::`. This action does not use `aws`. |

OpenBao accepts the OIDC token of a workflow only when the token matches each claim of the statement. For a list, one value of the list must match. OpenBao compares the full value, so `*` is not a wildcard. The claim `aud` is not permitted, because the platform admin sets the audience for all statements.

### Limits of the platform

The platform admin sets these limits:

- The JWT issuers.
- The claims that each statement of an issuer must contain. The default for `github` is `repository_id`.
- The permitted values of a claim, for example of `ref`. When a statement does not contain such a claim, OpenBao still accepts only the permitted values.
- The maximum number of statements in the annotation. The default is 20, and the highest possible value is 100.
- The use of `aws`, which is off by default, and the permitted AWS accounts.

### Errors

When the document or one of its statements is not valid, the write of the annotation is denied. The annotation then keeps its old value. The error message contains the first error of each statement that is not valid, for example:

```text
The annotation drover.evil8.io/trust-policy is not valid: the statement deploy-main has the reason MissingRequiredClaim.
```

| Reason | Cause |
|---|---|
| `InvalidAuth` | The statement does not contain exactly one of the objects `jwt` and `aws`, or it contains an unknown key. |
| `UnknownIssuer` | The issuer is not a JWT issuer of the platform. |
| `InvalidClaims` | `claims` is missing or empty, contains `aud`, or contains a value that is not permitted. |
| `MissingRequiredClaim` | The statement does not contain a claim that the platform admin requires. |
| `ClaimNotAllowed` | The platform admin does not permit a value of a claim. |
| `MethodDisabled` | The login method of the statement, `jwt` or `aws`, is not enabled on the platform. |
| `WriteFailed` | drover did not write the statement to OpenBao. Ask the platform admin. This reason is only in the status annotation. |

The cause of each other reason is in its name, for example `InvalidName` or `DuplicateName`.

A stored statement can also become not valid, for example when the platform admin changes a limit. drover writes the result of each statement to a status annotation of the project. The default name of this annotation is `managed.drover.evil8.io/trust-policy-status`. With `"ready": true`, a workflow can log in with the statement. With `"ready": false`, the result contains the `reason` and a `message`.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `openbao-url` | yes | | The `https` URL of OpenBao, without a path, for example `https://rancher-tokens.example.com`. |
| `rancher-url` | yes | | The `https` URL of Rancher, without a path, for example `https://rancher.example.com`. |
| `cluster` | yes | | The ID of the Rancher cluster, for example `c-m-4x2kq7bd`. |
| `project` | yes | | The ID of the Rancher project, for example `p-abc12`. |
| `role` | yes | | The project role of the token: `project-owner`, `project-member`, or `read-only`. |
| `statement` | yes | | The name of the statement in the trust annotation of the project. |
| `issuer` | no | `github` | The name of the JWT issuer in OpenBao. |
| `audience` | no | the OpenBao URL | The audience of the OIDC token. It must equal `global.broker.audience` of the drover chart. The chart default is the OpenBao URL. |
| `ttl` | no | | The lifetime of the token, for example `30m`. The default is the default lifetime of a token on the platform. |
| `namespace` | no | | The namespace of the kubeconfig context. |
| `kubeconfig` | no | a new file under `RUNNER_TEMP` | The absolute path of the kubeconfig. |
| `export-kubeconfig` | no | `true` | With `true`, the action sets `KUBECONFIG` to the path of the kubeconfig for the later steps of the job. |
| `ca-certificate` | no | | One or more PEM certificates of the private CA that signed the TLS certificates of OpenBao and Rancher. For the requests to OpenBao, the action trusts only these certificates. The action writes the certificates into the kubeconfig for Rancher. |
| `insecure-skip-tls-verify` | no | `false` | With `true`, the action does not verify the TLS certificate of OpenBao. The action also writes `insecure-skip-tls-verify: true` into the kubeconfig for Rancher. A host between the runner and OpenBao or Rancher can then read the tokens. The action fails when you also set `ca-certificate`. |

The cluster ID and the project ID are in the output of `kubectl get projects.management.cattle.io --all-namespaces` in the Rancher management cluster.

## Outputs

| Output | Description |
|---|---|
| `kubeconfig` | The path of the kubeconfig. |
| `server` | The URL of the cluster API through Rancher, `<rancher-url>/k8s/clusters/<cluster>`. |
| `token` | The ServiceAccount token. The runner masks it in the log. |
| `expires-in` | The lifetime of the token in seconds, as OpenBao reports it. |

## The token

- With the token, a client has the Kubernetes rights of the project role in every namespace of the project. These rights are `admin` for `project-owner`, `edit` for `project-member`, and `view` for `read-only`. With `project-owner` or `project-member`, the client can also create a namespace in the project.
- When a job needs the token for longer than the default lifetime, set `ttl`, up to the maximum of the platform. You can also run the action again.
- Do not set a `ttl` above the time that the job needs. No one can revoke a single token before it expires. To revoke all tokens of a project role, a platform admin deletes the ServiceAccount of that role.

## License

[Apache License 2.0](LICENSE)
