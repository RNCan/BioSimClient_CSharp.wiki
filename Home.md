# The BioSIM Web API and its clients

by Mathieu Fortin, Jean-François Lavoie and Rémi Saint-Amant, Canadian Forest Service

[BioSIM](https://cfs.nrcan.gc.ca/projects/133) is a weather generator initially designed to support the planning of pest management activities. It has been in continuous development since the mid 1990. It was initially implemented as a stand alone application. In 2020, it was deployed as a Web API. This wiki provides the information on three different clients that can connect to the BioSIM Web API:

* [BioSIM-R](https://github.com/RNCan/BioSimClient_R/wiki): a client in the R language (the front-end is in R but the back-end is actually the Java client);
* [BioSIM-Java](https://github.com/RNCan/BioSimClient_Java/wiki): a Java client for the Web API
* [BioSIM-C#](https://github.com/RNCan/BioSimClient_CSharp/wiki/C%23-client-for-BioSIM-Web-API): a C# client for the Web API

In addition to these clients, the Web API documentation can be found [here](https://github.com/RNCan/BioSimClient_CSharp/wiki/BioSIM-Web-API-Documentation). It includes examples of HTTP requests.

# News

We recommend that you bookmark this page so that you get the latest information on the Web API.  

| Date |          |
|--------| ---------|
|2023-06-11 | Version 1.0.7 of the Web API has been deployed. <ul><li>Observed normals for the 1991-2020 period are now available.</li><li>Time stamp of latest daily observations is available at [http://repicea.dynu.net/biosim/BioSimStatus](http://repicea.dynu.net/biosim/BioSimStatus).</li></ul>|
