# Activities
## Protocols Design Project
* Goal is to create a protocol that can send PostgreSQL queries and retrieve results
* One end is the transmitter with access to the queries
* Other end is the receiver that has access to the database and is able to query it
* Both ends have access to the schema
* Ideas:
     * Data type to help with encoding
     * Encoding keywords with numbers to reduce transmission time
     * Encoding functions with numbers
     * A "literal" data type used for sending individual characters of the query (Primarily used when something being sent is yet unimplemented)
     * An ARQ system (ack and no ack) for confirmation
          * Error codes to help with error correction (such as missed data, query error, incorrect data type etc.)
     * Sub types of literals for things such as strings or custom named functions
     * Autocompletion to shorten the amount of data that needs to be sent 
     * Numbered tables and columns to speed up transmission
     * Simple syntax templates for easier inferencing (such as JOIN table ON foreign_key = primary_key)
     * Clock signal for differentiating between each bit
     * Start and End transmission signals