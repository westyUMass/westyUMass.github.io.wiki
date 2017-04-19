### Introduction
This tutorial covers using the [selectRecords client method](https://github.com/MobilityFirst/GNS/blob/master/src/edu/umass/cs/gnsclient/client/GNSCommand.java#L1632) to retrieve records from the GNS. selectRecords returns guid records that match the a query. The query format is very similar to the
format used by the [mongoDB find method](https://docs.mongodb.com/manual/reference/method/db.collection.find/#db.collection.find). For more details on the query syntax see [[GNS Query Syntax|GNS-Query-Syntax]].

### Running the Example

First off we will run the example code. If you are not familiar with running the GNS server and clients you should review [GNS Getting Started](https://mobilityfirst.github.io/documentation/) before proceeding.

`bin/gpServer.sh start all`

### Code Example
The full code for this example can be found in edu.umass.cs.gnsclient.examples.SelectRecordsExample, but we'll be including snippets below. Here is the first part of the main method including some inline documentation:

    // Create the client
    client = new GNSClient();
    // Create an account guid
    client.execute(GNSCommand.createAccount(accountAlias));
    accountGuidEntry = GuidUtils.getGUIDKeys(accountAlias);
   
This is a typical pattern of use for the GNSClient, especially in simple examples. First we create the GNSClient instance, then we invoke the createAccount method with a string that is the name of the GUID record we want to create. Then we retrieve the record that createAccount made that contains the public/private keys, guid and name of the record.

    // Next we create some fake user records as subguids
    createUserRecords();

The next step we did above is adding some "user" records to the database that contain attributes we can search on. We'll
show that in more detail later on.

    // Create the query string
    String query = buildLocationsAgePrefQuery(GNSProtocol.LOCATION_FIELD_NAME.toString(), AREA_EXTENT,
            "age", 30, 50, "preference", "Long");
    // Display the query
    System.out.println("QUERY:");
    System.out.println(new JSONObject("{" + query + "}").toString(4));
    // Create the command
    CommandPacket command = GNSCommand.selectRecords(accountGuidEntry,
            query,
            Arrays.asList(GNSProtocol.LOCATION_FIELD_NAME.toString(), "age", "preference"));
    // Execute the query command and print the results
    JSONArray jsonArray = client.execute(command).getResultJSONArray();
    System.out.println("RESULT:");
    System.out.println(jsonArray.toString(4));

 