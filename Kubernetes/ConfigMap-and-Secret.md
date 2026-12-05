# Kubernetes ConfigMap and Secret -- Interview Revision Notes

## 1. ConfigMap

### Definition

A **ConfigMap** is a Kubernetes API object used to store non-sensitive
configuration data as key-value pairs. It separates application
configuration from container images, so the same image can be used in
different environments.

Typical values: - Application environment (`APP_ENV`) - Database
hostname (`DB_HOST`) - Database port (`DB_PORT`) - Feature flags and
non-sensitive application settings

Do not store passwords, API tokens, private keys, or other sensitive
values in a ConfigMap.

### Create a ConfigMap imperatively

``` bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=APP_PORT=8080
```

From a file:

``` bash
kubectl create configmap app-config --from-file=application.properties
```

### Create a ConfigMap declaratively

``` yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  APP_PORT: "8080"
  DB_HOST: "mariadb-service"
```

Apply it:

``` bash
kubectl apply -f configmap.yaml
```

### Use a ConfigMap in a Pod

#### A. Load all keys as environment variables with `envFrom`

``` yaml
envFrom:
  - configMapRef:
      name: app-config
```

Every key in the ConfigMap is made available as an environment variable.

#### B. Load one key with `valueFrom`

``` yaml
env:
  - name: APP_ENV
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: APP_ENV
```

This selects one key and maps it to the specified environment-variable
name.

#### C. Mount ConfigMap data as files

``` yaml
volumes:
  - name: config-volume
    configMap:
      name: app-config

containers:
  - name: app
    image: nginx
    volumeMounts:
      - name: config-volume
        mountPath: /etc/app-config
        readOnly: true
```

Each ConfigMap key is projected as a file in the mounted directory. The
filename is the key and the file content is its value.

## 2. Secret

### Definition

A **Secret** is a Kubernetes API object intended to hold sensitive data
such as passwords, tokens, and credentials. Pods can consume Secret
values as environment variables or mounted files.

A Secret is not automatically secure merely because it is a Secret: -
Secret values in the `data` field are Base64-encoded, not encrypted by
Base64. - Configure encryption at rest for Secrets in etcd. - Restrict
access with RBAC and least-privilege permissions. - Avoid exposing
Secret values in terminal output, logs, screenshots, or Git
repositories.

### Create a Secret imperatively

``` bash
kubectl create secret generic db-secret \
  --from-literal=DB_USER=appuser \
  --from-literal=DB_PASSWORD='replace-with-a-secure-password'
```

### `data` versus `stringData`

`data` accepts Base64-encoded values:

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  DB_USER: YXBwdXNlcg==
  DB_PASSWORD: <BASE64_ENCODED_VALUE>
```

`stringData` accepts plain-text values in the manifest. Kubernetes
converts these values into the Secret's stored data representation when
processing the object:

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  DB_USER: appuser
  DB_PASSWORD: replace-with-a-secure-password
```

`stringData` is convenient for examples and controlled workflows, but it
does not make a plaintext password safe to commit to Git. For
production, use a secure secret-delivery workflow, such as an external
secret manager or an appropriately protected deployment pipeline.

Base64 demonstration:

``` bash
echo -n 'appuser' | base64
echo -n 'YXBwdXNlcg==' | base64 --decode
```

The `-n` option prevents `echo` from adding a newline to the value.

### Secret type

`type: Opaque` is the common type for arbitrary key-value Secret data.
Kubernetes also supports purpose-specific Secret types, such as Docker
registry credentials and TLS certificates.

### Use a Secret in a Pod

#### A. Load all keys as environment variables

``` yaml
envFrom:
  - secretRef:
      name: db-secret
```

#### B. Load one Secret key

``` yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: DB_PASSWORD
```

#### C. Mount Secret data as files

``` yaml
volumes:
  - name: secret-volume
    secret:
      secretName: db-secret

containers:
  - name: app
    image: nginx
    volumeMounts:
      - name: secret-volume
        mountPath: /etc/app-secrets
        readOnly: true
```

