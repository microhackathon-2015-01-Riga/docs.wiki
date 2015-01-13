4finance Riga Microservice Hackathon
================================

Welcome to the 4finance Riga Hackathon!

Here you find all information required for you to work during the Hackathon.

# Link to the presentation

[Presentation about microservices](https://docs.google.com/presentation/d/12pxXL-NfPQOuxeDetXIRAbrAHMmK7svw94ib0UHse6I/edit?usp=sharing)

# Ok what should I do now? 

Well, let your team pick a service and start coding. Once you commit and push, Jenkins will build that for you and upload your JAR to nexus. Next Rundeck will deploy your application to the apps server. 

Each of the microservices will have a predefined port at which it will listen to requests so you don't have to worry about that.

# I have a UI based microservice - where is my readme?!

Check this out [boot-microservice-gui-readme](https://github.com/4finance/boot-microservice-gui)

# I have a backend based microservice - where is my readme?!

Check this out [boot-microservice-readme](https://github.com/4finance/boot-microservice)

# I have to implement a microservice with a DB - what should I do?

For a relational DB use H2 in memory.

For a NoSQL one use [Fongo](https://github.com/fakemongo/fongo) in compile scope.

# How to run my microservice locally

We give you Spring profiles! Just add a system property:

```
-Dspring.profiles.active=dev
```

# Architecture

## Architecture draft

[Click to see the draft](https://docs.google.com/document/d/1yRV5DNJAhBH73bJo-s5L8wwoeJG4Ke6H45dg8_rRT84/edit?usp=sharing)

## Architecture plan

[Click to see the plan](https://drive.google.com/file/d/0B4mHLrLla3S8VHd3QXZrZ25yb1U/view?usp=sharing)

## Formats of incoming messages (only suggestion! decide yourself)

### FraudDetectionService

PUT /api/loanApplication/{loanApplicationId}

```
{
    "firstName" : "text",
    "lastName" : "text",
    "job" : "text",
    "amount" : number,
    "age" : number
}
```

###LoanApplicationDecisionMaker

PUT /api/loanApplication/{loanApplicationId}

```
{
    "firstName" : "text",
    "lastName" : "text",
    "job" : "text",
    "amount" : number,
    "fraudStatus" : "text"
}
```

GET /api/loanApplication/{loanApplicationId}
```
{
    "applicationId" : "text",
    "result" : boolean
}
```

###ClientService - janis, elvis

POST /api/client

```
{
    "firstName" : "text",
    "lastName" : "text",
    "age": number,
    "loanId" : "text" (This is actually the loan application identifier.)
}
```
###LoanApplicationService

POST /api/loanApplication

```
{
    "amount": number,
    "loanId" : "text" (This is actually the loan application identifier.)
}
```

###ReportingService

POST /api/client

```
{
    "firstName" : "text",
    "lastName" : "text",
    "age": number,
    "loanId" : "text" (This is actually the loan application identifier.)
}
```

POST /api/reporting

```
{
    "loanId" : "text",
    "job" : "text",
    "amount" : number,
    "fraudStatus" : "text",
    "decision" : "text"
}
```

###MarketingOfferGenerator

PUT /api/marketing/{loanApplicationId}

```
{
    "person" : {
        "firstName" : "text",
        "lastName" : "text"
    },
    "decision" : "text"
}
```

GET /api/marketing/{firstName}_{lastName}

```
{
    "marketingOffer" : "text"
}
```

# Tools

* [Rundeck](http://rundeck.hackathon.dev.4finance.net:4440)
* [Nexus](http://nexus.hackathon.dev.4finance.net:8081/nexus/)
* [Graphite](http://graphite.hackathon.dev.4finance.net/)
* [Grafana](http://grafana.hackathon.dev.4finance.net/)
* [Kibana](http://kibana.hackathon.dev.4finance.net/)
* [Exhibitor](http://apps.hackathon.dev.4finance.net:8080/exhibitor/v1/ui/index.html)
* [Jenkins](http://jenkins.hackathon.dev.4finance.net:8080/)

# Microservices addresses

## UI - Deniss

[http://apps.hackathon.dev.4finance.net:8050](http://apps.hackathon.dev.4finance.net:8050)

[Swagger](http://apps.hackathon.dev.4finance.net:8050/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/4finance-microservice-hackathon/UI)

## FraudDetectionService - Andrejs

[http://apps.hackathon.dev.4finance.net:8051](http://apps.hackathon.dev.4finance.net:8051)

[Swagger](http://apps.hackathon.dev.4finance.net:8051/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/4finance-microservice-hackathon/FraudDetectionService)

## LoanApplicationDecisionMaker - Sandris

[http://apps.hackathon.dev.4finance.net:8052](http://apps.hackathon.dev.4finance.net:8052)

[Swagger](http://apps.hackathon.dev.4finance.net:8052/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/4finance-microservice-hackathon/LoanApplicationDecisionMaker)

## ReportingService - Valentine

[http://apps.hackathon.dev.4finance.net:8053](http://apps.hackathon.dev.4finance.net:8053)

[Swagger](http://apps.hackathon.dev.4finance.net:8053/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/4finance-microservice-hackathon/ClientService)

## ClientService - janis, elvis

[http://apps.hackathon.dev.4finance.net:8054](http://apps.hackathon.dev.4finance.net:8054)

[Swagger](http://apps.hackathon.dev.4finance.net:8054/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/4finance-microservice-hackathon/ClientService)

## LoanApplicationService - Vadims and Jurijs

[http://apps.hackathon.dev.4finance.net:8055](http://apps.hackathon.dev.4finance.net:8055)

[Swagger](http://apps.hackathon.dev.4finance.net:8055/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/4finance-microservice-hackathon/ReportingService)

## MarketingOfferGenerator  Edgars

[http://apps.hackathon.dev.4finance.net:8056](http://apps.hackathon.dev.4finance.net:8056)

[Swagger](http://apps.hackathon.dev.4finance.net:8056/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/4finance-microservice-hackathon/MarketingOfferGenerator)

# Special thanks

I'd like to thank @wybczu for helping me setting up the infrastructure