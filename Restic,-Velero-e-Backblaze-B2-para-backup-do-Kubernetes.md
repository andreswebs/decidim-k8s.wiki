## Pré-requisitos:

* Uma conta Backblaze B2 com um bucket criado.
* Um cluster Kubernetes em execução.
* Helm instalado em sua máquina local.

## Etapas

## 1. Instalar o Velero

* Primeiro, instale o Velero em seu cluster Kubernetes usando o Helm:


`helm repo add vmware-tanzu https://vmware-tanzu.github.io/helm-charts`

`helm install velero vmware-tanzu/velero --namespace velero --create-namespace`


## 2. Configurar o Backblaze B2

Em seguida, configure o Backblaze B2 como o local de armazenamento de backup para o Velero. Substitua BUCKET_NAME, ACCOUNT_ID e APPLICATION_KEY pelos valores apropriados de sua conta Backblaze B2:

`velero install \`
    `--provider velero.io/b2 \`
    `--plugins velero/velero-plugin-for-aws:v1.2.1 \`
    `--bucket BUCKET_NAME \`
    `--backup-location-config region=region,s3ForcePathStyle="true",s3Url=urlendpoint \`
    `--uploader-type restic \`
    `--secret-file ./credentials-velero`


O arquivo credentials-velero deve ter o seguinte formato

`[default]`

`aws_access_key_id=ACCOUNT_ID`

`aws_secret_access_key=APPLICATION_KEY`

## 3. Fazer backup do cluster

Agora você pode fazer backup de seu cluster Kubernetes. Para fazer backup de todos os recursos e volumes persistentes em todos os namespaces, execute o seguinte comando:

`velero backup create CLUSTER_BACKUP`

Substitua CLUSTER_BACKUP por um nome para o backup.