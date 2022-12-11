# H8 Backend Wiki

This wiki aims to be a useful resource to anyone interested in the inner workings of the Backend and as a tool to diagnose future problems that might arise.

### A brief note:

In this repo we have 3 different revisions of the backend, the first one was ok but we weren't following correctly the principles we set, thus we created a second version with a deeper focus in those objectives, until we realized the complex coupling mechanisms we were using only added boilerplate and we decided to change once again the code structure.

To avoid confussion with these different versions we'll refer to the latest version (from DEV-70 onwards).

We'll also use the term _Backend_ and _Back_ interchangeably to refer to the same thing: this project.

## A bit of background:

Before going further let's discuss what the purpose of this project is.
Our backend has the following objectives:
* Send messages from the Pod to the GUI in a format it understands.
* Encode messages sent from the GUI and send them to the Pod.
* Log all the data the Pod generates.
* Serve the GUI (the GUI is a webpage).
* Notify of connected and disconnected boards.

We could also say that the backend takes all the data that the Pod generates and translates it to a format we can handle from other tools (like a webpage for the GUI or using the generated log files to extract detailed info of the Pod operation) and sends to the Pod orders to controll its behaviour (levitate, accelerate, brake, etc.).

With this we can start to see what each piece of code does and understand it's purpose in the project better. At the end of each page there are links to related pages and the next recommended one to read, feel free to ignore those and skip to whichever page you are interested in.

Next: TransportController.