The Validana Server is responsible for communication with the [Validana Client](https://github.com/Coinversable/validana-client), which it does through websockets. It is also capable of adding new transaction to the blockchain and informing connected Clients of newly processed transactions.

The Server should function for any Client, though the api and requestHandler can be extended to provide more functionality. See [Extending Example](https://github.com/Coinversable/validana-server/wiki/Extending-Example) and [Extending Functions](https://github.com/Coinversable/validana-server/wiki/Extending-Functions) for how to.

Shortcuts:
* [Setup, Start & Shutdown](Setup)
  * [Example config file](Config)
* [API](API)
  * [Build-in Queries](https://github.com/Coinversable/validana-server/wiki/Build-in-API-Queries)
* [Design](https://www.draw.io/?chrome=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FCoinversable%2Fvalidana-server%2Fmaster%2FDesign.xml)
  * [Request Sequence](https://www.draw.io/?chrome=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FCoinversable%2Fvalidana-server%2Fmaster%2FSequence.xml)