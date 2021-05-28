This use case responds to the need to comply with what is regulated in Instruction 18 / V-132 of the DGT and in [RD 159/2021, of March 16, which regulates aid services on public roads ] (https://www.boe.es/boe/dias/2021/03/17/pdfs/BOE-A-2021-4194.pdf), in which the new V-16 signal devices , to send a message to the DGT3.0 platform. Therefore, the communication between the cloud of the manufacturer of these devices and the DGT3.0 platform is detailed.

Likewise, companies that are interested in consuming this information may do so with the following [documentation] (https://gitlab.cmobility30.es/dgt3.0_esp/caso-de-uso-4/-/wikis/home).


All requests made to the API must be sent to the
following URL (base URL):

> https://dgt30v16input-dev.cmobility30.es

## Publication

To ** publish ** information, a REST API is available:

###  Identificación en el servicio

To carry out the API operations, it is necessary to obtain a session token that will expire randomly throughout the session. The identification operation is described in the [documentation](publicacion/identificacion)


- The details of the master tables and data that can compose the event:

> [Master Tables](publicacion/Tablas-Maestras)

- Information regarding the event to be sent:

> [Event](publicacion/Evento)