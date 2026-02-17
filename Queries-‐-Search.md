Lets try searching for a ticket by ID

```python
ticket_by_id = Ticket.query().search.int_search('id', 1).get()['operation_0']['entities']

print(