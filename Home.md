Welcome to the node-red-contrib-spark wiki!

## Help:

### Known Caveats

- This node-red module creates a static binding admin binding under `http://myred:port/swagger-client-web.js`
  - If this URL is not accessible, or if you have changed the `httpAdminRoot` or `httpRoot` in your node-red settings, you will not see anything listed under the 'Resource' or 'Method' drop-downs of the API Node.
- When using the webhook node, this node-red module creates a admin binding under `http://myred:myport/webhook/cisco_spark_v1.json`
  - If this URL is not accessible, or if you have changed the `httpAdminRoot` or `httpRoot` in your node-red settings, you will not see anything listed under the 'Resource' drop-downs of the Webhook Node.
- When using the webhook node, this node-red module creates a user binding under `http://myred:myport/spark<uuid>`
  - The exact webhook url will be posted to the node-red console if you wish to test that it responds to POST request. 
  - If this URL is not accessible, or if you have changed the `httpNodeRoot` or `httpRoot` in your node-red settings, you will not receive any inbound hooks from the Spark API.

_Note: This will be fixed in the next patch and will intelligently determine where the admin and user roots are if they have been changed from the default._