Secret keys are projected as files. Protect the container and filesystem
access to those files.

## 3. `envFrom` versus `valueFrom`

  -----------------------------------------------------------------------
  Feature                 `envFrom`               `valueFrom`
  ----------------------- ----------------------- -----------------------
  Purpose                 Imports all eligible    Imports one selected
                          keys from a referenced  key
                          ConfigMap or Secret     

  ConfigMap reference     `configMapRef`          `configMapKeyRef`

  Secret reference        `secretRef`             `secretKeyRef`

  Control                 Convenient for          More precise control
                          importing a set of      over individual
                          values                  variables
  -----------------------------------------------------------------------

Example:

``` yaml
containers:
  - name: app
    image: nginx
    envFrom:
      - configMapRef:
          name: app-config
      - secretRef:
          name: db-secret
    env:
      - name: LOG_LEVEL
        valueFrom:
          configMapKeyRef:
            name: app-config
            key: APP_ENV
```

Note: Avoid defining the same environment-variable name through multiple
sources because precedence can become confusing. Use clear, unique keys.

## 4. ConfigMap versus Secret

  -----------------------------------------------------------------------
  ConfigMap                           Secret
  ----------------------------------- -----------------------------------
  Intended for non-sensitive          Intended for sensitive
  configuration                       configuration

  Examples: hostname, port,           Examples: password, token,
  environment name                    credential

  Values are not automatically        `data` values use Base64
  Base64-encoded by the API           representation

  Does not provide Secret-specific    Supports Secret-specific access and
  handling                            volume handling

  Access should still be controlled   Access should be tightly restricted
  -----------------------------------------------------------------------

Both can be consumed as environment variables or mounted as volumes.
Neither object automatically causes an application to reload its
configuration.

## 5. Immutable ConfigMaps and Secrets

An immutable object cannot have its data changed after it is created.

ConfigMap example:

``` yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config-v1
immutable: true
data:
  APP_ENV: "production"
```

Secret example:

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret-v1
type: Opaque
immutable: true
stringData:
  DB_USER: appuser
  DB_PASSWORD: replace-with-a-secure-password
```

Important points: - The data of an immutable ConfigMap or Secret cannot
be changed. - Its `immutable` setting cannot be changed back to
`false`. - To change its data, create a replacement object (often with a
new versioned name), update the workload to reference it, and then
remove the old object when safe. - Immutability helps prevent accidental
changes and can reduce API-server watch load.

## 6. What happens when configuration is updated?

### Environment variables

If a ConfigMap or Secret is consumed as environment variables, existing
containers do **not** receive changed values automatically. Environment
variables are established when the container starts.

For a Deployment, restart its Pods so new containers load the updated
values:

``` bash
kubectl rollout restart deployment/student-backend
kubectl rollout status deployment/student-backend
```

### Volume mounts

When a ConfigMap or Secret is mounted as a volume, Kubernetes updates
the projected files eventually after the object changes. The update is
not necessarily instantaneous. The application must detect and reload
the changed files itself.

**Important exception:** A ConfigMap or Secret mounted using `subPath`
does not receive automatic projected-volume updates.

### Does Kubernetes restart a Deployment automatically?

No. Updating a ConfigMap or Secret does not, by itself, trigger a
Deployment rollout. Teams can automate rollouts using checksum
annotations in workload templates or a suitable configuration-reloader
tool.

## 7. RBAC and Secret security

RBAC means **Role-Based Access Control**. It controls which users,
groups, and ServiceAccounts can perform which actions on Kubernetes
resources.

Key RBAC objects: - **Role:** Defines permissions within one
namespace. - **RoleBinding:** Grants a Role (or a ClusterRole's
permissions within that namespace) to subjects in that namespace. -
**ClusterRole:** Defines reusable permissions, including permissions for
cluster-scoped resources. - **ClusterRoleBinding:** Grants a ClusterRole
across the cluster.

Example: a Role that allows reading Pods but does not grant Secret
access:

``` yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: development
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

