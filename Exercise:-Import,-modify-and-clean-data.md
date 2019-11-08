# Data Exercise
## Code
```
async function importDataset(){
    let dataset =  await d3.csv("../files/kleuren.csv")

   // Onderstaande code haalt alle waardes uit de data die niet overeenkomen met het "#000000" format. En past deze aan naar het juiste format. 
    let lijst = dataset
                .map(element => {

         let kleurwaarde = element["Lievelingskleur (HEX code)"];
        kleurwaarde = kleurwaarde.replace("#","").replace(" ","");
        
        if (kleurwaarde.length == 6) {
          } else {
              kleurwaarde = Math.floor(Math.random()*16777215).toString(16);
              
              // dit stukje gejat van stackoverflow. Genereert een random hexcode terug zodat de totale data niet extreme waardes aanneemt.
          }

        return ("#" + kleurwaarde);  //voegt weer een # toe aan de hexcode.
    })
    console.log(lijst)
}
importDataset()
```
## Data Import
In order to import data I make use of the .CSV method from the D3 Library.

```
async function importDataset(){
    let dataset =  await d3.csv("../files/kleuren.csv")

```

## Cleaning Data
In order to clean the data we need to determine a fixed structure in which we want the data to be displayed. The structure that we want is `#FF00AA` or something similar.

In order to get to that part we need to remove information to make the code functional. We remove whitespace, hashtags and written words.

We check if some values with or without # are valid hex-codes. If not the entry gets completely removed. That's the case if the field is empty, filled in wrongly or filled in with written words.

## Modifying data
To get a complete useful list back we could make the choice to either remove the data. Or in my case. Fill in the gaps with random generated hexcodes. Why? so the overall data does not move that much on average values.