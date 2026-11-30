# BioSIM Web API and its clients

by Mathieu Fortin, Jean-François Lavoie and Rémi Saint-Amant, Canadian Forest Service

## NEWS

**We recommend that you bookmark this page so that you get the latest information on the Web API**. Among others, we will let you know if the API is scheduled for maintenance or if the API is offline for some reason.

| Date | Event |
|--------| ---------|
|**2026-11-29** | BioSIM Web API was scheduled for maintenance between 6PM and 9PM Eastern Standard Time (UTC-05:00). BioSIM Web API was back online at 7PM.
|**2026-09-30** | BioSIM Web API was scheduled for maintenance between 3PM and 9PM Eastern Daily Time (UTC-04:00). BioSIM Web API was back online at 5:28PM.
|2025-08-17| BioSIM Web API was scheduled for maintenance between 3PM and 6PM Eastern Daily Time (UTC-04:00). BioSIM Web API was back online at 5:01PM.|




## Introduction

[BioSIM](https://cfs.nrcan.gc.ca/projects/133) is a weather generator initially designed to support the planning of pest management activities. It has been in continuous development since the mid 1990. It was initially implemented as a stand alone application. In 2020, it was deployed as a Web API. This wiki provides the information on three different clients that can connect to the BioSIM Web API:

* [BioSIM-R](https://github.com/RNCan/BioSimClient_R/wiki): a client in the R language (the front-end is in R but the back-end is actually the Java client);
* [BioSIM-Java](https://github.com/RNCan/BioSimClient_Java/wiki): a Java client for the Web API
* [BioSIM-C#](https://github.com/RNCan/BioSimClient_CSharp/wiki/C%23-client-for-BioSIM-Web-API): a C# client for the Web API

In addition to these clients, the Web API documentation can be found [here](https://github.com/RNCan/BioSimClient_CSharp/wiki/BioSIM-Web-API-Documentation). It includes examples of HTTP requests.

## How it works and reference

The Web API is largely described in the following scientific article: 

Fortin, M., J.-F. Lavoie, J. Régnière and R. Saint-Amant. 2022. A Web API for weather generation and pest development simulation in North America. Environmental Modelling & Software 157: 105476 doi: [10.1016/j.envsoft.2022.105476](https://doi.org/10.1016/j.envsoft.2022.105476) (Open Access)

Please use this reference, if you use the Web API in your projects.

### Some studies that relied on BioSIM Web API

* Bentz, B.J., D.R. Cluck, B.M. Bulaon, and S.L. Smith. 2023. Western pine beetle voltinism in a changing California climate. Agricultural and Forest Entomology. doi: [10.1111/afe.12586](https://doi.org/10.1111/afe.12586) 
* Chagnon, C., G. Moreau, L. D'Orangeville, J. Caspersen, J.-P. Labrecque-Foy, and A. Achim. 2023. Strong latitudinal gradient in temperature-growth coupling near the treeline of the Canadian subartic forest. Frontiers in Forests and Global Change 6. doi: [10.3389/ffgc.2023.1181653](https://doi.org/10.3389/ffgc.2023.1181653)
* Fortin, M., H. Power, R. Van Couwenberghe, and B.N.I. Eskelson. 2023. The effect of climate on the occurrence and abundance of tree recruitment in the province of Quebec, Canada. Forestry. doi: [10.1093/forestry/cpad029](https://doi.org/10.1093/forestry/cpad029)


| Date |          |
|--------| ---------|
|2026-11-29 | BioSIM Web API now implements a dynamic client version check. If your client is outdated, the API returns a 400 code with a message asking you to update your client. |
|2023-06-15 | R client version up to 1.0.3 does not properly handle the message from the server. It is displayed after each call to a function in R. This bug has been fixed in version 1.0.4. You can just update your R client following the instruction at [https://github.com/RNCan/BioSimClient_R/wiki#how-to-install-the-biosim-package-in-r](https://github.com/RNCan/BioSimClient_R/wiki#how-to-install-the-biosim-package-in-r)|
|2023-06-11 | Version 1.0.7 of the Web API has been deployed. <ul><li>Observed normals for the 1991-2020 period are now available.</li><li>Time stamp of latest daily observations is available at [http://repicea.dynu.net/biosim/BioSimStatus](http://repicea.dynu.net/biosim/BioSimStatus).</li></ul>|