A Role alone does not grant permissions; bind it to a subject with a
RoleBinding.

Security best practices: 1. Enable encryption at rest for Secrets in
etcd. 2. Use RBAC to restrict who can read, create, update, or delete
Secrets. 3. Follow least privilege; do not grant broad Secret access
unnecessarily. 4. Avoid committing real credentials to Git. 5. Avoid
printing Secret values in logs or shared terminal sessions. 6. Consider
an external secret manager, such as AWS Secrets Manager or HashiCorp
Vault, with a secure integration. 7. Use read-only mounts where
practical and restrict access inside containers. 8. Rotate credentials
and update workloads using a controlled process.

## 8. Complete practical example: Deployment + ConfigMap + Secret

Scenario: a student-registration backend needs a database hostname,
port, database name, username, and password.

The following is a learning example. Replace the image with your actual
backend image. The example assumes a database Service named
`mariadb-service` exists in the same namespace and that the application
expects the listed environment-variable names.

### Suggested directory

``` text
student-app/
├── configmap.yaml
├── secret.yaml
└── deployment.yaml
```

### `configmap.yaml`

``` yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: student-config
data:
  DB_HOST: "mariadb-service"
  DB_PORT: "3306"
  DB_NAME: "student_db"
  APP_ENV: "production"
```

### `secret.yaml`

``` yaml
apiVersion: v1
kind: Secret
metadata:
  name: student-secret
type: Opaque
stringData:
  DB_USER: "appuser"
  DB_PASSWORD: "replace-with-a-secure-password"
```

Do not use the example password in a real environment. Do not commit
real Secret manifests containing credentials to a public or shared
repository.

### `deployment.yaml`

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: student-backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: student-backend
  template:
    metadata:
      labels:
        app: student-backend
    spec:
      containers:
        - name: backend
          image: your-registry/student-backend:tag
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: student-config
            - secretRef:
                name: student-secret
