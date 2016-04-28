The entry point of TeNOR is the NS Manager. So, all the requests to the different components arrives to the NS Manager, and then are forwarded. Furthermore, all the communications uses REST APIs.

See one of:
* [NS Manager](#ns-manager)
* [NS Catalogue](#ns-catalogue)

## [NS Manager](ns-manager)

### [Catalogues](Catalogues)
* Retrieve list of Network Service Descriptors

> GET /network-services

* Create a Network Service Descriptor

> POST /network-services

* Retrieve specific Network Service Descriptor

> GET /network-services/:id

Delete specific Network Service Descriptor

> DELETE /network-services/:id

Update specific Network Service Descriptor

> UPDATE /network-services/:id

## [NS Catalogue](ns-catalogue)