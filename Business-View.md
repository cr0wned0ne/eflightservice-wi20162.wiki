# Purpose
This repository holds the code for a fictional flight reservation system.
It is used for educational purposes to learn the insights of distributed systems and web-programming. The course is given at the "Duale Hochschule Baden-Württemberg" in Ravensburg, Germany.

During the course several code samples will be created and shared in this repository. The students are free to read, download or contribute at any time.

# Case Study: eFlight-System
The fictional airline SchwabianAir is using an old and monolithic system for managing there flights, reservations and customers. The operational and maintenance costs for the system are very high, extensions and new features can only be realized with massive costs and manpower. Due to changing environments and selling conditions, there are constantly new requirements, to which the airline has to adapt ( e.g. smartphone apps, B2B-services like price comparison platforms or travel websites). 
To make the system more flexible and robuste, the airline wants to migrate towards a new micro-service architecture where they plan to extract modules from the existing system to small and scalable micro-services.
## Functional Requirements
* There is only one type of plane and only one available route (Stuttgart - Friedrichshafen)
* All flights have a unique flight number
* Customers can reserve a flight online, a successful reservation has a unique reservation number
* A reservation becomes a fixed booking if a customer purchases a ticket online
* Customers can also reserve a seat during booking or reservation
* There is a special bonus program for repeat clients. For these clients the total of traveled kilometers has to be stored. 
* Flights will be allocated to a gate at their arrival or departure airport. The allocation is managed by dedicated airport-systems and provided to the systems of the airline.
* Customers have to check-in  before entering the flight. They can check-in using the check-in-desks at the airport. For the future this should be also possible using a smartphone app.
* When checking-in at a check-in desk, customers can also check-in their luggage.

## Target System Architecture
The following diagram shows a possible solution for the given requirements.

![](https://github.com/cr0wned0ne/eflightservice-wi20162/blob/master/docu/images/context-map.png?raw=true)

The following diagram shows a mapping of the new services and the business processes they support.

![](https://github.com/cr0wned0ne/eflightservice-wi20162/blob/master/docu/images/business-processes.png?raw=true)

### FlightService
The FlightService component handles the flight plan management and is used to add, update, delete and find flights. It supports the two business use cases:
* Manage Flightplan (create, update, delete)
* Find Flights (find one, find many)

The FlightService component offers the following interfaces:
* saveFlight (used to save and update a flight)
* deleteFlight (used to delete a flight)
* findFlights (find flights by a defined set of search criteria)
* getFlight (get a specific flight by its identifier)

![](https://github.com/cr0wned0ne/eflightservice-wi20162/blob/master/docu/images/flightservicecomp.png?raw=true)