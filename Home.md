Warsjawa Microservice Hackathon
================================

Welcome to the Warsjawa's Microservice Hackathon!

Here you find all information required for you to work during the Hackathon.

# Ok what should I do now? 

Well, let your team pick a service and start coding. Once you commit and push, Travis-CI will build that for you and upload your JAR to nexus. Next Travis will trigger deployment via Rundeck to the apps server. 

Each of the microservices will have a predefined port at which it will listen to requests so you don't have to worry about that.

# I have a UI based microservice - where is my readme?!

Check this out [boot-microservice-gui-readme](https://github.com/4finance/boot-microservice-gui)

# I have a backend based microservice - where is my readme?!

Check this out [boot-microservice-readme](https://github.com/4finance/boot-microservice)

# How to run my microservice locally

We give you Spring profiles! Just add a system property:

```
-Dspring.profiles.active=dev
```

# Architecture

## Architecture draft

[Click to see the draft](https://docs.google.com/document/d/1l39GXwB9GZhTynGyFuU6ZDI41k8iysPpsZMMVWarSkk/edit?usp=sharing)

## Architecture plan

[Click to see the plan](http://drive.google.com/uc?export=view&id=0B4mHLrLla3S8VXg5cnZ3ZXhVU1E)

## Formats of incoming messages

###FraudDetectionService

PUT /api/loanApplication/{loanApplicationId}

```
{
    "firstName" : "text",
    "lastName" : "text",
    "job" : "text",
    "amount" : number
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

###ClientService

POST /clients

```
{
    "firstName" : "text",
    "lastName" : "text",
    "loanId" : "text" (This is actually the loan application identifier.)
}
```

###ReportingService

POST /clients

```
{
    "firstName" : "text",
    "lastName" : "text",
    "loanId" : "text" (This is actually the loan application identifier.)
}
```

POST /reporting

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
# Tools

* [Rundeck](http://rundeck.warsjawa.uservices.pl:4440)
* [Nexus](http://nexus.warsjawa.uservices.pl:8081/nexus/)
* [Graphite](http://graphite.warsjawa.uservices.pl/)
* [Grafana](http://grafana.warsjawa.uservices.pl/)
* [Kibana](http://kibana.warsjawa.uservices.pl/)
* [Exhibitor](http://apps.warsjawa.uservices.pl:8080/exhibitor/v1/ui/index.html)

# Microservices addresses

## UI

[http://apps.warsjawa.uservices.pl:8051](http://apps.warsjawa.uservices.pl:8051)

[Swagger](http://apps.warsjawa.uservices.pl:8051/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/warsjawa-microservice-hackathon/UI)

## FraudDetectionService

[http://apps.warsjawa.uservices.pl:8055](http://apps.warsjawa.uservices.pl:8055)

[Swagger](http://apps.warsjawa.uservices.pl:8055/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/warsjawa-microservice-hackathon/FraudDetectionService)

## LoanApplicationDecisionMaker

[http://apps.warsjawa.uservices.pl:8053](http://apps.warsjawa.uservices.pl:8053)

[Swagger](http://apps.warsjawa.uservices.pl:8053/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/warsjawa-microservice-hackathon/LoanApplicationDecisionMaker)

## ClientService

[http://apps.warsjawa.uservices.pl:8054](http://apps.warsjawa.uservices.pl:8054)

[Swagger](http://apps.warsjawa.uservices.pl:8054/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/warsjawa-microservice-hackathon/ClientService)

## ReportingService

[http://apps.warsjawa.uservices.pl:8050](http://apps.warsjawa.uservices.pl:8050)

[Swagger](http://apps.warsjawa.uservices.pl:8050/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/warsjawa-microservice-hackathon/ReportingService)

## MarketingOfferGenerator

[http://apps.warsjawa.uservices.pl:8052](http://apps.warsjawa.uservices.pl:8052)

[Swagger](http://apps.warsjawa.uservices.pl:8052/swagger/index.html)

[Travis - build and deploy](https://travis-ci.org/warsjawa-microservice-hackathon/MarketingOfferGenerator)

# Special thanks

I'd like to thank @wybczu for helping me setting up the infrastructure, @mchmielarz for the help with the microservices and AWS as a one of the sponsors of Warsjawa.