Guide on how to use all the methods that the smart contract exposes:

### constructor(uint256 initialSupply)
Sets the owner of the contract to be the message sender and grants him a determined number of tokens given by the initial supply (the number of decimal places on the token are 18). This method can only be called during the contract deployment.


### upload(bytes32 contentHash, bytes32 metadataHash, ContentTypes contentType) returns(Identifier)
Writes the content and metadata hashes in a content library given by the content type. Returns the identifier to retrieve it. Remember that the required type for content and metadata hashes it’s bytes32, so it’s necessary to convert the original information, in most cases, a string. The correct execution of this method will count as a user interaction for the MAU calculation.
For users with strikes they will have to pay an extra fee for uploading content, check the calculateFeeForUsersWithStrikes method to find the amount of it.
When the execution is ending the “uploaded” event will be emitted.


### getContentById(Identifier memory id) returns(Content)
Receives the identifier of the content that wants to be retrieved, the return is all the information about the content (check “Content” in the glossary to know the expected format).
In case that the content doesn’t exist it will return an error saying “Out of index”.

### currentPeriodMAU() returns(uint256)
Gets the MAU for the current period, remember that  for the first month it’s the MAU for the current month, on the second month it will be the MAU of the first month, for the third month it will be the MAU of the second month, and so on.

### deletion(Identifier id)
Validates if the content provided in the identifier should be eliminated, if so, it will delete it, add a strike to the owner and emit the deleted event.

### historicMAUData() returns(uint256[])
Returns an array containing the MAU for each 30 days period elapsed since the deployment of the contract.

### calculateFee(uint256 usersNumber) returns(uint256)
Calculates the current fee (only some operations require to pay a fee, like and dislike are some examples) the return it’s the number of tokens to pay as fee (remember that the token has 18 digits). Calculator it’s done by the formula: $C\frac{B}{n^{2}}$ ; where C is the commission constant, B is the base reward and n is the MAU

### calculateFeeForUsersWithStrikes(uint64 numberOfStrikes, uint256 usersNumber) returns(uint256)
Receives the current period MAU and the number of strikes and returns the amount of tokens that the user with strikes will pay when is uploading a content. Uses the formula: 3xs; where x it’s the return of the calculateFee method receiving the usersNumber parameter, and s it’s the number of strikes.

### like(Identifier id)
Receives the identifier of the target content and increases the like counter on it by one.
Important note: For this operation you will have to pay a fee, first give an approve to the smart contract for the fee amount (make sure you have enough funds) before calling this method.
If you don’t know what an approve is check this link: https://docs.openzeppelin.com/contracts/2.x/api/token/erc20#IERC20-approve-address-uint256-
The correct execution of this method will count as a user interaction for the MAU calculation.

### dislike(Identifier id)
Receives the identifier of the target content and increases the dislike counter on it by one.
Important note: For this operation you will have to pay a fee, first give an approve to the smart contract for the fee amount (make sure you have enough funds) before calling this method.
If you don’t know what an approve is check this link: https://docs.openzeppelin.com/contracts/2.x/api/token/erc20#IERC20-approve-address-uint256-
The correct execution of this method will count as a user interaction for the MAU calculation.

### withdraw()
Withdraws the gathered fees from the smart contract and grants the resources to the owner (only the owner can call this method).

### shouldContentBeEliminated(uint256 likes, uint256 dislikes) returns(bool)
Receives the number of likes and dislikes of an hypothetical content and returns true if the content should be deleted.
Uses the formula: $p-Z_{\alpha/2}\sqrt{\frac{p(1-p)}{n}}>\frac{1}{2}$ ; where p is the average of negative votes, 
$Z_{\alpha/2}$ is 1.96 and n is the total number of votes (likes plus dislikes)
Be aware that if the likes plus dislikes sum gives less than the minimum quorum the transaction will be reverted

### reply(Identifier replyId, Identifier replyingToId)
Allows a content creator to reply to any other content. Method receives as replyId the identifier of the content that will be used to reply and as second argument (replyingToId) the identifier of the content that it’s being replied. Only the owner of a content can set it as a reply to others. After the correct execution of this method the replied event will be emitted.

### calculateReward(uint256 usersNumber) returns(uint256)
Receives the users number (you can get that from the currentPeriodMAU method) and returns the current reward for a “like” in the platform (remember that the token has 18 digits). The formula used to calculate the result it’s: $R =\frac{B}{n^{2}}$ ; where R it’s the reward; B, the base reward; and n, the users number.

