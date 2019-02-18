The requirements specification is in progress, therefore the current contents are suitable to change.

# Litems #
## Assumptions ##
1. A Litem will always be accesible through a network, known as Litem network.

## Definitions ##
1. Litem network: That network shared by a set of Litems.
2. Concentrator request: An operation from the concentrator to the Litem addressed to read/set data fields, invoke actions or subscribe to events
3. A byte corresponds to 8 bits
4. A word corresponds to 16 bits
5. A dword corresponds to 32 bits
6. Any referencie to UTF-8 must be interpreted as 16 bit fixed lenght

## Requirements ## 
1. Every Litem will have a logical address, independent of the network address it had
2. Litem will allow the concentrator read/set single data fields
2. Litem will allow the concentrator read/set blocks of data fields
3. Litem will allow the concentrator invoke actions
4. Litem will allow the concentrator to subscribe to Litem events
5. Litem will support byte, word, dword and UTF-8 character datafields
6. Litem will support arrays of the above defined types to be stored in data fields
7. The first byte of on array will contain the number of items stored in the array, therefore the maximum lenght of an array will be 255 items.
8. Litem will respond to a concentrator request with a return code (byte), indicating the request result
9. Dependingo on the concentrator request nature, the Litem response will contain, additionally to the return byte, data of the types defined in the requirement 6.

# Concentrator #
## Assumptions ##
1. A concentrator will always be connected to a Litems network and to a Manager.

## Definitions ##
1. Managed network: The Litems network the concentrator is connected to.
2. Litem Addressing Table (LAT): Table where each Litem network address together with the Litem logical address is stored.

## Requirements ## 
1. The concentrator will be in charge of assigning logical addresses to Litems inside its managed network.
2. Each Litem logical address will be unique inside the Managed network.
3. The concentrator will store the logical addresses assigned to the Litems in the logic addressing table
4. The Logic addressing table will be persistent, what means that its contents must remain between concentrator reboots.
5. The concentrator will allow the Manager to request new Litem searches whenever the network technology supported node discovery.
5. The concentrator will allow the Manager to add new entries to the LAT.
6. The concentrator will allow the Manager to delete LAT entries.
7. The concentrator will allow the Manager to get the LAT contents.

# Manager #
## Assumptions ##
## Definitions ##
## Requirements ## 