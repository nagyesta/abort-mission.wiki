Disclaimer: I am the owner of both applications described on this page, therefore I could affect the results by my actions if I wanted to (at least in theory). In order to make the situation more clear, I have made available the demo branch which produced the results where Abort-Mission was active). If you find anything that would corrupt these results, please make sure to raise it openly, so that I can address these issues properly! Thank you!

## About the project

[Lowkey Vault](https://github.com/nagyesta/lowkey-vault) is an Azure Key Vault test double (one of the few), supporting a long list of actions with secrets, keys, and certificates. It has a Lowkey Vault App module, where unit and integration tests are verifying each class and the functionality of the REST API. Then the tested application is copied into a Docker image by the Lowkey Vault Docker module, then a container is started with the image so that we can test the functionality end-to-end.

## The problem at hand

This page will focus on the Docker module, and the more than 750 test cases executed by Cucumber. The scenarios are grouped by functionality, testing creation, import, backup, etc. but there is overlap as all of these tests must create or import an entity (secret/key/certificate) in order to test how it behaves for example when it is changed, deleted, used. Due to this Abort-Mission was set up to handle each functionality and entity type as a dependency. For example ```KeyCreate``` or ```SecretDelete```. These are added to the scenarios using Cucumber tags. This 