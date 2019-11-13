The **action** attribute defines where the data gets sent. Its value must be a valid URL. If this attribute isn't provided, the data will be sent to the URL of the page containing the form.

The **method** attribute defines how data is sent.

The **GET method** is the method used by the browser to ask the server to send back a given resource.

The POST method is the method the browser uses to talk to the server when asking for a response that takes into account the data provided in the body.

Each time you send data to a server, you need to consider security. HTML forms are by far the most common server attack vectors. The problems never come from the HTML forms themselves rather from how the server handles data.