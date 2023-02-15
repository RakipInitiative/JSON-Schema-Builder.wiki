# JSON Schema Builder

The App: http://jsonschemaeditorangularjs.s3-website.eu-central-1.amazonaws.com/index.html

1. [User Guide](https://github.com/RakipInitiative/JSON-Schema-Builder/wiki/User-Guide)

## Background 

The [RAKIP-Initiative](https://foodrisklabs.bfr.bund.de/rakip-initiative/) develops and maintains the [FSKX](https://foodrisklabs.bfr.bund.de/fskx-food-safety-knowledge-exchange-format/) file format to annotate and exchange risk-assessment models. The model metadata is a JSON document which is based on a JSON schema. Multiple development projects rely on this schema, using generated libraries and user interfaces to handle FSKX data. 
This JSON-Schema-Builder App was developed to:
- find a better way of visualizing JSON schema with editor functionality
- have a single point of truth for our FSKX related development projects
- versioning the JSON schemas
- reduce the amount of work necessary to adopt FSKX for development projects by auto-generating API client libraries 

## Features
- user-friendly viewer for JSON schemas
- edit JSON schemas ( [github-resource](http://jlblcc.github.io/json-schema-viewer) )
- maintain and update a JSON schema (versioning by GitHub)
- download the schema from the UI
- generate and download API client libraries (SDK generation) based on the selected schema (using [openapi-generator-cli](https://github.com/OpenAPITools/openapi-generator-cli))

