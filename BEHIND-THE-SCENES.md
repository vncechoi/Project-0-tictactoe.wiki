# Welcome to the Project-0-tictactoe

## Pseudo Element Codes

### Javascript

* __Array.prototype.fill()__ - in this case we are filling the grids with 9 empty spaces so that the player cannot choose that space again if clicked

```javascript
let spaces = Array(9).fill(null)
```
* __.forEach()__ - method executes a function once for each array element in this case we used it for subset of the array
* __Array.from()__ - method converts objects into a real Array 
```javascript
const grids = Array.from(document.querySelectorAll('.grid'))
```
* __event.target__ - always points to the thing in front of addEventListener in this case the specific grid clicked
```javascript
const startGame = () => {
    grids.forEach(grid => grid.addEventListener('click', gridClicked))
}
function gridClicked(event) {
    const id = event.target.id
```

```javascript
     if(!spaces[id] && count_plays < 9){
        spaces[id] = currentPlayer
        event.target.innerText = currentPlayer
         if(playerWon() !== false){
            playerText.innerHTML = `${currentPlayer} has survived!`
            let winning_blocks = playerWon()
            count_plays = 10
            winning_blocks.map( grid => grids[grid].style.backgroundColor=winnerIndicator)
        return
        }
        count_plays++
        currentPlayer = currentPlayer == X_TEXT ? O_TEXT: X_TEXT
    }

    if(count_plays === 9) {
        playerText.innerHTML = "Phew dodged that one!"
        grids.forEach(grid => grid.style.color = drawIndicator)
    }
}
```
