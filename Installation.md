To install the API client simply install it with PIP. Now it does require requests, dotenv, and inflection but the package has those marked as dependencies so it should auto install them. But just in case I have provided the pip command.
```python
pip install dotenv requests inflection
pip install github.com/ty-infowest/sonar-api-client-py
```

To use in it your project you now need to import the modules you want to interact with. For example, tickets.
```python
from Sonar.Objects.Ticket import Ticket
```
Because we need the class object inside the file we need to import the file Objects.Ticket, and then the class within called Ticket.
From here you can do anything you'll need with a ticket object.