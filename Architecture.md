The printer system is designed to operate without a central server, and without a single source of printer content. It achieves this by using printer URLs to identify and send content to printers.

First, some terminology:

* A **backend server** is the server that manages rasterisation of content for printers, and serving that content for printers
* A **content service** hosts (and `POST`s) the URLs of pages that contain content to be printed
* A **printer** is really the combination of the actual printing device, and whatever electronics (like Arduino) are connecting that to the _backend server_.

Here's how it all basically fits together:

[[images/architecture/overview.png]]


Sending content to a printer
-------------------------

In its simplest form, there is a single printer, connected to a single backend server, with a single content provider:

[[images/architecture/simple_architecture.png]]

The printer polls the backend server at regular intervals, checking for content to be printed. If there is none, the backend simply sends an empty response (`Content-length: 0`), which the printer will then ignore. The URL that the printer polls if composed of the base URL of the backend server (`http://backend1`) and the printer's unique ID (`abc123` in this case) -- `http://backend1/printer/abc123`

At any point, a content service can post to the printer's _print URL_, which is also composed of the backend server's URL and the printer's ID -- `http://backend1/print/abc123`.

When a content service sends a request also contains a `url` parameter, which points at the content which should ultimately be printed. In this case, the full `url` parameter is `http://content/789xyz`. This URL should contain as much information as the content service requires to properly determine the content for that printer. For example, it could also contain the printer ID, or a user ID, or any other parameters that might be necessary.

(Normally, this URL will be served by the content service itself, although that's not strictly necessary; what's important is that the URL is accessible to the backend server.)

The backend server then asynchronously makes a request for that URL, and once it receives a response, the backend is responsible for rasterising it.

When this process is completed, the next time the printer polls the backend server, the response will not be empty -- it will contain the printer data which the printer can finally print.


More than one printer
---------------------

Because the printers have unique IDs, more than one printer can be maintained by a single backend server.

[[images/architecture/two_printers.png]]


Multiple content services
-------------------------

[[images/architecture/two_content_services.png]]

Multiple backend servers
------------------------

[[images/architecture/two_backend_servers.png]]

