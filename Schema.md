
## User
* displayName
* email - unique: true
* sessionToken
* profilePicture
* passwordDigest
* games: [
     * {gameId: object_id(something), owner: boolean }
    ]

## Games
* creatorId: object_id belonging to the user who created the game
* name: string that identifies the game
* description: some text that describes the game
* backgroundImage: url linking to an image that sits behind the board - like a table or something of that nature
* passwordDigest: 
* players: [
     * object_id(user)
    ]
* boards: [
     * object_id(board)
    ]

## Board
* gameId: Object_id belonging to the game
* gidSize: {cols: num, rows: num}
* squareSize: {width: num, height: num, zoomFactor: num} 
* tokens: [
     * object_id(token)
    ]

## Tokens
* name: unique name for token
* pos: { x: num, y:num}
* size:
* userId: object_id(userId)
* creatorId: object_id(userId)
* boardId: object_id(boardId)



  
    

