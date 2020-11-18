```bash
rm -rf api-client
docker run --rm -v ${PWD}:/local swaggerapi/swagger-codegen-cli:2.4.17 generate -i https://beer-workshop-dev.allaboutapps.at/swagger.yml -l dart -o /local/api-client --additional-properties modelPropertyNaming=original -DsupportingFiles -Dmodels
```