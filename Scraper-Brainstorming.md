This is a link depository and discussion highlights for Scraper development.

todo sections

* overal goal
* who pulls
* via which channel data is shared
  * ipfs
  * hashed objects
  * https
* what data is shared
  * raw files
  * filtered files
  * finished contract
* what is checked at client side
  * majority among scrapers

## Links

* [Ifoggz's C++ scraper][ScraperProxy]
* [3ullShars's Core.NET NN port][NetCoreNN]
* [Current Visual Basic NN][VBNetNN]

[ScraperProxy]: https://github.com/gridcoin-community/ScraperProxy
[NetCoreNN]: https://github.com/3ullShark/Gridcoin-Research/tree/dotnetcore
[VBNetNN]: https://github.com/gridcoin-community/Gridcoin-Research/tree/master/contrib/Installer/boinc/boinc

The short term solution suggestion would be to have three or more independent scrapers pull the stats files and then filter and package the files (reducing the size by more than 99%), then hash/sign them and distribute to the nodes using the existing hashed object distribution mechanism in the code.

The nodes NN code can then do cross compares of the files and then follow the normal SB process for the time being. Essentially we would be replacing the "pull" functionality of the nodes with pushing signed files to the nodes...

It can be hard to make the VB.NET code to pull it's data from hashed objects, and processing the hashed objects into superblocks is not complex, it should be done on C++ side. Note that this obsoletes the entire VB part.

Hashed objects would be distributed in broadcasting manner. The protocol has a inventory management, so it will not download the same file twice.

Is there going to be an issue pushing files that are, say 2 MB in size reliably across all the nodes? That is the rough size of the filtered stats, IIRC... Perhaps it can be done on a request basis as only the nodes who form SBs need them. That can cause islanding. Not all sb-happy nodes might be reachable via just sb-happy nodes. Current protocol does not have routing mechanisms, like DHT.

IPFS? Alright but should we? Sure, we will add a dependency but file distribution has already been solved in Bittorrent and IPFS whereas we only have partial support for that. Bittorrent with peer discovery, segmented downloading, optimized for fast file distribution.

It (IPFS) is very seductive. The scrapers push the files into the cloud on IPFS, send via internal protocol signed message to all nodes containing IPFS hash manifest. Clients pull files and verify from the cloud. But you do not push with IPFS. It is like torrent. Someone has to seed. You can (ab)use the public proxy for hosting your files, like seed a file and then access the file with the public proxy, that will make the public proxy to seed that file for a while until it is cache evicted.

What should be the contents of the files pushed by scraper? Just cpid-rac for all beacons? I'd suggest a bit more verbose but using @cm's format bridge to remain flexible in a more reasonable format than XML. After filtering, once gzipped the project stats in @cm's format were pretty much equal. Take a look at what @ifoggz is doing in the scraper already posted in github. TLV - Looks pretty much what Protobuf uses.

Should the distributed object contain data on single project, or all projects combined?

With combined we save on the cpid.

Someone (I think @brod, @huppdiwupp or @bullshark) mentioned just pushing contracts from the scraper at some point. If we were to use a scraper to push the data which everyone use, that is just one step away from a full contract. We could either add contract forming on the scraper itself or we need to add data validation. Anything else is just unnecessary work.

Do we want to go ahead and put the data in to support TCD so we don’t have to mess with this again. ( I am not suggesting doing all of TCD at this point.) Yes. If it goes with file-per-project then it shuld contain UserID, cpid, rac, and total credit. UserID for GAA and total credit for TCD.

Personally I think we should choose one of two paths; contracts from one or a few collaborating scrapers, or raw unmodified files processed by each participating node.

With file-per-project could later implement fetching data directly on some projects.

If we share the raw files, wouldn't it break project agreement? GDPR and shit.
