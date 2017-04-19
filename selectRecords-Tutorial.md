### Introduction
This tutorial covers using the [selectRecords client method](https://github.com/MobilityFirst/GNS/blob/master/src/edu/umass/cs/gnsclient/client/GNSCommand.java#L1632) to retrieve records from the GNS. selectRecords returns guid records that match the a query. The query format is very similar to the
format used by the [mongoDB find method](https://docs.mongodb.com/manual/reference/method/db.collection.find/#db.collection.find). For more details on the query syntax see [[GNS Query Syntax|GNS-Query-Syntax]].

### Running the Example

First off we will run the example code. If you are not familiar with running the GNS server and clients you should review [GNS Getting Started](https://mobilityfirst.github.io/documentation/) before proceeding.

Assuming that you are in the root directory of the GNS install the first thing we do is start a server:

`bin/gpServer.sh start all`

Then we can run the example code like this:

`bin/gpClient.sh edu.umass.cs.gnsclient.examples.SelectRecordsExample`

This will generate some output which we will annotate below.

    +++++++++++++++++++++++++++ <- this indicates that we are creating "user" records

Next you will see the query that we are using in the selectRecords call.
The query is looking for records that intersect with a polygon and
have the values specified for the "age" and "preference" fields.

    QUERY:
    {"$and": [
        {"~geoLocation": {"$geoIntersects": {"$geometry": {
            "coordinates": [[
                [
                    -96.01,
                    33.635
                ],
                [
                    -98.08,
                    33.635
                ],
                [
                    -98.08,
                    31.854
                ],
                [
                    -96.01,
                    31.854
                ],
                [
                    -96.01,
                    33.635
                ]
            ]],
            "type": "Polygon"
        }}}},
        {"~age": {
            "$gt": 30,
            "$lt": 50
        }},
        {"~preference": {"$eq": "Long"}}
    ]}

This is the result of the query. You will notice that it returns 
the result as a JSON array of JSON objects. In addition to the usual
fields each returned object also includes a special
_GUID field that is the GUID of the record.

    RESULT:
    [
        {
            "_GUID": "53F85CE118F75DA81D5DC9F8CF6A38D6443CA640",
            "geoLocation": [
                -97.21327570761004,
                32.20378802208789
            ],
            "preference": "Long",
            "age": 31
        },
        {
            "_GUID": "54A26A9B3467F4E836F14E72A9101FE6BCB3C037",
            "geoLocation": [
                -97.46767790716731,
                33.44804345242069
            ],
            "preference": "Long",
            "age": 46
        },
        {
            "_GUID": "3DC2AE878703C71E39D52F443F1A1471D492C906",
            "geoLocation": [
                -96.88789571243329,
                32.37507121089972
            ],
            "preference": "Long",
            "age": 49
        },
        {
            "_GUID": "7F08B346950EFFF9BB528F67F523EE9B6E4D183A",
            "geoLocation": [
                -96.32954027300605,
                32.4040513651631
            ],
            "preference": "Long",
            "age": 33
        },
        {
            "_GUID": "EA49A775639B4E4FCA8E013AF3937C842976C0FD",
            "geoLocation": [
                -96.07901671351469,
                33.146024090330194
            ],
            "preference": "Long",
            "age": 48
        },
        {
            "_GUID": "14E1C4C097D011B3199E6F81B2B6170FA941CC51",
            "geoLocation": [
                -98.04361530358779,
                32.48429204089113
            ],
            "preference": "Long",
            "age": 44
        },
        {
            "_GUID": "661708AD3C0C3828C124D5FBE68C513B800AD717",
            "geoLocation": [
                -96.70608851454563,
                32.08334920779856
            ],
            "preference": "Long",
            "age": 36
        }
    ]

### Code Example
The full code for this example can be found in edu.umass.cs.gnsclient.examples.SelectRecordsExample, but we will be including snippets below. Here is the first part of the main method including some inline documentation:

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

Finally, below we create the query string, display it, create the selectRecords command, invoke it,
extract the results from the execution and display them.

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

 