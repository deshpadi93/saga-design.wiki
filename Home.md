
# Unveiling Power of SAGA Design Pattern in Event-Driven Microservices

Over the years, Microservices have become very popular. Microservices are distributed systems. They are smaller, modular & easy to deploy, scale etc. 
Developing a single microservice application might be interesting! 
But handling a business transaction which spans across multiple Microservices is not fun! 
In order to complete an application workflow / a task, multiple Microservices might have to work together.

## Need of SAGA:

This is very easy to implement in a monolith application. The entire workflow can be considered as 1 single transaction. It is easy to commit / rollback when everything is in a single DB. With distributed systems with multiple databases, It is going to be very complex! Lets look at our architecture first to see how to implement this.

We have an order-service with its own database which is responsible for order management. Similarly we also have payment-service which is responsible for managing payments. So the order-service receives the request and checks with the payment-service if the user has the balance.
If the payment-service responds OK, order-service completes the order and payment-service deducts the payment. Otherwise, the order-service cancels the order. For a very simple business requirement, here we have to send multiple requests across the network.

![pic4](https://github.com/user-attachments/assets/fd19912f-02a7-4ba2-85db-96034d4124b6)


What if we also need to check with inventory-service for the availability of inventory before making the order as complete! Now you see the problem?

In the traditional system design approach, order-service simply sends a HTTP request to get the information about the user’s credit balance. The problem with this approach is order-service assumes that payment-service will be up and running always. 
Any network issue or performance issue at the payment-service will be propagated to the order-service. It could lead to poor user-experience & we also might lose revenue. Let’s see how we could handle transactions in the distributed systems with loose coupling by using a pattern called Saga Pattern with [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) approach.


## SAGA in a Nutshell

The basic idea behind the SAGA pattern is to break down a larger transaction into a series of smaller, local transactions that can be individually managed and rolled back if necessary. 

Each local transaction represents a step in the overall transaction, and the entire sequence of local transactions forms the SAGA.

In a SAGA, each step of the transaction is represented by a saga step, which consists of two parts: a transaction to perform and a compensating transaction to undo the effects of the transaction.

1.	transaction represents the local transaction to be performed
2.	compensating transaction represents the action to be taken in case the transaction fails.

There are two general ways of coordinating SAGAs, choreography and orchestration, but before explaining them, I would again suggest you look at [Chris Richardson’s post](https://microservices.io/patterns/data/saga.html) on the topic as he gives very good examples of the coordination concepts in SAGAs.

* **Choreography** in SAGAs refers to a way of coordinating multiple SAGAs without a centralized coordinator. In a choreography-based approach, each microservice involved in the SAGA is responsible for coordinating its own local transaction and communicating with other microservices to ensure that the overall transaction is completed successfully. With that said, there is no centralized coordinator responsible for coordinating the SAGA.

* **Orchestration** in SAGAs refers to a way of coordinating multiple SAGAs using a centralized orchestrator. In an orchestration-based approach, a central service, known as the orchestrator, is responsible for coordinating the SAGAs involved in the business transaction. The orchestrator sends messages to the microservices involved in the SAGA and waits for responses before initiating the next step in the SAGA


## Example

Let’s say we have a system with four microservices: 
Order Service, 
Payment Service, 
Stock Service 
Delivery Service

When a customer places an order, we want to ensure that payment is processed and delivery is scheduled. We can use the SAGA pattern to accomplish this:

1.	The Order Service receives an order request and creates an Order. It then sends a ORDER_CREATED event  to the Payment Service
2.	The Payment Service receives the payment request and processes the payment. If the payment is successful, it sends a PAYMENT_CREATED event to the Stock Service to reserve the stock and update quantity.
3.	The Stock Service receives the stock request and reserve the stock + update the stock quantity accordingly. If successful then it sends STOCK_UPDATED event to delivery service.
4.	The Delivery Service receives the shipping request and schedules shipping. If shipping is successful, the transaction is complete. If shipping fails, the SAGA is rolled back by sending events to the Stock Service, Payment Service and Order Service to cancel the stock, payment and order, respectively.

![pic5](https://github.com/user-attachments/assets/ed150f35-9efe-4a58-a1fb-9b6cb28c3f0a)

## Step By Step Workflow

**1. Start Zookeeper**<br />
     
     `zookeeper-server-start.bat .\config\zookeeper.properties`

**2. Start Kafka Server**<br />

     `kafka-server-start.bat .\config\server.properties`

**3. Start Microservices**<br />

      a. Order Service
      b. Payment Service
      c. Stock Service
      d. Delivery Service

**4.	Open H2 DB Console<br />**

>   a) Order Service        - http://localhost:8080/h2-console<br />
>   b) Payment Service      - http://localhost:8081/h2-console<br />
>   c) Stock Service        - http://localhost:8082/h2-console<br />
>   d) Delivery Service     - http://localhost:8083/h2-console<br />

**Add a stock entry in stock db --with stock as MRF, Qunatity as 100**


**Now hit create orders api**

    POST : http://localhost:8080/api/orders<br />

     {
       "item": "MRF",
       "quantity": 100,
       "amount": 100000,
       "address": "Pune",
       "paymentMode": "Credit Card"
      }
    Response - 200 OK
   

**Verification**

-  Orders Table   - Fetch all records (you will find status as Order_Created)
-  Payments Table - Fetch all records (you will find payment status as SUCCEED)
-  Stock Table    - Fetch all records (you will find stock quantity is reduced)
-  Delivery Table - Fetch all records (you will find Delivery status succeed)

**Event flow on Kafka-->**

ORDER_CREATED event ->PAYMENT_CREATED event -> STOCK_UPDATED event

**Failure Scenario :**

Now hit create orders api--with stock which is not available  

    POST : http://localhost:8080/api/orders<br />

     {
       "item": "tata",
       "quantity": 100,
       "amount": 100000,
       "address": "Pune",
       "paymentMode": "Credit Card"
      }
    Response - 200 OK

-  Orders Table   - Fetch all records (you will find status as Order_FAILED)
-  Payments Table - Fetch all records (you will find payment status as REVERSED)
-  Stock Table    - Fetch all records (you will find stock quantity is as it is)
-  Delivery Table - Fetch all records (No change in delivery status)

**Event flow on Kafka-->**

**ORDER_CREATED event ->PAYMENT_CREATED event -> STOCK_UPDATED event**

Stock does not exist so reverting the order
**PAYMENT_REVERSED event -> ORDER_REVERSED event**


## ➕ What do you win from implementing the SAGA pattern?

Without diving deeper into each one of them, we achieve: consistency, fault tolerance, scalability, flexibility, and decoupling in a microservices architecture. These benefits can lead to more reliable and maintainable software systems.

## ➖ What are its drawbacks?

Again, without going into details, the drawbacks are: complexity, performance impact, coupling (especially in an orchestration-based approach where a central orchestrator is used to coordinate the SAGA), transactional consistency, and compensating actions.


## Complete codebase is available at 

https://github.com/deshpadi93/saga-design

