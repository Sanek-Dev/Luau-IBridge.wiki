## Instance properties
* FilePrefix: string - prefix of communication file (default: "ibridge_")
* DirectoryName: string - name of bridges folder (default: "IBridge_Bridges")
* UseEncryption: boolean - whether communication files should be encrypted and some info hashed (like players' names)
* EncryptionKey: string - encryption key
* HashAlgorithm: string - is an algorithm that used in hashing (default: "sha256")
* EncryptAlgorithm: string - crypt.encrypt algorithm (default: uses executor's default)
* AllBridges: array - all bridges created by that specific factory (bridges that were created using _:GetBridgeForPlayer_ are also listed in this array)
## Static methods
* .new(paramsTable: table?) - creates new IBridgeFactory instance, can return nil<br/>
***
#### paramsTable (optional):
* UseEncryption: boolean? - (Optional) Whether should encrypt data inside communication files and hash players' names (crypt lib support required), disabled by default, its recommended to enable this option
* EncryptionKey: string - (Required if UseEncryption is true) secret key used in encryption, don't share this one
* HashAlgorithm: string? - (Optional) If UseEncryption is true, then HashAlgorithm is an algorithm that is used in hashing, default: "sha256"
* EncryptAlgorithm: string? - (Optional) crypt.encrypt algorithm
* DirectoryName: string? - (Optional) Name of bridges folder (located in executor's workspace dir), default: "IBridge_Bridges"
* FilePrefix: string? - (Optional) Prefix of communication files in bridges folder, default: "ibridge_"
## Instance methods
* :CreateBridge(dispatchTick: number?) -> IBridge?, creates a new fresh bridge **created for current player and instance**, can return nil<br/>
Note: **This method should be called only once for a single executor instance! Ignoring this can lead to undefined behavior.**
***
dispatchTick - Time between code dispatch, reduces number of file reads (Optional, default: 0.5, cannot be <= 0)
***
* :GetBridgeForPlayer(playerUsername: string) -> IBridge?, opens or creates(useless in that case) a bridge to communicate with other player instance, can return nil<br/>
Note: bridges created using this function dont have dispatch thread
* :GetPrefix() -> string, returns FilePrefix of that factory
* :GetDirectoryName() -> string, returns DirectoryName
* :FileNameToBridge(filename: string) -> string, returns path of filename in factory's bridges folder (Example: "IBridge_Bridges/ibridge_player.txt")
* :CleanUp() -> nil, closes all factory's bridges and deletes its folder