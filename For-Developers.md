## Build and push to [quay.io](https://quay.io/repository/ebi-ait/biovalidator)
```shell
docker build -t biovalidator .
docker login quay.io -u <username>
docker tag biovalidator quay.io/ebi-ait/biovalidator:<tag>
docker push quay.io/ebi-ait/biovalidator:<tag>
```