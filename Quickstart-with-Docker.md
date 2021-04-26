1) Make sure you have Docker available in your local machine
2) Clone and move to the repository directory (alternatively, you can download the repository from [here](https://github.com/elixir-europe/biovalidator/archive/refs/heads/dev.zip))
```
git clone https://github.com/elixir-europe/biovalidator.git
```
3) Go to the repository directory
```
cd biovalidator
```
4) Pull the docker image
```shell
docker pull quay.io/ebi-ait/biovalidator:1.0.0
```
5) Run using given examples in the repository
```
docker run quay.io/ebi-ait/biovalidator:1.0.0 --schema=./examples/schemas/test-schema.json --json=./examples/objects/test-schema-valid.json
```
