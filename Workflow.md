## Introduction

La source SDK offre deux principes de fonctionnement:
The SDK source offer two fonctionnemnt types:

1. [[Polling]]&nbsp;(**mandatory**)
2. [[Send API|Send-API]] (not mandatory)

Polling is the basic principle and **have to** be realised to validate the implementation of the SDK source. If his synchronisation failed, you will not be able to send or receive a payload.

Send API allow to send `actions` whenever. You gain in responsiveness and you not have to wait the polling request to import messages in RCED console.

The two methods are avalaible and it's possible to use it together, or not.

## Exemple

![sdk_workflow][workflow]

It allows communication between different entities. Here, a protocol platform realizes the communication between an external chat solution and the RCED console. Although [[Polling]] is in place and active, the platform uses the [[Send API|Send-API]] to communicate with the platform in real time. This configuration therefore uses the two modes of communication in symbiosis.

[workflow]: https://dimelo.s3.amazonaws.com/custom-v2/web-factory/sdk_source_workflow.png
