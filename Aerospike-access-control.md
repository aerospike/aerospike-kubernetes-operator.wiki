Aerospike Access Control includes user, role, and privilege creation and maintenance. It is only available in Aerospike Server Enterprise Edition.

For more details, visit [Aerospike access control](https://www.aerospike.com/docs/operations/configure/security/access-control/).

You can manage the Aerospike access control by configuring the `aerospikeAccessControl` section in the Aerospike cluster Custom Resource (CR) file.

For these examples assume that cluster is deployed using a file named `aerospike-cluster.yaml`.

To apply the change, after updating the `aerospikeAccessControl` section in every example, run

```sh
$ kubectl apply -f aerospike-cluster.yaml
```
## Creating a role

Add a role in `roles` list under `aerospikeAccessControl`.

Add `profiler` role.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
  .
  .
  aerospikeAccessControl:
    roles: 
      - name: profiler
        privileges: 
          - read
    users:
      - name: admin
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
```

## Adding privileges in a role

Add privileges in the desired role in `roles` list under `aerospikeAccessControl`.

Add `read-write` `privilege`.
```yaml

apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
  .
  .
  aerospikeAccessControl:
    roles: 
      - name: profiler
        privileges: 
          - read
          - read-write
    users:
      - name: admin
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
```

## Removing privileges from a role

Remove privileges from the desired role in `roles` list under `aerospikeAccessControl`.

Remove `read-write` `privilege`.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
  .
  .
  aerospikeAccessControl:
    roles: 
      - name: profiler
        privileges: 
          - read
    users:
      - name: admin
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
```

## Creating a user with roles

Create the secret for the user and add the user in `users` list under `aerospikeAccessControl`.

Create a secret containing the password for the new user by passing the password from the command line:

```sh
$ kubectl  -n aerospike create secret generic secret-name --from-literal=password='userpass'
```
Add `profileUser` user having `profiler` role.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
  .
  .
  aerospikeAccessControl:
    roles: 
      - name: profiler
        privileges: 
          - read
    users:
      - name: profileUser
        secretName: secret-name
        roles:
          - profiler

      - name: admin
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
```

## Add new roles to a user

Add roles in the desired user's `roles` list.

Add `user-admin`, `sys-admin` in `profileUser` roles list.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
  .
  .
  aerospikeAccessControl:
    roles: 
      - name: profiler
        privileges: 
          - read
    users:
      - name: profileUser
        secretName: secret-name
        roles:
          - profiler
          - user-admin
          - sys-admin

      - name: admin
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
```

## Removing roles from a user

Remove roles from the desired user's `roles` list.

Remove `sys-admin` from the `profileUser's` roles list.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
  .
  .
  aerospikeAccessControl:
    roles: 
      - name: profiler
        privileges: 
          - read
    users:
      - name: profileUser
        secretName: secret-name
        roles:
          - profiler
          - user-admin

      - name: admin
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
```

## Changing a user's password

Create a secret containing the password for Aerospike cluster `profileUser` user by passing the password from the command line:

```sh
$ kubectl  -n aerospike create secret generic new-secret --from-literal=password='newuserpass'
```
Update the `secretName` for `profileUser` to the new secret name `new-secret`.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
  .
  .
  aerospikeAccessControl:
    roles: 
      - name: profiler
        privileges: 
          - read
    users:
      - name: profileUser
        secretName: new-secret
        roles:
          - profiler
          - user-admin

      - name: admin
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
```

## Dropping a role

Remove the desired role from `roles` list under `aerospikeAccessControl`. Also remove this role from the `roles` list of all the users.

Remove `profiler` role.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
  .
  .
  aerospikeAccessControl:
    users:
      - name: profileUser
        secretName: new-secret
        roles:
          - sys-admin

      - name: admin
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
```

## Dropping a user

Remove the desired user from the `users` list under `aerospikeAccessControl`.

Remove `profileUser` user.

```yaml
apiVersion: aerospike.com/v1alpha1
kind: AerospikeCluster
metadata:
  name: aerocluster
  namespace: aerospike

spec:
.
.
  aerospikeAccessControl:
    users:
      - name: admin
        secretName: auth-secret
        roles:
          - sys-admin
          - user-admin
```