Assuming you now how to import objects. Lets fetch the first ticket in our System
```python
ticket_data = Ticket.first()['operation_0']['entities']
print(f"Ticket Name: {ticket_data.name} (ID: {ticket_data.id})")
```
Output:
```
Ticket Name: Test Ticket (ID: 1)
```
