### keys and tokens
* postgres db
* rabbitMQ broker
* docker image registry proxy [it'is and AWS]
* docker image registry AWS S3 bucket [secret/token]
* S3 storage (AWS and minio)
* datcore platform credentials

### certificates
* ssl certs from letsencrypt for registry.simcore.io will expire every 90 days --> cronjob

### accounts
* simio supports only one key/token pair at once --> User will not have their own storage