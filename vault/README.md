# Terraform modules

* https://github.com/hashicorp/terraform-aws-vault 

## Vault usage
* vault operator init 
* vault login 
* vault unseal vault audit enable file file_path=/vault/logs/audit.log
* vault audit list 

## Secrets 
### static 
* vault secrets enable kv
* vault kv put kv/foo key=value
* vault kv get kv/foo
* vault kv enable-versioning kv/
* vault kv put kv/foo key=value1
* vault kv get -version=1 kv/foo
* vault kv get -version=2 kv/foo
* vault kv delete kv/foo
* vault kv delete -versions=1 kv/foo
* vault kv undelete -versions=1 kv/foo
* vault kv destroy -versions=1 kv/foo (delete also metadata)

### Interacting with the api 

* Create a new secret called foo with a value of world

```
$ curl \
    -H "X-Vault-Token: $VAULT_TOKEN" \
    -H "Content-Type: application/json" \
    -X POST \
    -d '{ "data": { "foo": "world" } }' \
    http://127.0.0.1:8200/v1/kv/data/hello
    
```
* Read the secret:
```
$ curl \
    -H "X-Vault-Token: $VAULT_TOKEN" \
    -X GET \
    http://127.0.0.1:8200/v1/kv/data/hello    
```

### Dinamic (could be configured for aws and gcp)
* vault secrets enable -path=aws aws
* vault write aws/config/root access_key=foo secret_key=bar
#### Create role 
```
vault write aws/roles/ec2-read credential_type=iam_user policy_document=-<<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1426528957000",
      "Effect": "Allow",
      "Action": [
        "ec2:*"
      ],
      "Resource": [
        "*"
      ]
    }
  ]
}
EOF
```

#### Create new set of credentials
* vault read aws/creds/ec2-read

#### Create new aws role
```vault write aws/roles/foo credential_type=iam_user policy_document=-<<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1426528957000",
      "Effect": "Allow",
      "Action": [
        "ec2:*"
      ],
      "Resource": [
        "*"
      ]
    }
  ]
}
EOF
```
#### Read creds (take not of lease creation)
* vault read aws/creds/foo

#### Change lease duration
* vault write aws/config/lease lease=1800s lease_max=1800s
* see https://learn.hashicorp.com/vault/identity-access-management/tokens

#### Revoke cred (with lease_id)
* vault lease revoke aws/creds/foo/xQlJpKDS1ljE9Awz0aywXgbB
#### Revoke all aws creds 
* vault lease revoke -prefix aws/
* see https://www.vaultproject.io/docs/concepts/lease.html

## vault policies (per dafault there is a root policy)
* vault policy write my-policy my-policy.hcl
* 
## Encryption as a service (transit backend)
* vault secrets enable transit
### Configure a named encryption key:
* vault write -f transit/keys/foo
Encrypt
* vault write transit/encrypt/foo plaintext=$(base64 <<< "my precious") 
Decrypt
* vault write transit/decrypt/foo ciphertext=vault:v1:WB8MSIFdlssLP1kK7BciQvdX3rSlYnLy+Q6R74wb61L5WVk6xGdUig==

# Consul backend


## References
* https://www.malgregator.com/post/lessons-learned-using-vault-secret-store/

