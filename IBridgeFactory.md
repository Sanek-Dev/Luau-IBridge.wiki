## Instance properties
* FilePrefix: string - prefix of communication file (default: "ibridge_")
* DirectoryName: string - name of bridges folder (default: "IBridge_Bridges")
* UseEncryption: boolean - whether communication files should be encrypted
* EncryptionKey: string - encryption key (used in crypt.encrypt and crypt.decrypt)
* AllBridges: array - all bridges created by that specific factory (bridges that were created using _:GetBridgeForPlayer_ are also listed in this array)
## Static methods
* .new(useEncryption: boolean?, encryptionKey: string?, bridgesDirectoryName: string?, filenamePrefix: string?) - creates new IBridgeFactory instance, can return nil<br/>
***
useEncryption - whether should encrypt bridges' communication files' content (Optional)<br/>
encryptionKey - key used in encryption (Optional)<br/>
bridgesDirectoryName - folder name of this factory's bridges (Optional)<br/>
filenamePrefix - prefix of communication files (Optional)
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