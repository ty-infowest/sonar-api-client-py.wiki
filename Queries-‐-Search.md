# Gist
Lets try searching for a ticket by ID

```python
ticket_by_id = Ticket.query().search.int_search('id', 3).get()['operation_0']['entities'][0]

print(f"Ticket Name: {ticket_by_id['subject']} (ID: {ticket_by_id['id']})")
```
Due to the way I have re-written this tool, the returned data will come as a Dict of Dict of List of Dicts. Or a better way to think of it is
```json
{ 'operation_0': {
    'entities': [
      {First Entities}, 
      {Second Entity}
     ]
   }
}
```
This is done because of the ability to batch requests. Each set of requests is an operation starting from zero. This is why the block
```python
['operation_0']['entities'][0]
```
is used when getting first. to get the final dict of data to use.

# Understanding Search
The `Search` feature has 6 main methods.
String, Int, Float, Boolean, Date, and Date Time
All are accessed by passing the query object into search e.g. 
```python
Ticket.query().search
```
This will query the Ticket object class, then pass it to search, you then need to decide what to search by.
All searches follow a pretty simple format. Field to Search, Value to Search by, and Operator.
E.g. int_search('id', {id:int64}, '==') 