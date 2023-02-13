A doc of the CRC cards is linked.
[CodeCatcher - CRC.pdf](https://github.com/CMPUT301W23T45/CodeCatchers/files/10717890/CodeCatcher.-.CRC.pdf)


Here is the copy of the CRC cards for this project.

**NAME:** Player Wallet
* **Collaborators:** QR Code, Player, Account, QR Code Glossary
* **Responsibilities: **
* Stores player’s QR codes. 
* returns the highest and lowest scores. 
* Allows the account to access the total score.
* Allows players to delete and add new QR codes. 
* Allows access and displays QR code attributes (Name and Visual representation).
* Displays QR code scores to player.
* Displays Total Score to player.
* Displays number of QR codes in wallet to player.

**NAME:** Leaderboard 
* **Collaborators:** Player, Account, Player Glossary, Friends List, player wallet
* **Responsibilities: **
* Allows Access to other player’s accounts.
* Displays scores of all players in the glossary and orders them by highest score. 
* Identifies players in users' friends list.
* Displays total number QR codes scanned from players wallet. 
* Displays player’s rank (Example: Rank 23).
* Allows player to search other players.

**NAME:** QR Image
* **Collaborators:** Camera, Photo, Player
* **Responsibilities:**
* Allows players to scan code with camera.

**NAME:** QR Code
* **Collaborators:** Player Wallet, QR Glossary, QR Image, Player, Score Generator, Geolocation
* **Responsibilities:** 
* Have Comment written by player.
* Have hash made from QR Image.
* Have Visual Representation calculated by hash.
* Have human readable name calculated by hash.
* Store score calculated by Score Generator.
* Be stored in player Wallet.
* Be store in QR Glossary.
* Store Geolocation. 

**NAME:** Map 
* **Collaborators:** Geolocation, Player
* **Responsibilities:**
* Allows players to locate undiscovered codes.
* Gives  location for the geolocation of the QR code.
* Displays the QR codes other players have scanned.
* Allows players to view the worth of a code.


**NAME:** Player
* **Collaborators:** Leaderboard, Player Wallet, Map, Geolocation, Account, Camera, Friends list, QR Code, QR Image
* **Responsibilities:**
* Scans QR images using a camera.
* Make and maintain an account.
* Keep personal information up to date.
* Approve GPS tracking (security).
* Approve photo to be taken of the object scanned. 
* Aim to achieve the highest score possible.
* Be displayed on the leaderboard.
* Comment on QR codes.
* Add friends and maintain a friends list.

* **NAME:** Camera
* **Collaborators:** Players, Photo
**Responsibilities:**
* Scans QR codes.
* Allows photo to be taken of the code.

**NAME:** Photo
* **Collaborators:** Players, Camera
* **Responsibilities:**
* Allows the object scanned to be stored.
* Captures the scanned QR code.

**NAME:** Geolocation
* **Collaborators:** Map, QR Code, Player, Account
* **Responsibilities:**
* Track the exact coordinates of the location a QR code was scanned by a player. 

**NAME:** Account
* **Collaborators:** Player, Leaderboard, Friends List, Player Wallet
* **Responsibilities:**
* Pulls total score from player's wallet and displays it for player.
* Allows access to the player’s Friends List.
* Allows access to the player’s rank on the leaderboard.
* Store player’s username and password.


**NAME:** Score Generator
* **Collaborators:** QR Code
* **Responsibilities:**
* Calculates score for QR code from QR Code’s hash.

**NAME:** QR Code Glossary
* **Collaborators:** QR Code
* **Responsibilities:**
* Store All the QR codes in the global system.
* Delivers QR code information for QR matches between players.

**NAME:** Players Glossary
* **Collaborators:** Account, Leaderboard
* **Responsibilities:**
* Store the Player accounts for every player in the global system.
* Delivers Account information about players to the Leaderboard.
* Delivers Account information about players to the friends list.

**NAME:** Friends List
* **Collaborators:** Leaderboard, Player, Player glossary, Account
* **Responsibilities:**
* Allow player to access friends accounts.
* Allow player to add/delete friends.
