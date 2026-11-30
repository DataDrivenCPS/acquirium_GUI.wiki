> When querying data in Acquirium, think of building queries as chaining parts together. For example, you might want to explore all tanks related downstream from all pumps in your model. You could achieve this by adding the tank entity class, relating pump entities in the downstream direction, and then filtering on attributes or adding a measurement view. There are multiple ways to achieve the same query!

## Adding entities

> Add an entity to start the query.
- Click the 'Add entity' button to append the 'entity' step to your query. 
- Type the entity class you'd like to query into the Class box. You can add a nickname to your entity type with the Alias box.
- The entity class is matched to a class in your model using text matching. Sometimes, entities are close enough that the text matcher doesn't know which entity to pick. It's up to you to decide which entity class to add at this point! You can customize the text matcher settings in the [Settings bar](https://github.com/DataDrivenCPS/acquirium_GUI/wiki/Customizing-settings).

<img width="666" height="216" alt="A pump entity class is added to the list of query steps. The application asks the user to choose one of two close matches to the word 'pump'." src="https://github.com/user-attachments/assets/fdee864f-9c01-46c3-9082-b397d09d48e0" />

## Relating entities

> Relate other entities to your original entity class you added.
- Click the 'Add related entity' button to append the 'related' step to your query. 
- Type the entity class you'd like to relate into the Class box. You can add a nickname to your entity class with the Alias box. If using an alias with the entity class you'd like to relate _from_, type its alias into the 'From alias' button.

### Advanced options

- Specify the direction of relation (upstream/downstream) with the Direction dropdown.
- Specify the maximum depth of graph traversal with the 'Max depth' box.
- Set the Nearest box to `true` to limit the related match to the nearest entity of the specified class.
- Specify a predicate with the Via box.

<img width="667" height="174" alt="The tank entity class is related to the pumps alias and given the alias tanks. The downstream direction is specified." src="https://github.com/user-attachments/assets/6d79fa21-61c6-4b2e-8597-b0e502b9e85c" />

## Filtering entities

TODO

<img width="667" height="178" alt="A blank filter step is shown in the query builder." src="https://github.com/user-attachments/assets/2fa0ee88-a763-4d69-bebb-5b06ef55e13b" />


## Adding measurements

> Query the time-series measurements from your entity metadata.
- Click the 'Use measurements' button to append the 'measurement' step to your query.
- Restrict measurements to a previous alias by typing the alias into the 'From alias'  box.
- Specify a nickname for the measurements column by typing a nickname into the Alias box.

### Advanced options

- Specify the direction of relation (upstream/downstream) with the Direction dropdown.
- Specify the maximum depth of graph traversal with the 'Max depth' box.
- Set the Nearest box to `true` to limit the related match to the nearest entity of the specified class.

<img width="666" height="124" alt="The measurement step is called with measurements deriving from the pumps, using the 'From alias' box." src="https://github.com/user-attachments/assets/1a061525-733d-44d2-9949-5f85fbf7cf2f" />

## Refocusing on entities

> For graph actions and relations, refocus to a previous step.
- Click the 'Refocus' button to append the 'refocus' step to your query. 
- An alias is required to refocus. Specify the alias to refocus the query pointer to by typing in the Alias box.
- Refocusing does _not_ truncate or modify previous steps in your query. Instead, it allows you to relate new entity classes using previous aliases and steps.

<img width="667" height="126" alt="The refocus step is called, refocusing on the 'pumps' alias." src="https://github.com/user-attachments/assets/b4caceba-927f-46d8-9d48-0af747ff62d2" />
