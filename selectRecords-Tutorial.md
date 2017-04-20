### Introduction
This tutorial covers using the [selectRecords client method](https://github.com/MobilityFirst/GNS/blob/master/src/edu/umass/cs/gnsclient/client/GNSCommand.java#L1632) to retrieve records from the GNS. selectRecords returns guid records that match a query. The query format is very similar to the
format used by the [mongoDB find method](https://docs.mongodb.com/manual/reference/method/db.collection.find/#db.collection.find). For more details on the query syntax including differences from mongoDB see [[GNS Query Syntax|GNS-Query-Syntax]].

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
have the values specified for the "age" and "preference" fields. Note that
it looks a lot like a mongoDB query, except that the field names are prefixed 
with a tilde("~"). We've also added back the open and closing brackets which are
optional.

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

Below is the result of the query returned by the selectRecord call. 
You will notice that it returns 
the result as a JSON array of JSON objects which contain the fields
in our GUID records. In addition to the usual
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
The full code for this example can be found in [edu.umass.cs.gnsclient.examples.SelectRecordsExample](https://github.com/MobilityFirst/GNS/blob/master/src/edu/umass/cs/gnsclient/examples/SelectRecordsExample.java), but we will be including snippets below. Here is the first part of the main method including some inline documentation:

    // Create the client
    client = new GNSClient();
    // Create an account guid
    client.execute(GNSCommand.createAccount(accountAlias));
    accountGuidEntry = GuidUtils.getGUIDKeys(accountAlias);
   
This is a typical pattern of use for the GNSClient, especially in simple examples. First we create the GNSClient instance, then we invoke the createAccount method with a string that is the name of the GUID record we want to create. Then we retrieve the a GuidEntry instance that createAccount made that contains the public/private keys, guid and name of the record.

    // Next we create some fake user records as subguids
    createUserRecords();

The next step we did immediately above is adding some "user" records to the database that contain attributes we can search on. We'll show that in more detail later on.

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

We will show more details about the all-important **buildLocationsAgePrefQuery** method below.

Notice that the selectRecords method has a third argument. This is a list of fields that should be
included in the records that are returned. This is similar in semantics to the "projection" argument of the
[mongoDB find method](https://docs.mongodb.com/manual/reference/method/db.collection.find/#db.collection.find). 
The syntax differs though because in our case it is just a list of field names.

#### Additional Code

The createUserRecords method below creates subguid records that contain attributes we can search on.
The convention in the GNS is that we have "top-level" GUID records which we
call account GUID records. Using an account GUID record you can create
additional GUID records which we call subguid records using the [createGUID method](https://github.com/MobilityFirst/GNS/blob/master/src/edu/umass/cs/gnsclient/client/GNSCommand.java#L674).
We also see the [setLocation](https://github.com/MobilityFirst/GNS/blob/master/src/edu/umass/cs/gnsclient/client/GNSCommand.java#L1905) and [fieldUpdate](https://github.com/MobilityFirst/GNS/blob/master/src/edu/umass/cs/gnsclient/client/GNSCommand.java#L246) methods used to create attribute fields that we can search on.

      /**
       * Create some example user records.
       */
      private static void createUserRecords() {
        Random random = new Random();

        for (int i = 0; i < 30; i++) {
          try {
            client.execute(GNSCommand.createGUID(accountGuidEntry, "user-" + i));
            GuidEntry userGuid = GuidUtils.getGUIDKeys("user-" + i);
            System.out.print("+");
            double lon = LEFT_LON + (RIGHT_LON - LEFT_LON) * random.nextDouble();
            double lat = BOTTOM_LAT + (TOP_LAT - BOTTOM_LAT) * random.nextDouble();
            client.execute(GNSCommand.setLocation(userGuid, lon, lat));
            client.execute(GNSCommand.fieldUpdate(userGuid, "age", random.nextInt(40) + 20));

            client.execute(GNSCommand.fieldUpdate(userGuid, "preference",
                    random.nextInt(2) == 0 ? "Long" : "Short"));

          } catch (ClientException e) {
            if (ResponseCode.CONFLICTING_GUID_EXCEPTION.equals(e.getCode())) {
              System.out.print(".");
            } else {
              System.out.println("Problem creating user: " + e.getMessage());
            }
          } catch (IOException e) {
            System.out.println("Problem creating user: " + e.getMessage());
          }
        }
        System.out.println();
      }

The buildLocationsAgePrefQuery method and the methods following it below create a query string using the mongoDB-like syntax described in [[GNS Query Syntax|GNS-Query-Syntax]]. 

      /**
       * Creates a query that checks for records with a {@code ageField} 
       * between age1 and age2, a {@code prefField} field that equals prefValue
       * and that overlap the polygon specified as a closed list of polygons and 
       * the {@code locationField} in a GUID record.
       *
       * @param locationField
       * @param coordinates
       * @param ageField
       * @param age1
       * @param age2
       * @param prefField
       * @param prefValue
       * @return
       * @throws JSONException
       */
      private static String buildLocationsAgePrefQuery(String locationField, List<Point2D> coordinates,
              String ageField, int age1, int age2, String prefField, String prefValue) throws JSONException {
        return "$and: ["
                + "{"
                + buildLocationsQuery(locationField, coordinates)
                + "},"
                + "{~" + ageField + ":{$gt:" + age1 + ", $lt:" + age2 + "}},"
                + "{~" + prefField + ":{$eq:\"" + prefValue + "\"}}"
                + "]";
      }

      /**
       * Creates a query that checks for overlaps between a polygon
       * specified as a closed list of polygons and a the location
       * field in a GUID record.
       *
       * @param locationField
       * @param coordinates
       * @return
       * @throws JSONException
       */
      // Mongo-like query syntax:
      //  "{\"~<locationField>\": {"
      //          + "      $geoIntersects: {"
      //          + "         $geometry: {"
      //          + "            type: \"Polygon\","
      //          + "            coordinates: [ <coordinates> ]\n"
      //          + "         }"
      //          + "      }"
      //          + "   }"
      //          + "}";
      private static String buildLocationsQuery(String locationField, List<Point2D> coordinates) throws JSONException {
        return "~" + locationField + ":{"
                + "$geoIntersects:{"
                + "$geometry:"
                + createGeoJSONPolygon(coordinates).toString()
                + "}"
                + "}";
      }

      /**
       * Creates a GeoJSON polygon from a list of coordinates.
       * Note that GeoJSON polygons should use counter clockwise
       * winding and that the polygon needs to be closed (first and
       * last points the same).
       *
       * @param coordinates
       * @return
       * @throws JSONException
       */
      private static JSONObject createGeoJSONPolygon(List<Point2D> coordinates) throws JSONException {
        JSONObject json = new JSONObject();
        json.put(TYPE, POLYGON);
        json.put(COORDINATES, createGeoJSONPolygonArray(coordinates));
        return json;
      }

      //Note that GeoJSON polygons should use a counter clockwise
      //winding and that the polygon needs to be closed (first and
      //last points the same).
      private static JSONArray createGeoJSONPolygonArray(List<Point2D> coordinates) throws JSONException {
        JSONArray ring = new JSONArray();
        for (int i = 0; i < coordinates.size(); i++) {
          ring.put(i, new JSONArray(
                  Arrays.asList(coordinates.get(i).getX(), coordinates.get(i).getY())));
        }
        // From http://geojson.org
        // Coordinates of a Polygon are an array of LinearRing coordinate arrays. 
        // The first element in the array represents the exterior ring. 
        // Any subsequent elements represent interior rings (or holes).
        JSONArray jsonCoordinates = new JSONArray();
        jsonCoordinates.put(0, ring);
        return jsonCoordinates;
      }
    }