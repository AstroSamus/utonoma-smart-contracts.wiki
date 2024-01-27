**Owner**
The address of the account that deploys the contract

**Content.**
In the context of information already stored in the Utonoma contract, it’s a set of data regarding a piece of content that includes the following:
>          address contentOwner;
>          bytes32 contentHash;
>          bytes32 metadataHash;
>          uint64 likes;
>          uint64 dislikes;
>          uint64 harvestedLikes;
>          uint256[] replyingTo;
>          uint8[] replyingToContentType;
>          uint256[] repliedBy;
>          uint8[] repliedByContentType;

**Content hash.**
A CID in the IPFS network

**Metadata hash.**
A CID in the IPFS network that provides extra information regarding a content hash, like the description, length, tags, etcetera.

**Content type.**
Classification that the content creators must give to its creations. Can choose from the following list:
       audios,
        music,
        podcasts,
        audioLivestreams,
        videos,
        shortVideos,
        movies,
        videoLivestreams,
        comments,
        blogs,
        books,
        images,
        animations,
        videoGames,
        apps
The list starts from 0 and so on subsequently.

**Content library.**
List that groups all the content from a determined content type.

**Identifier.**
Tuple given by the index of the content and the content library where it’s stored, e.g., tuple [0,0] it’s a content with index 0 stored in the content library 0 (audios).

**MAU.**
Acronym for monthly active users.

**Commission constant. **
It’s a fixed value that contains the ratio of commission charged to users for certain actions to avoid spam or fraud. Its value is 1.333333333333333333.

**Base reward.**
Its value is 1000

**Minimum quorum.**
Minimum number of emitted votes (likes and dislikes) to be able to decide if a content should be deleted or no

**Indexed.**
In the context of an event in solidity,the indexed keyword marks the values that can be filtered in the user interface after the event was emitted.

**Strike.**
A number associated with the user profile that tracks the number of penalties that the user has. 
