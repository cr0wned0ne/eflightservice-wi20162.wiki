# eFlightService - How it works
This page explains the basic technical concepts behind the web applications created during the lessons. It also sums up the discussions and explanations from during the lessons. The eFlightService application was created during the first six lessons and was used to show how to implement simple web service and client applications using html, css and javascript.

## Basic concept - client and server
The eFlightService basically consists out of two applications - a client and a server application. As a quick reminder: client-server is a concept that describes how two applications interact. A client application sends requests to a server application, which then responds to those requests.

![client-server](https://github.com/cr0wned0ne/eflightservice-wi20162/blob/master/docu/images/client_server.png?raw=true)
### The server application
Our server application runs on Java and Spring Boot using an embedded apache tomcat web server. The server application acts as a datasource for flight data using an embedded h2 in-memory database to store flights. Using an in-memory database means that the data will not actually be persisted in a file and will be gone when we restart the application.  
The server application also offers rest-endpoints to receive flight data for storing and load all saved flight data using http. Requests to the server can be send by any client application that can send http requests like a web browser or a tool like SoapUI. 
When starting up the server application Spring Boot spins up a tomcat web server that runs on port 8080 on localhost and waits for requests. This web server is responsible for routing requests to the correct resources identified by their url. 
### The client application
The client application is basically the web browser, thats why we can call this form of client a thin-client. A web browser can display and run html, javascript and css. Our web server sends the required html, js and css files to the web browser which then can display our clients user interface. 
Actually there are two versions of the client application:
* Client version 1: only using html available at http://localhost:8080
* Client version 2: more advanced using html, css, javascript & jQuery available at http://localhost:8080/clientv2/index.html  

Both versions of the client have a html-form to enter flight data including a button to send this data to the server. They also have a way to load the existing flights data from the server and display them. Users can interact with the applications in the following way:
* A user follows one of the client urls mentioned above using a web browser.
* The web browser will send http GET requests to the server, requesting the index.html files.
* The web server will respond with the requested file.
* The browser will continue to request the referenced files in the html file (e.g. styles.css and flightApp.js) until all required files are there.
* The client application is then loaded to the web browser and the user can interact with it.

## Making the client talk to the server
We used different methods to make the client send http requests to the server to load or send data. The server side was implemented the same way in all of this cases:  
* We created a java class with the `@RestController` annotation.
* We created a method in this class with the `@RequestMapping` annotation and gave it a `path="api/flight` and a `method= RequestMethod.GET` attribute to specify its url and which http method it maps to.
* We can specify parameters to make the method receive data. We used the `@RequestParam` annotation to specify that our data can be send as http request parameter.
* We can make the method returning data using its return statement.  
We created our RestFlightController with a method to receive flight data and one to return all existing flight data. For simplicity reasons some parts of the code are left out.
```java
@RestController
public class RestFlightController {
    @RequestMapping(path = "api/flight", method = RequestMethod.POST)
    public String postFlight(@RequestParam (value="flightId") String flightId, 
			@RequestParam(value="origin") String origin){
        // do the saving...
        return "OK";
    } 
    @RequestMapping(path = "api/flight", method = RequestMethod.GET)
    public List<FlightEntity> getAllFlights() {
        return flightRepo.findAll();
    }
}
```
### Sending data with a html form, receiving data using an iFrame
The first version of the client uses a simple html form to send data to the client. We simply specified the `action` and the `method` attribute of our form element. This tells the browser to send the form data to the url specified in `action` using the method specified in `method` once the submit button is clicked, so in our case a http post request.  This will create a url like this `http://localhost:8080/api/flight?flightId=123?origin=FRA` by attaching the value of each input element with its given `name` attribute. This request will be send to out `postFlight` rest-endpoint of our `RestFlightController`.
```html
<form action="/api/flight" method="POST"> 
   <input name="flightId"/> 
    <input name="origin"/>
    ....
    <input type="submit" id="sendFlightButton" value="Save flight"/> 
</form>
```
The first versions of the client also uses a very simple way to load the existing flight data using an iFrame. An iFrame has a `src` attribute where we can put in an url. The browser will send a http get request to that url. Adding `<iframe src="/api/flight"></iframe>` to our html does the trick. It sends a http GET request to our `getAllFllights` rest-endpoint in `RestFlightController` and displays the response as JSON string. 

### Using Javascript to send and receive http requests and response
The second version of our client is a little bit more advanced and uses javascript to send http requests. Using javascript for this gives us the possibility to have more control over when the requests will be send. In the example above the request to get the data with the iframe is only triggered when we re-load the page. Plus using javascript gives us the possibility to process the response before displaying it. We used the `XMLHttpRequest` provided by native javascript to send http requests.
First we created a function to load the data and put it in a html table:
```javascript
var loadFlightData = function() {
    var request = new XMLHttpRequest();
    request.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
            var flights = JSON.parse(request.responseText);
            var tableContent =  "<tr><th>Id</th><th>origin</th></tr>"
            for(var i = 0; i < flights.length; i++) {
                var f = [i];
		tableContent = tableContent + "<tr><td>"+ f.flightId +"</td><td>"+ f.origin +"</td></tr>";	
            }
	    document.getElementById("flightsTable").innerHTML = tableContent;
	}
    }
    request.open("GET", "/api/flight", true);
    request.send();	
}
```
Our function creates a new `XMLHttpRequest` object. We give its `onreadystatechange` event a function, this will be called when the request succeeds. We then can access the response to the request using `request.responseText` and parse it to an array of javascript objects using the native javascript `JSON` function. We then can iterate over the array and access the data of every single flight. In our case we build a html table with it and add a new row for every flight and put the data in.
We can then call the `loadFlights()`function on every page refresh or if a certain button is clicked - for example a refresh button or right after a new flight has been saved.

For saving we used jQuery instead of the forms native function to give the `saveFlightButton` an alternative behavior:
```javascript
$('#sendFlightButton').click(function(event) {
    event.preventDefault();
    $.post('/api/flight', 
        {
        flightId : $("#flightId").val(),
	destination : $("#destination").val()
	}, 
        function(response) {
            loadFlightData();
            console.log(response);
	});
});
```
At first we prevent the form from executing its default behavior and sending the data using `event.preventDefault()`. Then we use the jQuery function `$.post` to send the data. This function takes the url as first parameter, the data to send as a second and a callback function that will be executed when the call is done. We reload the data in this case using our `loadFlightData()` function.