### minimumQuorum() returns(uint256)
Return the minimum quorum, add one to get the true value.

### harvestLikes(Identifier id)
Receives the identifier of the content whose likes wants to be cashed into tokens, by the formula: likes - dislikes - already cashed likes. Funds will be granted to the creator of the content event if another user called this method. To execute it correctly, the number of likes of the content should be greater than dislikes, the minimum quorum should have already been reached. and the content shouldn’t be deleted (you can use shouldContentBeDeleted method for this). After the correct execution the harvested event will be emitted.

### getLatestInteractionTime(address account) returns(uint256)
Gets the latest interaction time from the account provided as parameters the return it’s a unix timestamp (to convert the return value to standard time you can use this tool: https://www.unixtimestamp.com/)

### getContentLibraryLength(ContentTypes contentType)  returns(uint256)
Receives the content type and returns the number of contents stored in the content library that corresponds to the type.

### getContentsRepliedByThis(Identifier id)  returns(Identifier[])
Receives the identifier of a content and returns an array containing the ids from the contents that are being replied by this one.

### getRepliesToThisContent(Identifier id) (Identifier[])
Receives an identifier and returns an array containing the ids from the contents that are replying to this one.

### getUserProfile(address account) returns(UserProfile)
Returns the user profile associated with the account provided as input parameter. User profile contains the following information:
uint256 latestInteraction,
bytes32 userMetadataHash,
bytes15 userName,
uint64 strikes

### createUser(bytes15 proposedUserName, bytes32 metadata)
Allows a user to create a unique username, check the isValidUserName method description to be aware of the rules for setting a name. The username should not be already taken by another user. It’s necessary to send a value in the proposedUserName, can’t be an empty 15 bytes value (0x000000000000000000000000000000). For the case of the metadata it’s possible to set in as an empty bytes32 value in case the user don’t want to set anything in the metadata of it’s profile, and can update this value later by using the userMetadataHash method.

### updateUserMetadataHash(bytes32 metadata)
Updates the metadata hash from the message sender user’s profile, can be set to an empty bytes32 value to erase the information that existed. Any user can set a different metadata hash on it’s user’s profile, even if the don’t have username or have never used the platform before.

### voluntarilyDelete(Identifier id)
Deletes the content whose identifier matches with the provided as parameter, only the owner of the content can execute this method. The correct execution of this method doesn’t cause any strike to the creator and no event will be emitted.

### isValidUserName(bytes15 userName) returns(bool)
Checks if a username it's valid (only lower case letters, numbers, and underscores, min 4 chars and less than 15). If a username, converted to bytes uses less than the 15 bytes space, fill the missing bytes with 00

### getUserNameOwner(bytes15 userName) returns(address)
Receives a user name in a bytes15 format and returns the address of the owner, in case the username is available it will return 0x0000000000000000000000000000000000000000

### event uploaded(address indexed contentCreator, uint256 index, uint256 contentType)
Event containing the address of the content creator, the index and the contentType of the identifier assigned to the uploaded content.

### event liked(uint256 indexed index, uint256 indexed contentType)
Contains the index and the content type corresponding to the identifier of the liked content.

### event disliked(uint256 indexed index, uint256 indexed contentType)
Contains the index and the content type corresponding to the identifier of the disliked content.

### event deleted(address indexed owner, bytes32 content, bytes32 metadata, uint256 indexed index, uint8 indexed contentType)
Contains the information of the content that has been deleted from the platform, like the owner, the content id hash, the metadata hash, index and content type, corresponding to the identifier that was used to store it.

### event replied(uint256 replyIndex, uint256 replyContentType, uint256 indexed replyingToIndex, uint256 indexed replyingToContentType)
Contains the information of the identifiers of the content that replies (replyIndex and replyContentType) and the content that it’s being replied (replyingToIndex, replyingToContentType).

### event harvested(uint256 indexed index, uint256 indexed contentType, uint256 amount)
Contains the index and content type coming from the identifier of the target content and the amount of tokens emitted

## Glossary:

**Owner**
The address of the account that deploys the contract

**Content.**
In the context of information already stored in the Utonoma contract, it’s a set of data regarding a piece of content that includes the following:
       address contentOwner;
        bytes32 contentHash;
        bytes32 metadataHash;
        uint64 likes;
        uint64 dislikes;
        uint64 harvestedLikes;
        uint256[] replyingTo;
        uint8[] replyingToContentType;
        uint256[] repliedBy;
        uint8[] repliedByContentType;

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