```

The image name is a placeholder. Use an image that exists in your
registry and listens on the configured container port.

### Apply the resources

``` bash
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f deployment.yaml
```

Or apply all manifests in the directory:

``` bash
kubectl apply -f .
```

### Verify the resources

``` bash
kubectl get configmap
kubectl get secrets
kubectl get deployments
kubectl get pods
```

Inspect the ConfigMap:

``` bash
kubectl describe configmap student-config
```

Inspect Secret metadata without printing its values:

``` bash
kubectl describe secret student-secret
```

Check Deployment rollout:

``` bash
kubectl rollout status deployment/student-backend
```

Check logs:

``` bash
kubectl logs deployment/student-backend
```

If needed, inspect a Pod:

``` bash
kubectl describe pod <pod-name>
```

Avoid commands that print all environment variables when Secret values
may be exposed in terminal history, logs, screenshots, or shared
sessions.

## 9. Troubleshooting

  ------------------------------------------------------------------------------------------
  Symptom                        Possible cause          What to check
  ------------------------------ ----------------------- -----------------------------------
  `CreateContainerConfigError`   Referenced              Check object names, namespace, and
                                 ConfigMap/Secret or     key names
                                 required key is missing 

  Pod cannot start               Invalid manifest,       `kubectl describe pod <pod-name>`
                                 image, or container     
                                 configuration           

  Application uses old           Existing container has  Roll out the Deployment
  environment value              not restarted           

  Mounted configuration appears  Projection update is    Check mount configuration and
  old                            pending, `subPath` is   application reload behavior
                                 used, or application    
                                 has not reloaded        

  Database connection fails      Incorrect hostname,     Check Service, database readiness,
                                 port, credentials, or   application logs, and
                                 network path            Secret/ConfigMap references

  Secret value is rejected       Wrong value or encoding Check the source value and Base64
                                 in `data`               encoding; consider `stringData` for
                                                         controlled manifest generation
  ------------------------------------------------------------------------------------------

Useful commands:

``` bash
kubectl get cm
kubectl get secrets
kubectl get deployments
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl rollout status deployment/<deployment-name>
kubectl rollout restart deployment/<deployment-name>
kubectl auth can-i get secrets -n <namespace>
```

Use `kubectl auth can-i` to check the permissions of the identity
executing the command. To check another identity, use impersonation only
if you are authorized to do so.

## 10. Interview questions and answers

### Q1. What is a ConfigMap?

A ConfigMap is a Kubernetes object used to store non-sensitive
configuration data as key-value pairs. It separates configuration from
the container image.

### Q2. What is a Secret?

A Secret is a Kubernetes object designed to store sensitive information
such as passwords, tokens, and credentials.

### Q3. What is the difference between ConfigMap and Secret?

ConfigMap is intended for non-sensitive configuration, whereas Secret is
intended for sensitive data and supports Secret-specific handling.
Secret data is not automatically encrypted simply because it is
Base64-encoded.

### Q4. Is Base64 encryption?

No. Base64 is an encoding scheme. It can be decoded without a secret key
and is not encryption.

### Q5. What is the difference between `data` and `stringData` in a Secret?

`data` accepts Base64-encoded values. `stringData` accepts plain-text
values, which Kubernetes converts into the Secret's data representation.

### Q6. What is the difference between `envFrom` and `valueFrom`?

`envFrom` imports all eligible keys from a referenced ConfigMap or
Secret. `valueFrom` selects one key using `configMapKeyRef` or
`secretKeyRef`.

### Q7. Can a ConfigMap be mounted as a volume?

Yes. Kubernetes projects its keys as files in the mounted directory.

### Q8. What happens when a ConfigMap used as an environment variable is updated?

Existing containers keep their original environment values. Restart the
Pods so new containers load the updated values.

### Q9. Do mounted ConfigMap files update automatically?

Projected volume contents update eventually, but not when mounted
through `subPath`. The application must also reload the changed files.

### Q10. What is an immutable ConfigMap?

It is a ConfigMap whose data cannot be changed after creation. To use
different data, create a replacement ConfigMap and update the workload.

### Q11. Does changing a ConfigMap automatically restart a Deployment?

No. A Deployment rollout must be triggered separately or automated using
a suitable mechanism.

### Q12. How do you protect Kubernetes Secrets?

Enable encryption at rest, restrict access through RBAC, follow least
privilege, avoid committing credentials to Git, and consider an external
secret manager.

### Q13. Can one ConfigMap be used by multiple Pods?

Yes. Multiple Pods can reference the same ConfigMap, provided it is
available in their namespace.

### Q14. Can a Pod use both ConfigMap and Secret?

Yes. A container can consume both through environment variables,
individual key references, or volume mounts.

### Q15. What is RBAC?

Role-Based Access Control is Kubernetes authorization that controls
which subjects can perform which actions on resources.

## 11. Quick revision sheet

  Term              Remember
  ----------------- ---------------------------------------------
  ConfigMap         Non-sensitive configuration
  Secret            Sensitive configuration
  `data`            Base64-encoded Secret values
  `stringData`      Plain-text input for Secret creation/update
  `envFrom`         Import all keys
  `valueFrom`       Import one selected key
  Volume mount      Expose keys as files
  Immutable         Data cannot be changed after creation
  Rollout restart   Recreates Deployment Pods
  RBAC              Controls access to Kubernetes resources
  Base64            Encoding, not encryption

## 12. Final interview summary

**ConfigMap and Secret help separate configuration from application
code. ConfigMap stores non-sensitive settings, while Secret is intended
for sensitive values such as passwords and tokens. Both can be injected
into containers through environment variables or mounted as volumes.
Environment-variable values do not update in existing containers when
the source object changes, so the workload must be restarted. Mounted
projected files update eventually, except for `subPath` mounts. For
security, Secrets should be protected using encryption at rest, RBAC,
least privilege, and secure secret-management practices.**
