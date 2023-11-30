1. What is Client-Server architecture?
Client-server architecture is a computing model where client and server devices collaborate to perform tasks and share resources. This model is fundamental to many network-based applications and services. 

2. Where does PHP and ASP code gets executed? Can you access to code from these programming languages from your web browser?
PHP (Hypertext Preprocessor) and ASP (Active Server Pages) are server-side scripting languages. This means that the code written in PHP or ASP is executed on the server, not on the client's machine (web browser).

3.  Where does JavaScript code gets executed? Can you access to code from this programming language from your web browser?
you can view the JavaScript code in your browser, you are seeing the code that is sent to your device for execution. JavaScript code is executed on the client side, specifically in the web browser. JavaScript code is downloaded along with the HTML, CSS, and other resources.

4. What is client-side storage? What is the difference between cookies and IndexedDB?
web browsers to store data locally on the user's device (client) rather than on the server. This allows websites and web applications to store and retrieve information on the user's device, providing a more seamless and responsive user experience. Cookies are small pieces of data stored on the user's device by the web browser. They have been a traditional mechanism for client-side storage.
Cookies have a limited size (usually a few kilobytes) and are sent with every HTTP request to the same domain, which can impact performance.
IndexedDB is a low-level API for storing large amounts of structured data on the client side. It provides a more powerful and flexible storage solution compared to cookies.
Unlike cookies, IndexedDB is not sent with every HTTP request, reducing the impact on performance.
