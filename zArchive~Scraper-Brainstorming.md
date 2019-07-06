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

* [Final Scraper Technical Documentation](https://docs.google.com/document/d/15UBHdRqDAXB_uzJH_3bF9ujSCexjmU6UbFUlPBrwYKQ/edit#heading=h.tvjnhohc0in6)
* [Ifoggz's C++ scraper prototype](https://github.com/gridcoin-community/ScraperProxy)
* [3ullSharks's Core.NET NN port](https://github.com/3ullShark/Gridcoin-Research/tree/dotnetcore)
* [Old Visual Basic NN as of 4.0.2.0 (final version)](https://github.com/gridcoin-community/Gridcoin-Research/tree/4.0.2.0/contrib/Installer/boinc/boinc)
* [Native C++ Integrated Scraper development branch](https://github.com/jamescowens/Gridcoin-Research/commits/integrated_scraper)
* [Hashed Object Sharing portion of Native C++ Integrated Scraper](https://github.com/tomasbrod/Gridcoin-Wallet/commits/chk)

(dummy)

## Data Propagation

Current network protocol allows forwarding of hashed object to other peers. It is essentially flooding the network, but with inventory management to avoid wasting bandwidth. This subprotocol is used for propagating unconfirmed transactions and we want to re-use it for propagating the scraped stat files. There is 32 MiB size limit on protocol messages. To remain future proof, we must split the stats files to parts.

There will be a Index object holding references to Part objects. The index object will contain (at least):

* Time
* Project
* array of Part hashes
* scraper public key
* signature OF everything else BY scraper key

The time field is there to stop forwarding expired stats. Project is self explanatory and public key identifies the scraper instance.

The whole communication is initiated by Inv message containing hash of index object that we do not yet know about. We Getdata the index object. Once we receive the index object, we check it, and if it is valid and wanted, we Getdata the Parts from a Peer that sent us the Index. We do NOT send Inv about the index yet. If we get further Inv about the Index, we queue Getdata of the parts to sender of the Inv. The inventory management will not actually send those getdata requests if such request is already pending. Once we receive all the Parts, only then we send out Inv advertisement about it (and also actually process the complete stat file). Inv advertising is not done for Parts at all.

Should Inv about present data files be sent to newly connected nodes? Probably. We need to find a good spot for this in the code.

Should the scraped data be saved to database?

C++ structures needed:

* A objects holding info about the file we have or are downloading
* map from index hash to scraper Index, so we can process Inv messages
* map from part hash to scraper Index, so we can attach incoming Part in Index

Rules for validating incoming Index objects at least:

* the Signature is valid
* the Pubkey is recognized
* the Time is withing accepted interval
* the Project is in whitelist

## Chat Dump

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

Have few independent scrappers pull the data, filter it and share it to network. Nodes then cross check the shared data from different scrappers and put it into superblocks. We should minimize areas affected while allowing extensibility and stepwise implementation of future improvements.

Let's do the independent scrapers, filter and share to the network as stage 1, and then plan further stages.
The multiple scraper idea is not the most efficient by a long shot, but it is doable in the short term and solves a bunch of problems that will hold us for quite awhile, giving us time and space to develop a more efficient permanent solution...

We should ask Ifoggz to give an opinion on whether we should retrofit stage 1 on the old code, or just bite the bullet and get the C++ rewrite up to speed... Using the older code is a lower lift unless he has gotten all of the quorum stuff recoded, because with the old code, you are really only replacing the "front-end" of the process... Counter to that though, we are going to have to bite the bullet and get this over to C++, and we can't keep kicking the can down the road... 

I definitely think we should put a hash file extension in for BOINC. This will be helpful in the future I think... Ravon's PR was accepted, so boinc has positive attitude towards this. 

The absolute fastest way to do stage 1 is with a hybrid of old and new code. We maintain the current output of the scraper file format invariant, with the exception of wrapping them in a container file and then encrypting and signing the container file. We replace the current front-end (file download part) of the existing NN with a wallet message based storage on the C++ side, with a call(back) to the NN code to continue the process as usual after the files are unpacked and validated. (The C++ code would be responsible for saving the received object via the existing object broadcast protocol from all scrapers, and then unpacking the signed container files from each scraper and cross-comparing the hashes of the files inside. If all passes the files are deemed as true to the original BOINC stats sites and then passed over to the existing NN code on the .net side for processing.)

To use the existing wallet mechanism for sharing objects, we will need to have a running wallet on each scraper node. Rather than having the scraper independent, should we integrate it into the wallet process and have it run as a separate thread? I do not think it matters whether it will run separate or integrated. Yes, it would need running wallet to submit. Working with multiple processes is much les portable to windows , because the interprocess signaling is totally different. [This][ScraperProxy] is ideal to stuff into a separate worker thread. And it will allow us to use a lock to protect the atomicity of processing if we want.

A good discussion on this was also on Discord in the #Gridcoin channel on 20181102. (Note non-topical posts were redacted from the below conversation...)

Jim Owens
Just to make sure everyone understands what we are doing with the scrapers as a stage 1 fix... We are going to implement three scrapers run independently. Each scraper will be responsible for downloading the stats files and filtering to reduce the size. The scrapers (only) will possess the credentials to access stats on protected sites (such as Einstein and PrimeGrid). Each scraper will independently hash all of the filtered stats files, package them into a container (archive) file, and then sign that file. A signed push digest message will be sent over the node broadcast network to alert nodes to request the stats archive file. Each NN node will request the signed stats archive files from each available scraper through the existing network facilities in the wallet, and then store the received archive files in the neural net storage directory. The nodes will unpack the archive files from each scraper and then independently rehash the component files and cross compare the hashes against the hash digest published by each scraper in the archive.

We have not worked out the verification details, but a 2 of 3 match, or 2 of 2 match if only two scrapers are up, is the minimum, which will ensure that the nodes put no trust in any individual scraper’s output. This essentially makes the scrapers “transparent” from a trust point of view.

We have yet to decide if we will allow fallback to direct access if less than two scrapers are running. This will result in much higher traffic and dropping credentialed projects from the SB.
This is not an ideal solution, but is a good interim approach as we get the necessary PRs accepted into BOINC and make other design changes to finish the port of NN to C++ and also support team removal and solve the CPID problem.

NeuralMiner
Will the stats files that the scrapers push out only have the necessary stats? ie, only the stats for the gridcoin team, instead of all the stats like the original file from the project?

Jim Owens
Yes. This is actually done by the current scraper and results in a >97% reduction in file size

NeuralMiner
Nice. That's what I was wondering about; file size reduction.

Jim Owens
The data goes from 300 MB down to 2 MB

NeuralMiner
lol

Jim Owens
This also saves a tremendous amount of bandwidth for nodes running on metered connections.

PeppernrinoBOT
most plans come with 1TB a month, but i'm not against badnwidth savings. :)

NeuralMiner
The delay PG requested in the scrapers pulling the stats shouldnt be an issue, correct? I'm not sure how often PG updates their stats, but there's no way it's THAT often.

Jim Owens
I think it will be ok if we can keep it tight...
When we go to remove the team requirement, we will go to a filter based on the array of beaconed CPID rather than the team ID. We will be in good shape for that, because each scraper will also be running a wallet node, so that information will be available.

Personthingman2
Here's a maybe silly question: I assume the scrappers strip all user information (email, username, etc...) except CPID and credit for the NN. If the project admins are ok with CPIDs and associated stats being distributed... then wouldn't this be so much easier if projects provided this stripped down data directly? No privileged scrappers involved? I understand admins don't like changing things, but this seems like a very easy change.

Jim Owens
Yes.
But it will take a LONG time to achieve this because of how slow BOINC is to accept changes...
It is not easy. Cf. PrimeGrid.

Personthingman2
ugh

Jim Owens
Technically trivial, but operationally, not so much.

NeuralMiner
there's some boinc servers running on really old code still as well. it's difficult to get them to update because of custom code they use.

Jim Owens
Yep.

Personthingman2
Well, temporary scrappers aside. I hope projects make anonymized stats available eventually...

Jim Owens
That is the eventual goal to achieve project level reduced and pseudoanonymized stats.
In the interim we will do it on the scrapers...

Nethlek
jim, how about adding a relayed stat retrieval from other nodes on top as an additional check? i understand the stats would be useless for the superblock formation but they could verify that each persons stats are equal to or higher than the ones the scrapers downloaded. just as an additional layer of security in case the scrapers ever become compromised.

NeuralMiner
Wont work for PG or Einstein.

Jim Owens
Yep.

Jim Owens
Remember the stats files will be SIGNED by the scraper, so secure delivery to the node endpoint is assured. Essentially this is two levels of assurance, one is the signature on the payload, and then two, the contents of the payload are hashed...

NeuralMiner
@Jim Owens I guess there could be an issue if all the scrapers themselves were compromised.

Jim Owens
Yes, but that is extremely unlikely if we independently host each one...

NeuralMinerLast
100%.

Jim Owens
In fact this will be more reliable than the trust we put in the project sites themselves to accurately report the credits on researchers, a la Michael’s argument.

Jim Owens
One other thing of note with the scrapers. The current scraper runs independently of the wallet nodes. We are going to integrate the scraper code into the wallet code, because under the new paradigm above, we have to run a wallet node on each scaper anyway. This also will allow us to easily convert this to full randomly selected access by something like DWP, because all of the facilities to download the stats and filter will be present in the wallets. This also achieves partial conversion of the NN to the C++ port. Essentially we are going ahead and porting the stats pulldown front-end of the NN...

Personthingman2
Is the new scrapper in c++?
Also I remember ifoggz saying it would be open sourced once it's done

Jim Owens
Yep.
https://github.com/gridcoin-community/ScraperProxy

Personthingman2
Oh nice

Jim Owens
It is a little ugly.
Trivial main(). Easy to put on a worker thread in the wallet...
Works though...

Gunde
Thanks for info and all work for this.

Jim Owens
I though it was important to provide some details to the community on where our thoughts are to solve these problems, and get feedback. Seems like folks feel positive about it.
5 upvotes

Jim Owens
In fact @Tomaash is working on the Index object (the push part)  and the request parts already. We are moving on this...

scribblemaniac
Has there been any discussion about using the scrapper for projects that have publicly available stats? The initial issues that primegrid brought up of DDOSing the server and bandwidth apply to all the other projects as well, and I'm just guessing here, might be the cause of some projects being excluded from random superblocks. I really don't like the idea of centralized scrapers from a reliability and security standpoint (although I am warming up to the direction that @Jim Owens described), but if we're going to do it, why not go all in? Other projects would benefit from the reduced traffic, and I don't want to see projects take down public stats just to force us to use the scraper as they are useful for things other than just gridcoin.

PeppernrinoBOT
see "scraper chat earlier.

Barton26
@scribblemaniac The scraper does work for all projects, yes

scribblemaniac
I have, only Einstein and Primegrid were mentioned though.

scribblemaniac
@Barton26 It works for all projects yes, but will it be used for all projects?

Barton26
Yes

PeppernrinoBOT
i don't see why it wouldn't. it's more efficient

Barton26
The fallback mechanism exists for non-lockdown projects
Scraper condenses files by 97%, offering better efficiency for the NN as a whole

scribblemaniac
:ok_hand:

Barton26
For instance, the 200+ MB file for SETI drops to single digit MBs from the scraper
and alleviates long download times / high bandwidth use

NeuralMiner
It's something like a 97% reduction in file size according to Jim by using the scrapers.
2MB TOTAL IIRC.

Barton26
2 MB total would imply 99% reduction NM
should be <10 MB total

scribblemaniac
Yes I totally agree with that. I just wasn't sure if it was going to be used for the other projects since primegrid and einstein were the only projects people were talking about in relation to the scraper.

NeuralMiner
then let's make it 99%

PeppernrinoBot
it varies according to the amount of users.
if we were every user on a project, nothing would be reduced.

Jim Owens
I didn't mean to be unclear earlier. We are going to use it for all projects. The signed stats deliveryand multiple hash compare concept is meant to compensate for the partial centralization of the stats collection. This allows the nodes to "cross-check" the stats pulled from the scrapers and allows the nodes to adopt a "zero trust" model on an individual scraper basis. This achieves the effect of having the nodes talk directly to the BOINC sites, but without the bandwidth and access issues...
It also will allow us to scale the network without killing the BOINC sites, and allow Gridcoin team removal, even before the BOINC repo accepts our PR's to improve stats generation directly on the BOINC servers.

an0n7mous3
So would this BOINC PR introduce the possibility that we at some point in the future would not have to use a scraper at all?

Jim Owens
Yes depending on what they would accept.

Jim Owens
There are two PR’s currently to the BOINC repo, we will be doing some more. The sites like PrimeGrid will eventually have to relent and remove the credentials. Remember that PrimeGrid and Einstein have credential only access for different reasons. Einstein is GDPR, and PrimeGrid is performance. The GDPR will be solved by pseudoanonymizing and filtering the data on the BOINC site, also eliminating the CPID, and the improves zip and hashing will largely solve the performance problems. This will take a while though.

an0n7mous3
I see. Thanks
