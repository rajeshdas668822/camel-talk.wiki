## Loan Broker Example

This example demonstrate how to compose routing and transformation patterns into a larger solution. I choose to model the process of a consumer approaching a broker to get best quotes based on his monthly income and amount want to borrow.

Based on user input system will validate the credit score of the customer and then obtaining quotes for a loan from multiple banks based on the credit score.

# Designing the Message Flow

To design a loan broker system using integration patterns. To do this, let's first list the individual tasks that the loan broker needs to perform.

1. Receive the consumer's loan quote request
2. Obtain credit score and history from credit agency
3. Determine the most appropriate banks to contact
4. Send a request to each selected bank
5. Collect responses from each selected bank
6. Determine the best response
7. Pass the result back to the consumer

**Composite Integration Design Pattern**


***
![Loan Broker system ](http://www.enterpriseintegrationpatterns.com/img/ComposedMessagingDesign2.gif)

***



# Open Source Technology used
* Spring
* Camel
* Angular JS
* Drool Rule Engine

# Integration Patterns  used in Demo.
* Content Enricher
* Scatter-Gather
* Recipient List
* Aggregator
* Normalizer


  

Please use mvn jetty:run to build the application and deploy the web in Jetty server.
You can get the home page http://localhost:9090/loan-broker.html to get the home page.


[https://github.com/rajeshdas668822/camel-talk/blob/master/images/loanbroker.png](loan-broker)


